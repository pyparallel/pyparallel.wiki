# Abstract
--

PyParallel is an experimental, proof-of-concept fork of Python 3.3.5 that was designed to optimally exploit contemporary hardware: multiple CPU cores, fast SSDs, NUMA, and fast I/O channels (10GbE, Thunderbolt, etc).  It presents a solution for removing the *limitation* of the Python Global Interpreter Lock (GIL) without needing to actually remove it at all.  The semantic behavior of the "main thread" (the current thread holding the GIL) is unchanged.  Instead, we introduce the notion of a parallel thread (or parallel context), and parallel objects, which are `PyObjects` allocated from parallel contexts.  We intercept all thread-sensitive parts of the interpreter and redirect to a thread-safe alternative if we're executing in a parallel thread.  We expose a new *async façade*[^1] API to Python user code which must be used in order to leverage the new parallel execution environment.  The primary focus has been on TCP/IP socket servers.  We do not support free threading; existing code using `threading.Thread` will not automatically be parallelized by this work.

[WORK IN PROGRESS]

PyP

[^1]: The `async` module will need to be renamed once PyParallel is rebased to 3.5+ in order to avoid conflict with the new `async` keyword.  Suggested module name will simply be `parallel`.

such as object allocation and initialization, memory allocation and deallocation, garbage collection and reference counting.  If we're a parallel thread, we divert to a new thread-safe alternative implementation of the method


We change thread-sensitive parts of the interpreter as follows: if we're a main thread, do what we normally do, if we're a parallel thread, do a thread-safe alternative.

We made the following 

new concepts: parallel context/thread, and parallel-thread objects.

1. Changes required to the CPython interpreter in order to 

facilitate simultaneous multithreading, and the implementation of an  that exposes the new capabilities for use by Python code.




PyParallel purposely does not support free threading, it will not automatically speed up existing code that uses `threading.Thread`.  This is because:

1. Threads in Python are used to facilitate I/O concurrency, not parallel computation.  Existing code written to use `threading.Thread` primitives is unlikely to be written in such a way that would be optimal for suddenly-parallel execution.   This is an area where PyParallel differs from PyPy-STM's approach.
2. We believe threads are the wrong abstraction to expose to Python programmers.  Instead, we promote a protocol-oriented paradigm which focuses on the *work* rather than the *worker*.  (The work in this case being the execution of a callback in parallel, the worker being the thread of execution the callback happens to execute on.)

The catalyst for PyParallel was the e-mail thread on python-ideas in September 2012: [asyncore: included batteries don't fit](https://mail.python.org/pipermail/python-ideas/2012-October/016311.html).  This is the same discussion that led to the `asyncio` module implementation in Python 3.4.




This keeps existing GIL and C API semantics, making it relatively easy to make existing C extension (or Cython) code "PyParallel-aware".  We demonstrate

# Overview
PyParallel  

# Background


# Parallelizing the Interpreter
--

# Existing Work
--
## Multiprocessing
## PyPy Software Transactional Memory

Optimal use of hardware necessitates simultaneous multithreading (SMT), 

We introduce a new technique 

Like JavaScript and Ruby, Python is a single-threaded interpreted 

> What sort of changes would be required for Python 3 to optimally support underlying hardware?

The PyParallel Experiment refers to a set of changes made to the Pyt

that was designed to optimally exploit contemporary hardware in 2015.  Optimally exploiting 
We present a new technique for modifying the Python interpreter such that it can support simultaneous multithreading.