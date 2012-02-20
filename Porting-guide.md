
The PTE library consists of both a platform independent component, which contains the bulk of the pthreads functionality, and a platform specific component which connects the platform independent component to the underlying OS. Naturally, the platform specific layer is the only layer that needs to be modified when porting PTE.

The OS adaptation layer (OSAL) must provide the following functionality:

1. Threads
2. Semaphores
3. Mutexes
4. Atomic operations
5. Thread local storage

The underlying OS does not necessarily have to provide all of this functionality – it is possible for the OSAL to emulate behavior. For instance, mutexes can be emulated using semaphores provided by the OS. The sections below present a high level of the required functionality as well as how it fits into a “typical” embedded OS. Specifics such as function parameters, etc are covered in the OSAL API reference.

## Threads
### Thread Initialization
`OsThreadCreate, OsThreadStart`

Thread initialization is separated into two steps: create and start. When OSThreadCreate is called, the OS should create a new thread, but it must be started in a suspended state. The thread should not start executing until OSThreadStart is called. This separation in functionality is due necessary to avoid race condFor instance, if the target OS supports TLS but only allows a single TLS value, this single value could contain a pointer to a structure that contains multiple TLS values. The PTE distribution includes a helper file to implement this functionality (/platform/helper/tls-helper.c). See the DSP/BIOS port for an example of using tls-helper.c.itions in the PTE library.

Since the actual prototype of an thread entry point varies between OS and thus will more than likely not match that used by OsThreadCreate, it will usually be necessary to create a stub function that matches your OS's entry point prototype. This stub function simply calls the entry point specified by OsThreadCreate (see DSP/BIOS and PSP-OS ports).
Typically, OsThreadCreate will also perform other initialization; for instance to initialize TLS structures, allocate other control resources. This of course varies depending on the target OS.

Some OS's require additional parameters to start a thread. For instance, DSP/BIOS requires the priority in order to start the thread. Rather than pass these parameters to both OsThreadCreate and OsThreadStart, the OSAL should store any necessary information as thread specific values during OsThreadCreate and then retrieve them as necessary in OsThreadStart.


### Thread Destruction
`OsThreadExit, OsThreadDelete, OsThreadExitAndDelete, OsThreadWaitForEnd`

Thread destruction is broken into three API calls to support the different use cases of the pthreads API. OsThreadExit should cause the currently executing thread to stop execution; resources should not yet be freed. This is called when a thread exits but the thread is not detached – resource deallocation must wait until the user calls pthread_join (or pthread_detach) at which point OsThreadDelete will be called.

Alternatively, if a detached thread exits, thread resource deallocation and thread termination can occur simultaneously. In this case, OsThreadExitAndDelete will be called.

### Thread Priority
`OsThreadSetPriority, OsThreadGetPriority, OsThreadGetMaxPriority, OsThreadGetMinPriority`

The OSAL provides the upper and lower bounds of it's priority range when OsThreadGetMaxPriority and OsThreadGetMinPriority are called. The PTE library will ensure that all priorities passed to the OSAL (e.g. through OsThreadCreate) are within these bounds.