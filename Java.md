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
* AtomicInteger
* AtomicLong
* AtomicBoolean
* AtomicReference
### Locks
* Semaphore
* ReentrantLock
* ReentrantReadWriteLock
* CountDownLatch
* CyclicBarrier
* Exchanger
* ForkJoinTask
* Phaser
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

