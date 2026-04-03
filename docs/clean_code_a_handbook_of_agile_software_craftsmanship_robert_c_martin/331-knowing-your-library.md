# Knowing Your Library

326
Appendix A: Concurrency II

Imagine the case where the ﬁrst thread completes the ﬁrst three instructions, up to and
including GETFIELD, and then it is interrupted. A second thread takes over and performs
the entire method, incrementing lastId by one; it gets 43 back. Then the ﬁrst thread picks up
where it left off; 42 is still on the operand stack because that was the value of lastId when it
executed GETFIELD. It adds one to get 43 again and stores the result. The value 43 is
returned to the ﬁrst thread as well. The result is that one of the increments is lost because the
ﬁrst thread stepped on the second thread after the second thread interrupted the ﬁrst thread.
Making the getNexId() method synchronized ﬁxes this problem.

Conclusion

An intimate understanding of byte-code is not necessary to understand how threads can
step on each other. If you can understand this one example, it should demonstrate the pos-
sibility of multiple threads stepping on each other, which is enough knowledge.
That being said, what this trivial example demonstrates is a need to understand the
memory model enough to know what is and is not safe. It is a common misconception that
the ++ (pre- or post-increment) operator is atomic, and it clearly is not. This means you
need to know:

• Where there are shared objects/values
• The code that can cause concurrent read/update issues
• How to guard such concurrent issues from happening

Knowing Your Library

Executor Framework

As demonstrated in the ExecutorClientScheduler.java on page 321, the Executor frame-
work introduced in Java 5 allows for sophisticated execution using thread pools. This is a
class in the java.util.concurrent package.
If you are creating threads and are not using a thread pool or are using a hand-written
one, you should consider using the Executor. It will make your code cleaner, easier to fol-
low, and smaller.
The Executor framework will pool threads, resize automatically, and recreate threads
if necessary. It also supports futures, a common concurrent programming construct. The
Executor framework works with classes that implement Runnable and also works with
classes that implement the Callable interface. A Callable looks like a Runnable, but it can
return a result, which is a common need in multithreaded solutions.
A future is handy when code needs to execute multiple, independent operations and
wait for both to ﬁnish:

public String processRequest(String message) throws Exception {
    Callable<String> makeExternalCall = new Callable<String>() {

327
Knowing Your Library

public String call() throws Exception {
            String result = "";
            // make external request
            return result;
        }
    };

Future<String> result = executorService.submit(makeExternalCall);
    String partialResult = doSomeLocalProcessing();
    return result.get() + partialResult;
}

In this example, the method starts executing the makeExternalCall object. The method con-
tinues other processing. The ﬁnal line calls result.get(), which blocks until the future
completes.

Nonblocking Solutions

The Java 5 VM takes advantage of modern processor design, which supports reliable,
nonblocking updates. Consider, for example, a class that uses synchronization (and there-
fore blocking) to provide a thread-safe update of a value:

public class ObjectWithValue {
    private int value;
    public void synchronized incrementValue() { ++value; }
    public int getValue() { return value; }
}

Java 5 has a series of new classes for situations like this: AtomicBoolean,
AtomicInteger, and AtomicReference are three examples; there are several more. We can
rewrite the above code to use a nonblocking approach as follows:

public class ObjectWithValue {
    private AtomicInteger value = new AtomicInteger(0);

public void incrementValue() {
        value.incrementAndGet();
    }
    public int getValue() {
        return value.get();
    }
}

Even though this uses an object instead of a primitive and sends messages like
incrementAndGet() instead of ++, the performance of this class will nearly always beat the
previous version. In some cases it will only be slightly faster, but the cases where it will be
slower are virtually nonexistent.
How is this possible? Modern processors have an operation typically called Compare
and Swap (CAS). This operation is analogous to optimistic locking in databases, whereas
the synchronized version is analogous to pessimistic locking.

328
Appendix A: Concurrency II

The synchronized keyword always acquires a lock, even when a second thread is not
trying to update the same value. Even though the performance of intrinsic locks has
improved from version to version, they are still costly. 
The nonblocking version starts with the assumption that multiple threads generally do
not modify the same value often enough that a problem will arise. Instead, it efﬁciently
detects whether such a situation has occurred and retries until the update happens success-
fully. This detection is almost always less costly than acquiring a lock, even in moderate to
high contention situations. 
How does the Virtual Machine accomplish this? The CAS operation is atomic. Logi-
cally, the CAS operation looks something like the following:

int variableBeingSet;

void simulateNonBlockingSet(int newValue) {
    int currentValue;
    do {
        currentValue = variableBeingSet
    } while(currentValue != compareAndSwap(currentValue, newValue));
}

int synchronized compareAndSwap(int currentValue, int newValue) {
    if(variableBeingSet == currentValue) {
        variableBeingSet = newValue;
        return currentValue;
    }
    return variableBeingSet;    
}

When a method attempts to update a shared variable, the CAS operation veriﬁes that
the variable getting set still has the last known value. If so, then the variable is changed. If
not, then the variable is not set because another thread managed to get in the way. The
method making the attempt (using the CAS operation) sees that the change was not made
and retries.

Nonthread-Safe Classes

There are some classes that are inherently not thread safe. Here are a few examples:

•
SimpleDateFormat
• Database Connections
• Containers in java.util
• Servlets

Note that some collection classes have individual methods that are thread-safe. However,
any operation that involves calling more than one method is not. For example, if you do
not want to replace something in a HashTable because it is already there, you might write
the following code:

if(!hashTable.containsKey(someKey)) {
    hashTable.put(someKey, new SomeValue());
}
