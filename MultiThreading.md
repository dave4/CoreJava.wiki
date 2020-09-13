MultiThreading

1. ThreadLocal 
   -ThreadSafe --
   Per thread instance for memory effieciency and thread safety

	Use Case 1- DateFormater for birthday service , you create 1000 date formater object or create thread local data formater object which can be used per thread
		-- initialValue 
		-- ThreadLocal get
	Use Case 2- Per thread context

2. Concurrency 
   Shared resource is to be accessed / updated 
   multiple task need to coordinate
   
   To deal with concurrency in java 
    - Locks
	- Synechronized 
	- Atomic classes
	- Concurrent DataStructure
	- CompletableFuture
	- CountdownLatch/Phaser/Cyclicbarrier/Semaphore

3. Parallelism 
   Is doing lot of things at once 
   To deal with parallelism 
   Thread
   ThreadPool
		ExecutorService
		ForkJoinPool
		CustomThreadPool
		
	Required > 1CPU cores
	
	