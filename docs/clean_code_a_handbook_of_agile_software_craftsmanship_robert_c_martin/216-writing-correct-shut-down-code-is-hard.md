# Writing Correct Shut-Down Code Is Hard

186
Chapter 13: Concurrency

Writing Correct Shut-Down Code Is Hard

Writing a system that is meant to stay live and run forever is different from writing some-
thing that works for awhile and then shuts down gracefully.
Graceful shutdown can be hard to get correct. Common problems involve deadlock,15

with threads waiting for a signal to continue that never comes. 
For example, imagine a system with a parent thread that spawns several child threads
and then waits for them all to ﬁnish before it releases its resources and shuts down. What if
one of the spawned threads is deadlocked? The parent will wait forever, and the system
will never shut down. 
Or consider a similar system that has been instructed to shut down. The parent tells all
the spawned children to abandon their tasks and ﬁnish. But what if two of the children
were operating as a producer/consumer pair. Suppose the producer receives the signal
from the parent and quickly shuts down. The consumer might have been expecting a mes-
sage from the producer and be blocked in a state where it cannot receive the shutdown sig-
nal. It could get stuck waiting for the producer and never ﬁnish, preventing the parent from
ﬁnishing as well.
Situations like this are not at all uncommon. So if you must write concurrent code that
involves shutting down gracefully, expect to spend much of your time getting the shut-
down to happen correctly.
Recommendation: Think about shut-down early and get it working early. It’s going to
take longer than you expect. Review existing algorithms because this is probably harder
than you think.

Testing Threaded Code

Proving that code is correct is impractical. Testing does not guarantee correctness. How-
ever, good testing can minimize risk. This is all true in a single-threaded solution. As soon
as there are two or more threads using the same code and working with shared data, things
get substantially more complex.
Recommendation: Write tests that have the potential to expose problems and then
run them frequently, with different programatic conﬁgurations and system conﬁgurations
and load. If tests ever fail, track down the failure. Don’t ignore a failure just because the
tests pass on a subsequent run.
That is a whole lot to take into consideration. Here are a few more ﬁne-grained
recommendations:

• Treat spurious failures as candidate threading issues.

• Get your nonthreaded code working ﬁrst.

15. See “Deadlock” on page 335.

187
Testing Threaded Code

• Make your threaded code pluggable.

• Make your threaded code tunable.

• Run with more threads than processors.

• Run on different platforms.

• Instrument your code to try and force failures.

Treat Spurious Failures as Candidate Threading Issues

Threaded code causes things to fail that “simply cannot fail.” Most developers do not have
an intuitive feel for how threading interacts with other code (authors included). Bugs in
threaded code might exhibit their symptoms once in a thousand, or a million, executions.
Attempts to repeat the systems can be frustratingly. This often leads developers to write off
the failure as a cosmic ray, a hardware glitch, or some other kind of “one-off.” It is best to
assume that one-offs do not exist. The longer these “one-offs” are ignored, the more code
is built on top of a potentially faulty approach.
Recommendation: Do not ignore system failures as one-offs.

Get Your Nonthreaded Code Working First

This may seem obvious, but it doesn’t hurt to reinforce it. Make sure code works outside
of its use in threads. Generally, this means creating POJOs that are called by your threads.
The POJOs are not thread aware, and can therefore be tested outside of the threaded envi-
ronment. The more of your system you can place in such POJOs, the better.
Recommendation: Do not try to chase down nonthreading bugs and threading bugs
at the same time. Make sure your code works outside of threads.

Make Your Threaded Code Pluggable

Write the concurrency-supporting code such that it can be run in several conﬁgurations:

• One thread, several threads, varied as it executes

• Threaded code interacts with something that can be both real or a test double.

• Execute with test doubles that run quickly, slowly, variable.

• Conﬁgure tests so they can run for a number of iterations.

Recommendation: Make your thread-based code especially pluggable so that you
can run it in various conﬁgurations.

Make Your Threaded Code Tunable

