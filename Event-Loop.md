JS is a single-threaded, non-blocking, asynchronous, concurrent language.

# Single Thread
Single call stack (and single heap). Can only do 1 thing at a time.

# Async Callback
To not let slow process block thread, execute it asynchronously.

```javascript
console.log('first')
setTimeout(() => {
    console.log('second')
}, 1000)  // ms
console.log('third')
// first, third, second
```

# Event Loop
JS runtime is single-threaded, but browser (or Node) provides **Web APIs** (**C++ APIs** in Node) to achieve concurrency.

`setTimeout()` not part of runtime (not in V8 source). When called, passes **cb** (callback) to Web APIs and kicks off timer, then it's considered complete and popped off stack (non-blocking).

Web APIs don't have direct access to stack, can't just put cb on it when timer up. Not safe anyway, what if there's other code executing on stack? Instead, cb placed in **task queue**.

Event loop has 1 job: looks at stack and task queue; if stack empty, moves first thing from queue to stack.

# Other Notes
To execute something only after stack is clear, call `setTimeout()` with delay 0:

```javascript
setTimeout(() => {
    console.log('clear!')
}, 0)
```

`setTimeout()` doesn't guarantee immediate execution after delay, delay more like min time to wait for execution.

All other async APIs (such as Ajax) work same way.

Rendering only happens when stack empty, since rendering itself is like a call. Use async to give renderer a chance.