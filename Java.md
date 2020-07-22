### Object methods
###
### References
* Strong
* Weak
* Soft
* Phantom
### Multithreding
* Thread
* Executor
### Wildcard
* Upper bounded <? extends Number> (erases to Number)
* Lower bounded <? super Integer> (erases to Number)
* Unbounded <?> (erases to Object)
### Collections
ArrayList
LinkedList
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

