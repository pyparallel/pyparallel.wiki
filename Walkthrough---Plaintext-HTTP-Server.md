
## Test

```python
class Protocol:
    def data_received(self, transport, data):
        return b'Hello, World'
```

```python
>>> import async
>>> server = async.server('0.0.0.0', 8080)
>>> class Hello:
...     def data_received(self, transport, data):
...         pass
>>> async.register(transport=server, protocol=Hello)
>>> from pprint import *
>>> pprint(async.context_stats())
>>> 
```

Each Python thread (either the main thread or a thread created by threading.Thread()) 


The heap structure looks like this:

```c
typedef struct _Heap Heap;
struct _Heap {
    Heap    *sle_prev;
    Heap    *sle_next;
    
    /* Base address of the heap allocation. */
    void    *base;
    
    /* Address of the next allocation. */
    void    *next;
    
    /* Page size of the underlying heap (in bytes). */
    int      page_size;
    
    /* Number of pages being used by this heap. */
    size_t   pages;
    
    /* Total size of the heap allocation (in bytes). */
    size_t   size;
    /* INVARIANT: size == page_size * pages */
    
    /* Number of bytes currently allocated. */
    size_t   allocated;
    
    /* Number of bytes remaining. */
    size_t   remaining;
    
    /* INVARIANT: allocated + remaining == size */
    /* INVARIANT: base + allocated == next */
    /* INVARIANT: (base + size) - remaining == next */
    
    /* Sequence ID of the heap (first heap is id = 0). */
    int      id;
    
    /* INVARIANT: id == 0 && sle_prev == NULL */
    /* INVARIANT: id > 0 && sle_prev != NULL */

    /* Ommitted:
     *  - dealloc information
     *  - stats
     */
    
     ...
};

```

The context looks like this:

```c
typedef struct _PyParallelContext PyParallelContext, Context;
struct _PyParallelContext {
    HANDLE   heap_handle;
    Heap     heap;
    Heap    *h;
    Heap     snapshot;
    Heap    *s;
    
    PxState *px;
    PyThreadState *tstate;
    PyThreadState *pstate;
    
    int flags;
    
    int          io_type;
    TP_IO       *tp_io;
    DWORD        io_status;
    ULONG        io_result;
    PyObject    *io_obj;
}
```

The `PxSocket` structure looks like this:

```c
typedef struct _PxSocket {
    PyObject_HEAD
    /* Mirror PySocketSockObject. */
    SOCKET_T sock_fd;           /* Socket file descriptor */
    int sock_family;            /* Address family, e.g., AF_INET */
    int sock_type;              /* Socket type, e.g., SOCK_STREAM */
    int sock_proto;             /* Protocol type, usually 0 */
    double sock_timeout;        /* Operation timeout in seconds; */
    /* end of PySocketSockObject */
    
    long sock_seq_id;
    
    Context *ctx;
    
    /* Entered at the start of a callback. */
    CRITICAL_SECTION cs;
    

}

```


(Page under development.)