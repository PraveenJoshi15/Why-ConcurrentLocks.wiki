Welcome to the Why-Concurrent Locks wiki!

Synchronized keyword is considered rather rigid under certain circumstances.For example, if a thread is already executing inside a synchronized block and another thread tries to enter the block, it has to wait until the currently running thread exits the block. As long as the thread does not enter the synchronized block it remains blocked and cannot be interrupted.
Any thread can acquire the lock once the synchronized thread is exited by a currently running thread. This may lead to starvation of some(unlucky?) thread.
Synchronized blocks don’t offer any mechanism to query the status of “waiting queue” of threads for a particular resource.
The synchronized block have to be present within the same method. A synchronized block cannot start in one method and end in another.

The ReentrantLock was provided in the java.util.concurrent.lock, which provides extrinsic locking mechanism.
ReentrantLock Class provides a constructor that optionally takes a boolean parameter fair. When more than one thread are competing for the same lock, the lock favors granting access to the longest waiting thread.(The reader should not misunderstand this as a means to guarantee fairness in Thread scheduling.)
ReentrantLock Class provides a number of ways to acquire locks. The tryLock() and the tryLock(long timeout, TimeUnit unit) methods provide means for the threads to time-out while waiting for a lock instead of indefinitely waiting till lock is acquired.
It also provides us methods which provide information about list of Threads waiting for acquiring the lock and are queued.
Also, the lockInterruptibly() method provides the mechanism to interrupt a thread while it has acquired the lock. This method however, throws Interrupted Exception if the thread is still waiting for the lock.