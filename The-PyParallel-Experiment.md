# Abstract
--

PyParallel is an experimental, proof-of-concept fork of Python 3.3.5 that was designed to optimally exploit contemporary hardware: multiple CPU cores, fast SSDs, NUMA architectures, and fast I/O channels (10GbE, Thunderbolt, etc).  It presents a solution for removing the *limitation* of the Python Global Interpreter Lock (GIL) without needing to actually remove it at all.  The code changes  required to the interpreter are relatively unobtrusive, the new mental model required in order to write *PyParallel-safe* code (both at the CPython/C extension and Python level) is very simple, all existing semantics such as reference counting and garbage collection remain unchanged, the single-thread overhead is negligible, performance scales linearly with cores (indicating optimal multicore usage), we can saturate multiple 10Gb Ethernet interfaces in throughput-oriented scenarios such as HTTP file serving, and we have the lowest latency in latency-driven scenarios, beating highly performant Linux C HTTP servers on identical hardware.

# Overview
--
We expose a new `parallel` module to Python user code which must be used in order to leverage the new parallel execution facilities.  Specifically, users implement completion-oriented protocol classes, then *register* them with PyParallel TCP/IP *client* or *server* objects.  PyParallel then takes care of invoking callbacks (e.g. `data_received()`) in parallel threads automatically.

The semantic behavior of the "main thread" (the current thread holding the GIL) is unchanged.  Instead, we introduce the notion of a parallel thread (or parallel context), and parallel objects, which are `PyObjects` allocated from parallel contexts.  We provide an efficient way to detect if we're in a parallel thread via the `Py_PXCTX()` macro, as well as a way to detect if a `PyObject` was allocated from a parallel thread via `Py_ISPX(ob)`.  Using only these two facilities, we are able to intercept all thread-sensitive parts of the interpreter and redirect to our new parallel alternative if necessary.
  
We introduce one new restriction that will affect existing Python code (and C extensions): *don't persist (e.g. cache) objects allocated from parallel contexts*.  For the CPython interpreter internals (in C), this means avoiding freelist manipulation, first-use static PyObject initialization, and unicode interning.  On the Python side, this means avoiding mutation of global state (or, more specifically, avoiding mutating Python objects that were allocated from the main thread).

We approached the problem of referencing counting and garbage collection within parallel contexts using a rigorous engineering methodology that can be summed up as follows: *let's not do it, and see what happens*.  Nothing happened, so we don't do it.  Instead, we manage object lifetime and memory allocation in parallel contexts by exploiting the temporal and predicatable nature of the protocol callbacks, which map closely to TCP/IP states (`connection_made()`, `data_received()`, `send_complete()`, etc).

A snapshot is taken prior to invoking the callback (via `PyObject_CallObject()`), and then rolled back upon completion.  Object lifetime is therefore governed by the duration of the callback; all objects allocated during the processing of a HTTP request, for example, including the final bytes object we send as a response, will immediately cease to exist the moment our TCP/IP stack informs us the send completed.  This is effective for the same reason generational garbage collectors are effective: *most objects are short lived*.

Thus, PyParallel requires no changes to existing reference counting and garbage collection semantics or APIs.  `Py_INCREF(op)` and `Py_DECREF(op)` get ignored in parallel contexts, and GC-specific calls like `PyObject_GC_New()` simply get re-routed to our custom parallel object allocator in the same fashion as `PyObject_New()`.  This obviates the need for fine-grained per object locking as well as the need for a thread-safe garbage collector.

This is significant when you factor in how Python's scoping works at a language level: Python code executing in a parallel thread is subject to the exact same scoping and variable name resolution rules as any other "main thread" Python code.  That is, the Python code running in a parallel context will be able to access everything you'd expect it to be able to.  Large data structures can be loaded from the main thread and then freely accessed from parallel callbacks.  The following example loads an array with a billion elements, consuming about 9GB of memory, then exposes a HTTP server that services client requests in parallel:

```python
import numpy as np
import parallel

one_billion = 1000000000
large_array = np.random.randints(low=0, high=100, size=one_billion)
fmt = 'The sum of the items in slice [%d:%d] is %d'

class Random:
    # This class attribute tells PyParallel to use an SSE-accelerated HTTP 1.1
    # parser for this protocol, automatically translating a GET request for the
    # URL '/random' to a direct call to `random()` (meaning we don't have to
    # implement `data_received()` and do HTTP parsing ourself).
    http11 = True 
    def random(self, transport, data):
        # This code executes within the new parallel execution environment.
        # We can access anything we'd normally be able to access according
        # to Python's scope rules.  Any new objects we create herein are
        # "parallel objects" and will only exist for the duration of the
        # callback.
        start = np.random.randint(low=0, high=one_billion-11)
        end = start + 10
        return fmt % (start, end, large_array[start:end].sum())

server = parallel.server('0.0.0.0', 8080)
parallel.register(transport=server, protocol=Random)
print("Random server now accessible at http://localhost:8080/random")
print("Press Ctrl-C to quit.")
parallel.run()
```

This split-brain *main-thread versus parallel thread* approach to object allocation and ownership is a unique breakthrough.  By separating the two concepts, we get the best of both worlds: reference counting and garbage collection at the global, "main thread" level, where object lifetime cannot be implicitly known any other way, *and* very fast, GC-less allocation at the parallel level, where we can rely on the temporal nature of our protocol semantics to manage object lifetime.  The incumbent "main thread" behavior doesn't need to know anything about the latter parallel behavior, and the parallel behavior knows how to operate without disturbing the incumbent.

Furthermore, our experimentation shows that the new solution plays nicely with tools such as Cython (provided the Cython code uses normal Python memory allocation facilities and doesn't try to persist (cache) objects generated from parallel contexts).  This is significant as it allows us to continue to leverage the stellar work done by the Python community for accelerating Python (or Python-esque) code, whilst simultaneously leveraging the benefits afforded by PyParallel.

Additionally, because code executed within parallel contexts is normal Python code, we can run it in a single-threaded fashion from the main thread during development, which allows the normal debugging and unit testing facilities needed at such a stage.  (We also implement experimental support for a parallel thread to acquire the GIL and *become* the main thread in order to further assist debugging efforts.)
