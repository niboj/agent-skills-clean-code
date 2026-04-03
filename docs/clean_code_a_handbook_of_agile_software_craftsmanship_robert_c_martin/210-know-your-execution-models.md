# Know Your Execution Models

183
Know Your Execution Models

ConcurrentHashMap implementation performs better than HashMap in nearly all situations. It
also allows for simultaneous concurrent reads and writes, and it has methods supporting
common composite operations that are otherwise not thread safe. If Java 5 is the deploy-
ment environment, start with ConcurrentHashMap.
There are several other kinds of classes added to support advanced concurrency
design. Here are a few examples:

ReentrantLock
A lock that can be acquired in one method and released in another.

Semaphore
An implementation of the classic semaphore, a lock with a count.

CountDownLatch
A lock that waits for a number of events before releasing all
threads waiting on it. This allows all threads to have a fair chance
of starting at about the same time.

Recommendation: Review the classes available to you. In the case of Java, become
familiar with java.util.concurrent, java.util.concurrent.atomic, java.util.concurrent.locks.

Know Your Execution Models

There are several different ways to partition behavior in a concurrent application. To dis-
cuss them we need to understand some basic deﬁnitions.

Bound Resources
Resources of a ﬁxed size or number used in a concurrent environ-
ment. Examples include database connections and ﬁxed-size read/
write buffers.

Mutual Exclusion
Only one thread can access shared data or a shared resource at a
time.

Starvation
One thread or a group of threads is prohibited from proceeding
for an excessively long time or forever. For example, always let-
ting fast-running threads through ﬁrst could starve out longer run-
ning threads if there is no end to the fast-running threads.

Deadlock
Two or more threads waiting for each other to ﬁnish. Each thread
has a resource that the other thread requires and neither can ﬁnish
until it gets the other resource.

Livelock
Threads in lockstep, each trying to do work but ﬁnding another
“in the way.” Due to resonance, threads continue trying to
make progress but are unable to for an excessively long time—
or forever.

Given these deﬁnitions, we can now discuss the various execution models used in
concurrent programming.

### Tableau 1 (page 214)

| ReentrantLock | A lock that can be acquired in one method and released in another. |
| --- | --- |
| Semaphore | An implementation of the classic semaphore, a lock with a count. |
| CountDownLatch | A lock that waits for a number of events before releasing all threads waiting on it. This allows all threads to have a fair chance of starting at about the same time. |

### Tableau 2 (page 214)

| Bound Resources | Resources of a fixed size or number used in a concurrent environ- ment. Examples include database connections and fixed-size read/ write buffers. |
| --- | --- |
| Mutual Exclusion | Only one thread can access shared data or a shared resource at a time. |
| Starvation | One thread or a group of threads is prohibited from proceeding for an excessively long time or forever. For example, always let- ting fast-running threads through first could starve out longer run- ning threads if there is no end to the fast-running threads. |
| Deadlock | Two or more threads waiting for each other to finish. Each thread has a resource that the other thread requires and neither can finish until it gets the other resource. |
| Livelock | Threads in lockstep, each trying to do work but finding another “in the way.” Due to resonance, threads continue trying to make progress but are unable to for an excessively long time— or forever. |

184
Chapter 13: Concurrency

Producer-Consumer9

One or more producer threads create some work and place it in a buffer or queue. One or
more consumer threads acquire that work from the queue and complete it. The queue
between the producers and consumers is a bound resource. This means producers must
wait for free space in the queue before writing and consumers must wait until there is
something in the queue to consume. Coordination between the producers and consumers
via the queue involves producers and consumers signaling each other. The producers write
to the queue and signal that the queue is no longer empty. Consumers read from the queue
and signal that the queue is no longer full. Both potentially wait to be notiﬁed when they
can continue.

Readers-Writers10

When you have a shared resource that primarily serves as a source of information for read-
ers, but which is occasionally updated by writers, throughput is an issue. Emphasizing
throughput can cause starvation and the accumulation of stale information. Allowing
updates can impact throughput. Coordinating readers so they do not read something a
writer is updating and vice versa is a tough balancing act. Writers tend to block many read-
ers for a long period of time, thus causing throughput issues. 
The challenge is to balance the needs of both readers and writers to satisfy correct
operation, provide reasonable throughput and avoiding starvation. A simple strategy
makes writers wait until there are no readers before allowing the writer to perform an
update. If there are continuous readers, however, the writers will be starved. On the other
hand, if there are frequent writers and they are given priority, throughput will suffer. Find-
ing that balance and avoiding concurrent update issues is what the problem addresses.

Dining Philosophers11

Imagine a number of philosophers sitting around a circular table. A fork is placed to the
left of each philosopher. There is a big bowl of spaghetti in the center of the table. The
philosophers spend their time thinking unless they get hungry. Once hungry, they pick
up the forks on either side of them and eat. A philosopher cannot eat unless he is holding
two forks. If the philosopher to his right or left is already using one of the forks he
needs, he must wait until that philosopher ﬁnishes eating and puts the forks back down.
Once a philosopher eats, he puts both his forks back down on the table and waits until he
is hungry again.
Replace philosophers with threads and forks with resources and this problem is simi-
lar to many enterprise applications in which processes compete for resources. Unless care-
fully designed, systems that compete in this way can experience deadlock, livelock,
throughput, and efﬁciency degradation.

9. [http://en.wikipedia.org/wiki/Producer-consumer](http://en.wikipedia.org/wiki/Producer-consumer)
10. [http://en.wikipedia.org/wiki/Readers-writers_problem](http://en.wikipedia.org/wiki/Readers-writers_problem)
11. [http://en.wikipedia.org/wiki/Dining_philosophers_problem](http://en.wikipedia.org/wiki/Dining_philosophers_problem)

### Liens (page 215)

- [http://en.wikipedia.org/wiki/Producer-consumer](http://en.wikipedia.org/wiki/Producer-consumer)
- [http://en.wikipedia.org/wiki/Readers-writers_problem](http://en.wikipedia.org/wiki/Readers-writers_problem)
- [http://en.wikipedia.org/wiki/Dining_philosophers_problem](http://en.wikipedia.org/wiki/Dining_philosophers_problem)
