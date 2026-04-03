# Define Exception Classes in Terms of a Caller's Needs

107
Deﬁne Exception Classes in Terms of a Caller’s Needs

What price? The price of checked exceptions is an Open/Closed Principle1 violation.
If you throw a checked exception from a method in your code and the catch is three levels
above, you must declare that exception in the signature of each method between you and
the catch. This means that a change at a low level of the software can force signature
changes on many higher levels. The changed modules must be rebuilt and redeployed,
even though nothing they care about changed. 
Consider the calling hierarchy of a large system. Functions at the top call functions
below them, which call more functions below them, ad inﬁnitum. Now let’s say one of the
lowest level functions is modiﬁed in such a way that it must throw an exception. If that
exception is checked, then the function signature must add a throws clause. But this
means that every function that calls our modiﬁed function must also be modiﬁed either to
catch the new exception or to append the appropriate throws clause to its signature. Ad
inﬁnitum. The net result is a cascade of changes that work their way from the lowest levels
of the software to the highest! Encapsulation is broken because all functions in the path
of a throw must know about details of that low-level exception. Given that the purpose of
exceptions is to allow you to handle errors at a distance, it is a shame that checked excep-
tions break encapsulation in this way. 
Checked exceptions can sometimes be useful if you are writing a critical library: You
must catch them. But in general application development the dependency costs outweigh
the beneﬁts.

Provide Context with Exceptions

Each exception that you throw should provide enough context to determine the source and
location of an error. In Java, you can get a stack trace from any exception; however, a stack
trace can’t tell you the intent of the operation that failed. 
Create informative error messages and pass them along with your exceptions. Men-
tion the operation that failed and the type of failure. If you are logging in your application,
pass along enough information to be able to log the error in your catch.

Deﬁne Exception Classes in Terms of a Caller’s Needs

There are many ways to classify errors. We can classify them by their source: Did they
come from one component or another? Or their type: Are they device failures, network
failures, or programming errors? However, when we deﬁne exception classes in an appli-
cation, our most important concern should be how they are caught.

1.
[Martin].

108
Chapter 7: Error Handling

Let’s look at an example of poor exception classiﬁcation. Here is a try-catch-finally
statement for a third-party library call. It covers all of the exceptions that the calls can
throw:

ACMEPort port = new ACMEPort(12);

try {
      port.open();
    } catch (DeviceResponseException e) {
      reportPortError(e);
      logger.log("Device response exception", e);
    } catch (ATM1212UnlockedException e) {
      reportPortError(e);
      logger.log("Unlock exception", e);
    } catch (GMXError e) {
      reportPortError(e);
      logger.log("Device response exception");
    } finally {
      …
    }

That statement contains a lot of duplication, and we shouldn’t be surprised. In most
exception handling situations, the work that we do is relatively standard regardless of the
actual cause. We have to record an error and make sure that we can proceed.
In this case, because we know that the work that we are doing is roughly the same
regardless of the exception, we can simplify our code considerably by wrapping the API
that we are calling and making sure that it returns a common exception type:

LocalPort port = new LocalPort(12);
    try {
      port.open();
    } catch (PortDeviceFailure e) {
      reportError(e);
      logger.log(e.getMessage(), e);
    } finally {
      …
    }

Our LocalPort class is just a simple wrapper that catches and translates exceptions
thrown by the ACMEPort class:

public class LocalPort {
  private ACMEPort innerPort;

public LocalPort(int portNumber) {
    innerPort = new ACMEPort(portNumber);
  }

public void open() {
    try {
      innerPort.open();
    } catch (DeviceResponseException e) {
      throw new PortDeviceFailure(e);
    } catch (ATM1212UnlockedException e) {
      throw new PortDeviceFailure(e);
    } catch (GMXError e) {
