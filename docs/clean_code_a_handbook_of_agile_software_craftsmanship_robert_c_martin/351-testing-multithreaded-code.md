# Testing Multithreaded Code

339
Testing Multithreaded Code

• Sometimes you cannot impose an order on the acquisition of resources. If the ID of 
the second resource comes from an operation performed on the ﬁrst, then ordering is 
not feasible.

So there are many ways to avoid deadlock. Some lead to starvation, whereas others
make heavy use of the CPU and reduce responsiveness. TANSTAAFL!5

Isolating the thread-related part of your solution to allow for tuning and experimenta-
tion is a powerful way to gain the insights needed to determine the best strategies.

Testing Multithreaded Code

How can we write a test to demonstrate the following code is broken?

01: public class ClassWithThreadingProblem {
02:    int nextId;
03:
04:    public int takeNextId() {
05:        return nextId++;
06:    }
07:}

Here’s a description of a test that will prove the code is broken:

• Remember the current value of nextId.
• Create two threads, both of which call takeNextId() once.
• Verify that nextId is two more than what we started with.
• Run this until we demonstrate that nextId was only incremented by one instead 
of two.

Listing A-2 shows such a test:

Listing A-2 
ClassWithThreadingProblemTest.java

01: package example;
02: 
03: import static org.junit.Assert.fail;
04: 
05: import org.junit.Test;
06: 
07: public class ClassWithThreadingProblemTest {
08:     @Test
09:     public void twoThreadsShouldFailEventually() throws Exception {
10:         final ClassWithThreadingProblem classWithThreadingProblem 
                = new ClassWithThreadingProblem();
11:

5.
There ain’t no such thing as a free lunch.

340
Appendix A: Concurrency II

Listing A-2 (continued)
ClassWithThreadingProblemTest.java

12:         Runnable runnable = new Runnable() {
13:             public void run() {
14:                 classWithThreadingProblem.takeNextId();
15:             }
16:         };
17: 
18:         for (int i = 0; i < 50000; ++i) {
19:             int startingId = classWithThreadingProblem.lastId;
20:             int expectedResult = 2 + startingId;
21: 
22:             Thread t1 = new Thread(runnable);
23:             Thread t2 = new Thread(runnable);
24:             t1.start();
25:             t2.start();
26:             t1.join();
27:             t2.join();
28: 
29:             int endingId = classWithThreadingProblem.lastId;
30: 
31:             if (endingId != expectedResult)
32:                 return;
33:         }
34: 
35:         fail("Should have exposed a threading issue but it did not.");
36:     }
37: }

Line
Description

10
Create a single instance of ClassWithThreadingProblem. Note, we must use
the ﬁnal keyword because we use it below in an anonymous inner class.

12–16
Create an anonymous inner class that uses the single instance of
ClassWithThreadingProblem.

18
Run this code “enough” times to demonstrate that the code failed, but not
so much that the test “takes too long.” This is a balancing act; we don’t
want to wait too long to demonstrate failure. Picking this number is hard—
although later we’ll see that we can greatly reduce this number.

19
Remember the starting value. This test is trying to prove that the code in
ClassWithThreadingProblem is broken. If this test passes, it proved that the
code was broken. If this test fails, the test was unable to prove that the code
is broken.

20
We expect the ﬁnal value to be two more than the current value.

22–23
Create two threads, both of which use the object we created in lines 12–16.
This gives us the potential of two threads trying to use our single instance
of ClassWithThreadingProblem and interfering with each other.

### Tableau 1 (page 371)

| Line | Description |
| --- | --- |
| 10 | Create a single instance of ClassWithThreadingProblem. Note, we must use the final keyword because we use it below in an anonymous inner class. |
| 12–16 | Create an anonymous inner class that uses the single instance of ClassWithThreadingProblem. |
| 18 | Run this code “enough” times to demonstrate that the code failed, but not so much that the test “takes too long.” This is a balancing act; we don’t want to wait too long to demonstrate failure. Picking this number is hard— although later we’ll see that we can greatly reduce this number. |
| 19 | Remember the starting value. This test is trying to prove that the code in ClassWithThreadingProblem is broken. If this test passes, it proved that the code was broken. If this test fails, the test was unable to prove that the code is broken. |
| 20 | We expect the final value to be two more than the current value. |
| 22–23 | Create two threads, both of which use the object we created in lines 12–16. This gives us the potential of two threads trying to use our single instance of ClassWithThreadingProblem and interfering with each other. |

341
Testing Multithreaded Code

Line
Description

24–25
Make our two threads eligible to run.

26–27
Wait for both threads to ﬁnish before we check the results.

29
Record the actual ﬁnal value.

31–32
Did our endingId differ from what we expected? If so, return end the test—
we’ve proven that the code is broken. If not, try again.

35
If we got to here, our test was unable to prove the production code was bro-
ken in a “reasonable” amount of time; our code has failed. Either the code
is not broken or we didn’t run enough iterations to get the failure condition
to occur.

This test certainly sets up the conditions for a concurrent update problem. However,
the problem occurs so infrequently that the vast majority of times this test won’t detect it.
Indeed, to truly detect the problem we need to set the number of iterations to over one
million. Even then, in ten executions with a loop count of 1,000,000, the problem occurred
only once. That means we probably ought to set the iteration count to well over one hun-
dred million to get reliable failures. How long are we prepared to wait?
Even if we tuned the test to get reliable failures on one machine, we’ll probably have
to retune the test with different values to demonstrate the failure on another machine,
operating system, or version of the JVM. 
And this is a simple problem. If we cannot demonstrate broken code easily with this
problem, how will we ever detect truly complex problems?
So what approaches can we take to demonstrate this simple failure? And, more impor-
tantly, how can we write tests that will demonstrate failures in more complex code? How
will we be able to discover if our code has failures when we do not know where to look?
Here are a few ideas:

• Monte Carlo Testing. Make tests ﬂexible, so they can be tuned. Then run the test over 
and over—say on a test server—randomly changing the tuning values. If the tests ever 
fail, the code is broken. Make sure to start writing those tests early so a continuous 
integration server starts running them soon. By the way, make sure you carefully log 
the conditions under which the test failed.

• Run the test on every one of the target deployment platforms. Repeatedly. Continu-
ously. The longer the tests run without failure, the more likely that

– The production code is correct or

– The tests aren’t adequate to expose problems.
• Run the tests on a machine with varying loads. If you can simulate loads close to a 
production environment, do so.

### Tableau 1 (page 372)

| Line | Description |
| --- | --- |
| 24–25 | Make our two threads eligible to run. |
| 26–27 | Wait for both threads to finish before we check the results. |
| 29 | Record the actual final value. |
| 31–32 | Did our endingId differ from what we expected? If so, return end the test— we’ve proven that the code is broken. If not, try again. |
| 35 | If we got to here, our test was unable to prove the production code was bro- ken in a “reasonable” amount of time; our code has failed. Either the code is not broken or we didn’t run enough iterations to get the failure condition to occur. |
