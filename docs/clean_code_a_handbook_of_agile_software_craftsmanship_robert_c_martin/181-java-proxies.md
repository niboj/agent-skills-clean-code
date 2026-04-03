# Java Proxies

161
Java Proxies

Using persistence as an example, you would declare which objects and attributes (or
patterns thereof) should be persisted and then delegate the persistence tasks to your persis-
tence framework. The behavior modiﬁcations are made noninvasively8 to the target code
by the AOP framework. Let us look at three aspects or aspect-like mechanisms in Java.

Java Proxies

Java proxies are suitable for simple situations, such as wrapping method calls in individual
objects or classes. However, the dynamic proxies provided in the JDK only work with
interfaces. To proxy classes, you have to use a byte-code manipulation library, such as
CGLIB, ASM, or Javassist.9

Listing 11-3 shows the skeleton for a JDK proxy to provide persistence support for
our Bank application, covering only the methods for getting and setting the list of accounts.

Listing 11-3 
JDK Proxy Example

// Bank.java (suppressing package names...)
import java.utils.*;

// The abstraction of a bank.
public interface Bank {
  Collection<Account> getAccounts();
  void setAccounts(Collection<Account> accounts);
}

// BankImpl.java
import java.utils.*;

// The “Plain Old Java Object” (POJO) implementing the abstraction.
public class BankImpl implements Bank {
  private List<Account> accounts;

public Collection<Account> getAccounts() { 
    return accounts; 
  }
  public void setAccounts(Collection<Account> accounts) { 
    this.accounts = new ArrayList<Account>(); 
    for (Account account: accounts) {
      this.accounts.add(account);
    }
  }
}

// BankProxyHandler.java
import java.lang.reflect.*;
import java.util.*;

8.
Meaning no manual editing of the target source code is required.
9.
See [CGLIB], [ASM], and [Javassist].

162
Chapter 11: Systems

Listing 11-3 (continued)
JDK Proxy Example

// “InvocationHandler” required by the proxy API.
public class BankProxyHandler implements InvocationHandler {
  private Bank bank;

public BankHandler (Bank bank) {
    this.bank = bank;
  }

// Method defined in InvocationHandler
  public Object invoke(Object proxy, Method method, Object[] args) 
      throws Throwable {
    String methodName = method.getName();
    if (methodName.equals("getAccounts")) {
      bank.setAccounts(getAccountsFromDatabase());
      return bank.getAccounts();
    } else if (methodName.equals("setAccounts")) {
      bank.setAccounts((Collection<Account>) args[0]);
      setAccountsToDatabase(bank.getAccounts());
      return null;
    } else {
      ...
    }
  }

// Lots of details here:
  protected Collection<Account> getAccountsFromDatabase() { ... }
  protected void setAccountsToDatabase(Collection<Account> accounts) { ... }
}

// Somewhere else...

Bank bank = (Bank) Proxy.newProxyInstance(
  Bank.class.getClassLoader(), 
  new Class[] { Bank.class },
  new BankProxyHandler(new BankImpl()));

We deﬁned an interface Bank, which will be wrapped by the proxy, and a Plain-Old
Java Object (POJO), BankImpl, that implements the business logic. (We will revisit POJOs
shortly.)
The Proxy API requires an InvocationHandler object that it calls to implement any
Bank method calls made to the proxy. Our BankProxyHandler uses the Java reﬂection
API to map the generic method invocations to the corresponding methods in BankImpl,
and so on.
There is a lot of code here and it is relatively complicated, even for this simple case.10

Using one of the byte-manipulation libraries is similarly challenging. This code “volume”

10. For more detailed examples of the Proxy API and examples of its use, see, for example, [Goetz].
