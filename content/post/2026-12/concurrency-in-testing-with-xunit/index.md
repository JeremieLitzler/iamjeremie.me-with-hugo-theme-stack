---
title: "Concurrency In Testing With xUnit"
description: "You write your command tests and they write on the same data. What do you think happens when the tests run?"
image: 2026-12-14-focused-view-of-a-computer-screen-displaying-code-and-debug-information.jpg
imageAlt: Focused view of a computer screen displaying code and debug information
date: 2026-12-14
categories:
  - Software Development
tags:
  - Unit Testing
---

Last year, I performed a rework of an interface for a command. In the existing tests, there was a concurrency issue in a few tests.

In the project, there was a custom mechanism to tell xUnit to run some tests exclusively, because they used the same data.

But there was a caveat.

## The Situation

Most tests were written in a classic way:

```csharp
[Fact]
public async Task MyTest()
{
    var userId = TestUsers.Jeremie.Id;
    var handler = BuildHandlerFor(userId);
    Func<Task> act = () => handler.Handle(command, CancellationToken.None);
    _ = await act.Should().NotThrowAsync();
    Assert(userId);
    CleanUp(userId);
}
```

And some other tests were written in the exclusive way:

```csharp
[Fact]
public async Task MyOtherTest()
    => new Task(async () =>
    {
        var userId = TestUsers.Jeremie.Id;
        var handler = BuildHandlerFor(userId);

        Func<Task> act = () => handler.Handle(command, CancellationToken.None);
        _ = await act.Should().NotThrowAsync();

        Assert(userId);

        CleanUp(userId);
    }).RunExclusively();
```

Though it _seemed_ to work, there is a problem. Do you see it?

## The Problem

The `public async Task` followed with `new Task(async () => { ... })` means the `Task` returned by `RunExclusively()` is discarded and nobody awaits it. The test method ends immediately and the test doesn't actually run!

Worse, `new Task(...)` only _creates_ the task. A task created this way is in the `Created` state and nothing runs it until you call `Start()` ([`Task` constructors](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task.-ctor), [`TaskStatus`](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.taskstatus), [`Task.Start`](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task.start)).

Also, Visual Studio was complaining about the `new Task(async () => { ... })` because it thought the `await` was missing.

Maybe, you'd think that adding the `await` would solve the issue. But it wouldn't. Instead, the test would hang, because it would wait for a task that never started. That could last for a while... ;)

What does this behavior tell us?

