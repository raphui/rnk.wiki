# Mutex

Mutex can be used from kernel code, using:

**Mutex should NOT be used from interrupt handler**

* [kmutex_init](https://github.com/raphui/rnk/blob/master/kernel/kmutex.c#L41)
* [kmutex_lock](https://github.com/raphui/rnk/blob/master/kernel/kmutex.c#L41)
* [kmutex_unlock](https://github.com/raphui/rnk/blob/master/kernel/kmutex.c#L109)

or from user application, using:

* [pthread_mutex_init](https://github.com/raphui/rnk/blob/master/lib/pthread.c#L30)
* [pthread_mutex_lock](https://github.com/raphui/rnk/blob/master/lib/pthread.c#L36)
* [pthread_mutex_unlock](https://github.com/raphui/rnk/blob/master/lib/pthread.c#L42)
