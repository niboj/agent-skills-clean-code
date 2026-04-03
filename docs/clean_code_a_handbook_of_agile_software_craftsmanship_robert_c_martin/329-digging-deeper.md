# Digging Deeper

323
Possible Paths of Execution

Calculating the Possible Orderings (continued)

So we want the permutations of N 1’s, N 2’s, . . . and N T’s. This is
really just the permutations of N * T things taken N * T at a time, which is
(N * T )!, but with all the duplicates removed. So the trick is to count the
duplicates and subtract that from (N * T )!.

Given two steps and two threads, how many duplicates are there? Each
four-digit string has two 1s and two 2s. Each of those pairs could be
swapped without changing the sense of the string. You could swap the 1s or
the 2s both, or neither. So there are four isomorphs for each string, which
means that there are three duplicates. So three out of four of the options are
duplicates; alternatively one of four of the permutations are NOT dupli-
cates. 4! * .25 = 6.  So this reasoning seems to work.

How many duplicates are there? In the case where N = 2 and T = 2, I
could swap the 1s, the 2s, or both. In the case where N = 2 and T = 3, I
could swap the 1s, the 2s, the 3s, 1s and 2s, 1s and 3s, or 2s and 3s. Swap-
ping is just the permutations of N. Let’s say there are P permutations of N.
The number of different ways to arrange those permutations are P**T.

So the number of possible isomorphs is N!**T. And so the number of
paths is (T*N)!/(N!**T). Again, in our T = 2, N = 2 case we get 6 (24/4).

For N = 2 and T = 3 we get 720/8 = 90.
For N = 3 and T = 3 we get 9!/6^3 = 1680.

For our simple case of one line of Java code, which equates to eight lines of byte-code
and two threads, the total number of possible paths of execution is 12,870. If the type of
lastIdUsed is a long, then every read/write becomes two operations instead of one, and the
number of possible orderings becomes 2,704,156.
What happens if we make one change to this method?

public synchronized void incrementValue() {
    ++lastIdUsed;
}

The number of possible execution pathways becomes two for two threads and N! in the
general case.

Digging Deeper

What about the surprising result that two threads could both call the method once (before
we added synchronized) and get the same numeric result? How is that possible? First
things ﬁrst.
What is an atomic operation? We can deﬁne an atomic operation as any operation that
is uninterruptable. For example, in the following code, line 5, where 0 is assigned to
lastid, is atomic because according to the Java Memory model, assignment to a 32-bit
value is uninterruptable.

324
Appendix A: Concurrency II

01: public class Example {
02:    int lastId;
03:
04:    public void resetId() {
05:        value = 0;
06:    }
07: 
08:    public int getNextId() {
09:        ++value;
10:    }
11:}

What happens if we change type of lastId from int to long? Is line 5 still atomic?
Not according to the JVM speciﬁcation. It could be atomic on a particular processor,
but according to the JVM speciﬁcation, assignment to any 64-bit value requires two
32-bit assignments. This means that between the ﬁrst 32-bit assignment and the second
32-bit assignment, some other thread could sneak in and change one of the values. 
What about the pre-increment operator, ++, on line 9? The pre-increment operator can
be interrupted, so it is not atomic. To understand, let’s review the byte-code of both of these
methods in detail. 
Before we go any further, here are three deﬁnitions that will be important:

• Frame—Every method invocation requires a frame. The frame includes the return 
address, any parameters passed into the method and the local variables deﬁned in the 
method. This is a standard technique used to deﬁne a call stack, which is used by 
modern languages to allow for basic function/method invocation and to allow for 
recursive invocation.
• Local variable—Any variables deﬁned in the scope of the method. All nonstatic meth-
ods have at least one variable, this, which represents the current object, the object 
that received the most recent message (in the current thread), which caused the 
method invocation.
• Operand stack—Many of the instructions in the Java Virtual Machine take parame-
ters. The operand stack is where those parameters are put. The stack is a standard 
last-in, ﬁrst-out (LIFO) data structure.

Here is the byte-code generated for resetId():

