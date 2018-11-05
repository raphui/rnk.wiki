# Mutex

Mutex can be used from kernel code, using:

**Mutex should NOT be used from interrupt handler**

* [kmutex_init](https://github.com/raphui/rnk/blob/master/kernel/kmutex.c#L12)
* [kmutex_lock](https://github.com/raphui/rnk/blob/master/kernel/kmutex.c#L31)
* [kmutex_unlock](https://github.com/raphui/rnk/blob/master/kernel/kmutex.c#L65)

or from user application, using:

* [pthread_mutex_init](https://github.com/raphui/rnk/blob/master/lib/pthread.c#L28)
* [pthread_mutex_lock](https://github.com/raphui/rnk/blob/master/lib/pthread.c#L34)
* [pthread_mutex_unlock](https://github.com/raphui/rnk/blob/master/lib/pthread.c#L40)
