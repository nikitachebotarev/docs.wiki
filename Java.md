### Object methods
* getClass
* hashCode
* equals
* clone
* toString
* wait
* notify
* notifyAll
* finalize
### References
* Strong
* Weak
* Soft
* Phantom
### Wildcard
* Upper bounded <? extends Number> (erases to Number)
* Lower bounded <? super Integer> (erases to Number)
* Unbounded <?> (erases to Object)
### Collections
* ArrayList
* LinkedList
* HashSet
* LinkedHashSet
* TreeSet
* PriorityQueue
* ArrayDeque
* HashMap
* LinkedHashMap
* TreeMap
### Concurrent collections
* CopyOnWriteArrayList
* ConcurrentSkipListSet
* CopyOnWriteArraySet
* LinkedBlockingQueue
* ArrayBlockingQueue
* SynchronousQueue
* PriorityBlockingQueue
* DelayQueue
* ConcurrentHashMap
* ConcurrentSkipListMap
### Atomic types
* AtomicInteger (doubleValue, floatValue, intValue, longValue, get, set, incrementAndGet, decrementAndGet, addAndGet, compareAndSet)
* AtomicLong (doubleValue, floatValue, intValue, longValue, get, set, incrementAndGet, decrementAndGet, addAndGet, compareAndSet)
* AtomicBoolean (compareAndSet, get, getAndSet, set)
* AtomicReference<V> (set, get, compareAndSet, getAndSet)
* AtomicIntegerArray (get, set, incrementAndGet, decrementAndGet, addAndGet, compareAndSet, getAndSet, length)
* AtomicLongArray (get, set, incrementAndGet, decrementAndGet, addAndGet, compareAndSet, getAndSet, length)
* AtomicReferenceArray<E> (set, get, compareAndSet, getAndSet)
* AtomicStampedReference<V> (An AtomicStampedReference maintains an object reference along with an integer "stamp", that can be updated atomically.)
### Locks
* Semaphore (acquire(), release(), Semaphores are often used to restrict the number of threads than can access some (physical or logical) resource.)
* ReentrantLock
* ReentrantReadWriteLock
* CountDownLatch (A CountDownLatch is initialized with a given count. This count is decremented by calls to the countDown() method. Threads waiting for this count to reach zero can call one of the await() methods. Calling await() blocks the thread until the count reaches zero.)
* CyclicBarrier (A synchronization aid that allows a set of threads to all wait for each other to reach a common barrier point. combineLatest)
* Exchanger (A synchronization point at which threads can pair and swap elements within pairs. Each thread presents some object on entry to the exchange method, matches with a partner thread, and receives its partner's object on return.)
* ForkJoinTask (Abstract base class for tasks that run within a ForkJoinPool. A ForkJoinTask is a thread-like entity that is much lighter weight than a normal thread. Huge numbers of tasks and subtasks may be hosted by a small number of actual threads in a ForkJoinPool, at the price of some usage limitations.)
* Phaser (A reusable synchronization barrier, similar in functionality to CyclicBarrier and CountDownLatch but supporting more flexible usage.)
### Executors
* ThreadPoolExecutor (An ExecutorService that executes each submitted task using one of possibly several pooled threads, normally configured using Executors factory methods.)
* ScheduledThreadPoolExecutor (A ThreadPoolExecutor that can additionally schedule commands to run after a given delay, or to execute periodically.)
### Dalvik GC 
* Если приближается к лимиту по heap очищает young generation, concurrent, preserving
* Угроза OutOfMemoryError очищает все generation, синхронно, non-preserving
* Руты это переменные в stack или статические поля, если объект недоступен от рута то он garbage
* Mark-Sweep алгоритм, первая стадия маркировка всех объектов от рутов, вторая проход по всему heap и удаление не маркированных объектов
### Annotation processor
* отрабатывает в compile time
* наследуется от AbstractProcessor
* объявление аннотации @interface
* вшитые @deprecated, @override, @suppressWarnings
* параметры @Retention, @Target

