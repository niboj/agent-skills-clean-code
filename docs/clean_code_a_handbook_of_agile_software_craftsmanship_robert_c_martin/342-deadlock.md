# Deadlock

335
Deadlock

Multithread Calculation of Throughput

If it is possible to retrieve pages in any order and process the pages independently, then it
is possible to use multiple threads to increase throughput. What happens if we use three
threads? How many pages can we acquire in the same time?
As you can see in Figure A-2, the multithreaded solution allows the process-bound
parsing of the pages to overlap with the I/O-bound reading of the pages. In an idealized
world this means that the processor is fully utilized. Each one-second page read is over-
lapped with two parses. Thus, we can process two pages per second, which is three times
the throughput of the single-threaded solution.

Figure A-2
Three concurrent threads

Deadlock

Imagine a Web application with two shared resource pools of some ﬁnite size:

• A pool of database connections for local work in process storage
• A pool of MQ connections to a master repository

Assume there are two operations in this application, create and update:

• Create—Acquire connection to master repository and database. Talk to service master 
repository and then store work in local work in process database.

![Image extraite page 366](./images/image-049.png)

336
Appendix A: Concurrency II

• Update—Acquire connection to database and then master repository. Read from work 
in process database and then send to the master repository

What happens when there are more users than the pool sizes? Consider each pool has
a size of ten.
• Ten users attempt to use create, so all ten database connections are acquired, and each 
thread is interrupted after acquiring a database connection but before acquiring a con-
nection to the master repository.
• Ten users attempt to use update, so all ten master repository connections are acquired, 
and each thread is interrupted after acquiring the master repository but before acquir-
ing a database connection.
• Now the ten “create” threads must wait to acquire a master repository connection, but 
the ten “update” threads must wait to acquire a database connection.
• Deadlock. The system never recovers.

This might sound like an unlikely situation, but who wants a system that freezes solid
every other week? Who wants to debug a system with symptoms that are so difﬁcult to
reproduce? This is the kind of problem that happens in the ﬁeld, then takes weeks to solve.
A typical “solution” is to introduce debugging statements to ﬁnd out what is happen-
ing. Of course, the debug statements change the code enough so that the deadlock happens
in a different situation and takes months to again occur.4

To really solve the problem of deadlock, we need to understand what causes it. There
are four conditions required for deadlock to occur:

• Mutual exclusion
• Lock & wait
• No preemption
• Circular wait

Mutual Exclusion

Mutual exclusion occurs when multiple threads need to use the same resources and those
resources

• Cannot be used by multiple threads at the same time.
• Are limited in number.

A common example of such a resource is a database connection, a ﬁle open for write, a
record lock, or a semaphore.

4.
For example, someone adds some debugging output and the problem “disappears.” The debugging code “ﬁxes” the problem 
so it remains in the system.

337
Deadlock

Lock & Wait

Once a thread acquires a resource, it will not release the resource until it has acquired all
of the other resources it requires and has completed its work.

No Preemption

One thread cannot take resources away from another thread. Once a thread holds a
resource, the only way for another thread to get it is for the holding thread to release it.

Circular Wait

This is also referred to as the deadly embrace. Imagine two threads, T1 and T2, and two
resources, R1 and R2. T1 has R1, T2 has R2. T1 also requires R2, and T2 also requires R1.
This gives something like Figure A-3:

Figure A-3

All four of these conditions must hold for deadlock to be possible. Break any one of these
conditions and deadlock is not possible.

Breaking Mutual Exclusion

One strategy for avoiding deadlock is to sidestep the mutual exclusion condition. You
might be able to do this by

• Using resources that allow simultaneous use, for example, AtomicInteger.
• Increasing the number of resources such that it equals or exceeds the number of com-
peting threads.
• Checking that all your resources are free before seizing any.

Unfortunately, most resources are limited in number and don’t allow simultaneous
use. And it’s not uncommon for the identity of the second resource to be predicated on the
results of operating on the ﬁrst. But don’t be discouraged; there are three conditions left.

![Image extraite page 368](./images/image-050.png)

338
Appendix A: Concurrency II

Breaking Lock & Wait

You can also eliminate deadlock if you refuse to wait. Check each resource before you
seize it, and release all resources and start over if you run into one that’s busy. 
This approach introduces several potential problems:

• Starvation—One thread keeps being unable to acquire the resources it needs (maybe it 
has a unique combination of resources that seldom all become available).
• Livelock—Several threads might get into lockstep and all acquire one resource and 
then release one resource, over and over again. This is especially likely with simplistic 
CPU scheduling algorithms (think embedded devices or simplistic hand-written 
thread balancing algorithms).

Both of these can cause poor throughput. The ﬁrst results in low CPU utilization,
whereas the second results in high and useless CPU utilization. 
As inefﬁcient as this strategy sounds, it’s better than nothing. It has the beneﬁt that it
can almost always be implemented if all else fails.

Breaking Preemption

Another strategy for avoiding deadlock is to allow threads to take resources away from
other threads. This is usually done through a simple request mechanism. When a thread
discovers that a resource is busy, it asks the owner to release it. If the owner is also waiting
for some other resource, it releases them all and starts over. 
This is similar to the previous approach but has the beneﬁt that a thread is allowed to
wait for a resource. This decreases the number of startovers. Be warned, however, that
managing all those requests can be tricky.

Breaking Circular Wait

This is the most common approach to preventing deadlock. For most systems it requires
no more than a simple convention agreed to by all parties.
In the example above with Thread 1 wanting both Resource 1 and Resource 2 and
Thread 2 wanting both Resource 2 and then Resource 1, simply forcing both Thread 1 and
Thread 2 to allocate resources in the same order makes circular wait impossible.
More generally, if all threads can agree on a global ordering of resources and if they
all allocate resources in that order, then deadlock is impossible. Like all the other strate-
gies, this can cause problems:

• The order of acquisition might not correspond to the order of use; thus a resource 
acquired at the start might not be used until the end. This can cause resources to be 
locked longer than strictly necessary.