Getting the right balance of threads typically requires trial an error. Early on, ﬁnd ways to
time the performance of your system under different conﬁgurations. Allow the number of

188
Chapter 13: Concurrency

threads to be easily tuned. Consider allowing it to change while the system is running.
Consider allowing self-tuning based on throughput and system utilization.

Run with More Threads Than Processors

Things happen when the system switches between tasks. To encourage task swapping, run
with more threads than processors or cores. The more frequently your tasks swap, the more
likely you’ll encounter code that is missing a critical section or causes deadlock.

Run on Different Platforms

In the middle of 2007 we developed a course on concurrent programming. The course
development ensued primarily under OS X. The class was presented using Windows XP
running under a VM. Tests written to demonstrate failure conditions did not fail as fre-
quently in an XP environment as they did running on OS X. 
In all cases the code under test was known to be incorrect. This just reinforced the fact
that different operating systems have different threading policies, each of which impacts
the code’s execution. Multithreaded code behaves differently in different environments.16

You should run your tests in every potential deployment environment.
Recommendation: Run your threaded code on all target platforms early and often.

Instrument Your Code to Try and Force Failures

It is normal for ﬂaws in concurrent code to hide. Simple tests often don’t expose them.
Indeed, they often hide during normal processing. They might show up once every few
hours, or days, or weeks! 
The reason that threading bugs can be infrequent, sporadic, and hard to repeat, is that
only a very few pathways out of the many thousands of possible pathways through a vul-
nerable section actually fail. So the probability that a failing pathway is taken can be star-
tlingly low. This makes detection and debugging very difﬁcult.
How might you increase your chances of catching such rare occurrences? You can
instrument your code and force it to run in different orderings by adding calls to methods
like Object.wait(), Object.sleep(), Object.yield() and Object.priority().
Each of these methods can affect the order of execution, thereby increasing the odds
of detecting a ﬂaw. It’s better when broken code fails as early and as often as possible.
There are two options for code instrumentation:

• Hand-coded

• Automated

16.  Did you know that the threading model in Java does not guarantee preemptive threading? Modern OS’s support preemptive 
threading, so you get that “for free.” Even so, it not guaranteed by the JVM.

189
Testing Threaded Code

Hand-Coded

You can insert calls to wait(), sleep(), yield(), and priority() in your code by hand. It
might be just the thing to do when you’re testing a particularly thorny piece of code. 
Here is an example of doing just that:

public synchronized String nextUrlOrNull() {
    if(hasNext()) {
        String url = urlGenerator.next();
        Thread.yield(); // inserted for testing.
        updateHasNext();
        return url;
    } 
    return null;
}

The inserted call to yield() will change the execution pathways taken by the code and
possibly cause the code to fail where it did not fail before. If the code does break, it was
not because you added a call to yield().17 Rather, your code was broken and this simply
made the failure evident.
There are many problems with this approach:

• You have to manually ﬁnd appropriate places to do this.

• How do you know where to put the call and what kind of call to use?

• Leaving such code in a production environment unnecessarily slows the code down.

• It’s a shotgun approach. You may or may not ﬁnd ﬂaws. Indeed, the odds aren’t with you.

What we need is a way to do this during testing but not in production. We also need to
easily mix up conﬁgurations between different runs, which results in increased chances of
ﬁnding errors in the aggregate.
Clearly, if we divide our system up into POJOs that know nothing of threading and
classes that control the threading, it will be easier to ﬁnd appropriate places to instrument
the code. Moreover, we could create many different test jigs that invoke the POJOs under
different regimes of calls to sleep, yield, and so on.

Automated

You could use tools like an Aspect-Oriented Framework, CGLIB, or ASM to programmat-
ically instrument your code. For example, you could use a class with a single method:

public class ThreadJigglePoint {
    public static void jiggle() {
    }
}

17. This is not strictly the case. Since the JVM does not guarantee preemptive threading, a particular algorithm might always 
work on an OS that does not preempt threads. The reverse is also possible but for different reasons.