If you press `Ctrl+.` (or `Alt+Enter`) in Visual Studio on `new Task(async () =>` with `public Task Succeed()` to "_use block body for method_", Visual Studio transforms the code into ([Quick Actions](https://learn.microsoft.com/en-us/visualstudio/ide/quick-actions)):

```csharp
public Task Succeed() {
  return new Task(async () => { ... }).RunExclusively();
}
```

But if I do the same in Visual Studio on `new Task(async () =>` with `public async Task Succeed()`, Visual Studio transforms the code into:

```csharp
public async Task Succeed() {
  new Task(async () => { ... }).RunExclusively();
}
```

It's Visual Studio confirming exactly the behavior we want to understand.

With `public Task Succeed()`, the expression is the **return value**, so Visual Studio adds `return` so the `Task` from `RunExclusively()` flows back to the caller, e.g., the test runner.

With `public async Task Succeed()`, the expression is just a **statement** in an async state machine, meaning `async` methods return their own compiler-generated `Task`, and the expression's result is irrelevant. So Visual Studio correctly adds **no `return`**, meaning the `Task` from `RunExclusively()` is silently discarded. The method compiles fine but does nothing meaningful.

It's a concrete visual proof of why `async` in `public async Task Succeed()` was the root cause.

## The Fix

But that's not all. What does `RunExclusively()` do? (PS: I didn't write it)

It relies on `[CallerFilePath]` and `[CallerMemberName]`, which the compiler fills in at build time with the caller's file path and member name ([Caller information](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/attributes/caller-information)), and on a [`SemaphoreSlim`](https://learn.microsoft.com/en-us/dotnet/api/system.threading.semaphoreslim) to let one task through at a time.

```csharp
    public static class TaskExtensions
    {
        // One semaphore per call site, keyed by "filePath|methodName".
        // Static so it's shared across all instances and test classes for the lifetime of the process.
        private static readonly Dictionary<string, SemaphoreSlim> _locksByKey = new Dictionary<string, SemaphoreSlim>();
        // Dedicated lock object for safely adding new entries to _locksByKey.
        // A separate lock is needed because Dictionary is not thread-safe for writes.
        private static object _lockLocksByKey = new object();

        /// <summary>
        /// Ensures that tasks from the same call site run one at a time.
        /// The call site is identified automatically by the compiler via [CallerFilePath]
        /// and [CallerMemberName] - no manual key needed.
        /// </summary>
        public static async Task RunExclusively(this Task task,
            [CallerFilePath] string filePath = "default",
            [CallerMemberName] string method = "default")
        {
            var semaphore = GetSemaphore($"{filePath}|{method}");
            // Block until no other task from this call site is running
            await semaphore.WaitAsync();
            try
            {
                await task;
            }
            finally
            {
                // Always release, even if the task threw, so other waiters are not deadlocked
                semaphore.Release();
            }
        }

        /// <summary>
        /// Returns the semaphore for the given key, creating it if it doesn't exist.
        /// Uses double-checked locking: the outer check avoids lock contention once the
        /// semaphore exists; the inner check prevents duplicate creation if two threads
        /// pass the outer check simultaneously.
        /// </summary>
        private static SemaphoreSlim GetSemaphore(string key)
        {
            // First check without locking - fast path for already-existing semaphores
            if (!_locksByKey.ContainsKey(key))
            {
                // Lock only when creation might be needed
                lock (_lockLocksByKey)
                {
                    // Second check inside the lock - another thread may have created it
                    // between the first check and acquiring the lock
                    if (!_locksByKey.ContainsKey(key))
                    {
                        // SemaphoreSlim(1, 1): binary semaphore, only one task can hold it at a time
                        _locksByKey[key] = new SemaphoreSlim(1, 1);
                    }
                }
            }

            return _locksByKey[key];
        }
    }
```

The first caveat is the following: if the task is in "_Created_" state (created via `new Task(...)`) but never started, awaiting it will hang forever since it never completes.

The second caveat: the caller must return this `Task` directly (non-async method signature).

If the calling method is declared `async Task`, the compiler wraps it in its own state machine and the `Task` returned here is silently discarded, meaning the semaphore is never properly awaited by the test runner.

The third caveat: the key is `filePath|methodName`, which identifies **one test method**, not one set of data. Two different tests using the same user have different keys, so they never wait for each other. The semaphore only serializes calls coming from the same method.

The last caveat: `Dictionary<TKey, TValue>` is not thread-safe when one thread writes while others read, so the "fast path" `ContainsKey` outside the `lock` is not safe either ([Dictionary thread safety](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2#thread-safety)). A `ConcurrentDictionary` with `GetOrAdd` does the job without the manual double-checked locking ([ConcurrentDictionary](https://learn.microsoft.com/en-us/dotnet/api/system.collections.concurrent.concurrentdictionary-2)).

So the resolution I applied is the following:

```csharp
// In TaskExtensions.cs

// The task is Created?
if (task.Status == TaskStatus.Created)
{
    // so we start it!
    task.Start();
}

await task;
```

And the test method signature should drop the `async` to become `public Task Succeed()` so the task is returned to the test runner.

But there is one last trap: `new Task(async () => { ... })` binds to the `Action` constructor, so the lambda becomes `async void` and the task completes at the first `await` that yields, not when the test body finishes ([Async lambda pitfalls](https://learn.microsoft.com/en-us/dotnet/standard/asynchronous-programming-patterns/async-lambda-pitfalls)). The semaphore would then be released too early, and an exception thrown after that `await` would not fail the test.

A safer shape is to take a `Func<Task>` and await it directly, with no `new Task` at all:

```csharp
public static async Task RunExclusively(this Func<Task> work, ...)
{
    // same semaphore code, then:
    await work();
}
```

Isn't that a mouthful?

By the way, xUnit provides `[Collection("StringGroupingConcurrentTests")]` to flag the related tests: tests in the same collection never run in parallel ([xUnit: running tests in parallel](https://xunit.net/docs/running-tests-in-parallel)). That's probably better than the custom concurrency class above...

## Sources

Here is the list of official resources on the various typics of this article:

- [Async lambda pitfalls (Microsoft Learn)](https://learn.microsoft.com/en-us/dotnet/standard/asynchronous-programming-patterns/async-lambda-pitfalls)
- [TaskStatus (Microsoft Learn)](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.taskstatus)
- [SemaphoreSlim (Microsoft Learn)](https://learn.microsoft.com/en-us/dotnet/api/system.threading.semaphoreslim)
- [Caller information (Microsoft Learn)](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/attributes/caller-information)
- [ConcurrentDictionary (Microsoft Learn)](https://learn.microsoft.com/en-us/dotnet/api/system.collections.concurrent.concurrentdictionary-2)
- [Quick Actions in Visual Studio (Microsoft Learn)](https://learn.microsoft.com/en-us/visualstudio/ide/quick-actions)
- [Running tests in parallel (xUnit.net)](https://xunit.net/docs/running-tests-in-parallel)

{{< blockcontainer jli-notice-tip "Follow me">}}

Thanks for reading this article. Make sure to [follow me on X](https://x.com/LitzlerJeremie), [subscribe to my Substack publication](https://iamjeremie.substack.com/) and bookmark my blog to read more in the future.

{{< /blockcontainer >}}

Credit: Photo by Daniil Komov (`https://www.pexels.com/photo/close-up-of-computer-screen-with-code-display-34803999/`)