Mnemonic
Description
Operand 
Stack After

ALOAD 0
Load the 0th variable onto the operand stack.
What is the 0th variable? It is this., the current
object. When the method was called, the
receiver of the message, an instance of Example,
was pushed into the local variable array of the
frame created for method invocation. This is
always the ﬁrst variable put in every instance
method.

this

### Tableau 1 (page 355)

| Mnemonic | Description | Operand Stack After |
| --- | --- | --- |
| ALOAD 0 | Load the 0th variable onto the operand stack. What is the 0th variable? It is this., the current object. When the method was called, the receiver of the message, an instance of Example, was pushed into the local variable array of the frame created for method invocation. This is always the first variable put in every instance method. | this |

325
Possible Paths of Execution

Mnemonic
Description
Operand 
Stack After

ICONST_0
Put the constant value 0 onto the operand stack.
this, 0

PUTFIELD lastId
Store the top value on the stack (which is 0) into
the ﬁeld value of the object referred to by the
object reference one away from the top of the
stack, this.

<empty>

These three instructions are guaranteed to be atomic because, although the thread
executing them could be interrupted after any one of them, the information for the
PUTFIELD instruction (the constant value 0 on the top of the stack and the reference to
this one below the top, along with the ﬁeld value) cannot be touched by another thread.
So when the assignment occurs, we are guaranteed that the value 0 will be stored in the
ﬁeld value. The operation is atomic. The operands all deal with information local to the
method, so there is no interference between multiple threads. 
So if these three instructions are executed by ten threads, there are 4.38679733629e+24
possible orderings. However, there is only one possible outcome, so the different orderings
are irrelevant. It just so happens that the same outcome is guaranteed for longs in this case
as well. Why? All ten threads are assigning a constant value. Even if they interleave with
each other, the end result is the same.
With the ++ operation in the getNextId method, there are going to be problems.
Assume that lastId holds 42 at the beginning of this method. Here is the byte-code for this
new method:

Mnemonic
Description
Operand 
Stack After

ALOAD 0
Load this onto the operand stack
this

DUP
Copy the top of the stack. We now have two
copies of this on the operand stack.
this, this

GETFIELD lastId
Retrieve the value of the ﬁeld lastId from the
object pointed to on the top of the stack (this) and
store that value back on to the stack.

this, 42

ICONST_1
Push the integer constant 1 on the stack.
this, 42, 1

IADD
Integer add the top two values on the operand
stack and store the result back on to the operand
stack.

this, 43

DUP_X1
Duplicate the value 43 and put it before this.
43, this, 43

43

PUTFIELD value
Store the top value on the operand stack, 43, into
the ﬁeld value of the current object, represented by
the next-to-top value on the operand stack, this.

IRETURN
return the top (and only) value on the stack.
<empty>

### Tableau 1 (page 356)

| Mnemonic | Description | Operand Stack After |
| --- | --- | --- |
| ICONST_0 | Put the constant value 0 onto the operand stack. | this, 0 |
| PUTFIELD lastId | Store the top value on the stack (which is 0) into the field value of the object referred to by the object reference one away from the top of the stack, this. | <empty> |

### Tableau 2 (page 356)

| Mnemonic | Description | Operand Stack After |
| --- | --- | --- |
| ALOAD 0 | Load this onto the operand stack | this |
| DUP | Copy the top of the stack. We now have two copies of this on the operand stack. | this, this |
| GETFIELD lastId | Retrieve the value of the field lastId from the object pointed to on the top of the stack (this) and store that value back on to the stack. | this, 42 |
| ICONST_1 | Push the integer constant 1 on the stack. | this, 42, 1 |
| IADD | Integer add the top two values on the operand stack and store the result back on to the operand stack. | this, 43 |
| DUP_X1 | Duplicate the value 43 and put it before this. | 43, this, 43 |
| PUTFIELD value | Store the top value on the operand stack, 43, into the field value of the current object, represented by the next-to-top value on the operand stack, this. | 43 |
| IRETURN | return the top (and only) value on the stack. | <empty> |
