# Pure Java AOP Frameworks

163
Pure Java AOP Frameworks

and complexity are two of the drawbacks of proxies. They make it hard to create clean
code! Also, proxies don’t provide a mechanism for specifying system-wide execution
“points” of interest, which is needed for a true AOP solution.11

Pure Java AOP Frameworks

Fortunately, most of the proxy boilerplate can be handled automatically by tools. Proxies
are used internally in several Java frameworks, for example, Spring AOP and JBoss AOP,
to implement aspects in pure Java.12 In Spring, you write your business logic as Plain-Old
Java Objects. POJOs are purely focused on their domain. They have no dependencies on
enterprise frameworks (or any other domains). Hence, they are conceptually simpler and
easier to test drive. The relative simplicity makes it easier to ensure that you are imple-
menting the corresponding user stories correctly and to maintain and evolve the code for
future stories. 
You incorporate the required application infrastructure, including cross-cutting con-
cerns like persistence, transactions, security, caching, failover, and so on, using declara-
tive conﬁguration ﬁles or APIs. In many cases, you are actually specifying Spring or
JBoss library aspects, where the framework handles the mechanics of using Java proxies
or byte-code libraries transparently to the user. These declarations drive the dependency
injection (DI) container, which instantiates the major objects and wires them together on
demand.
Listing 11-4 shows a typical fragment of a Spring V2.5 conﬁguration ﬁle, app.xml13:

Listing 11-4 
Spring 2.X configuration file

<beans>
  ...
  <bean id="appDataSource"
class="org.apache.commons.dbcp.BasicDataSource"
destroy-method="close"
p:driverClassName="com.mysql.jdbc.Driver"
p:url="jdbc:mysql://localhost:3306/mydb"
p:username="me"/>

<bean id="bankDataAccessObject"
class="com.example.banking.persistence.BankDataAccessObject"
p:dataSource-ref="appDataSource"/>

<bean id="bank"

11. AOP is sometimes confused with techniques used to implement it, such as method interception and “wrapping” through 
proxies. The real value of an AOP system is the ability to specify systemic behaviors in a concise and modular way. 
12. See [Spring] and [JBoss]. “Pure Java” means without the use of AspectJ.

13. Adapted from [http://www.theserverside.com/tt/articles/article.tss?l=IntrotoSpring25](http://www.theserverside.com/tt/articles/article.tss?l=IntrotoSpring25)

### Liens (page 194)

- [http://www.theserverside.com/tt/articles/article.tss?l=IntrotoSpring25](http://www.theserverside.com/tt/articles/article.tss?l=IntrotoSpring25)

164
Chapter 11: Systems

Listing 11-4 (continued)
Spring 2.X configuration file

class="com.example.banking.model.Bank"
p:dataAccessObject-ref="bankDataAccessObject"/>
  ...
</beans>

Each “bean” is like one part of a nested “Russian doll,” with a domain object for a
Bank proxied (wrapped) by a data accessor object (DAO), which is itself proxied by a
JDBC driver data source. (See Figure 11-3.)

Figure 11-3
The “Russian doll” of decorators

The client believes it is invoking getAccounts() on a Bank object, but it is actually talk-
ing to the outermost of a set of nested DECORATOR14 objects that extend the basic behavior
of the Bank POJO. We could add other decorators for transactions, caching, and so forth.
In the application, a few lines are needed to ask the DI container for the top-level
objects in the system, as speciﬁed in the XML ﬁle.

XmlBeanFactory bf =
new XmlBeanFactory(new ClassPathResource("app.xml", getClass()));
Bank bank = (Bank) bf.getBean("bank");

Because so few lines of Spring-speciﬁc Java code are required, the application is almost
completely decoupled from Spring, eliminating all the tight-coupling problems of systems
like EJB2.
Although XML can be verbose and hard to read,15 the “policy” speciﬁed in these con-
ﬁguration ﬁles is simpler than the complicated proxy and aspect logic that is hidden from
view and created automatically. This type of architecture is so compelling that frame-
works like Spring led to a complete overhaul of the EJB standard for version 3. EJB3

14. [GOF].
15. The example can be simpliﬁed using mechanisms that exploit convention over conﬁguration and Java 5 annotations to reduce 
the amount of explicit “wiring” logic required.

![Image extraite page 195](./images/image-041.jpeg)

165
Pure Java AOP Frameworks

largely follows the Spring model of declaratively supporting cross-cutting concerns using
XML conﬁguration ﬁles and/or Java 5 annotations. 
Listing 11-5 shows our Bank object rewritten in EJB316.

Listing 11-5 
An EBJ3 Bank EJB

package com.example.banking.model;
import javax.persistence.*;
import java.util.ArrayList;
import java.util.Collection;

@Entity
@Table(name = "BANKS")
public class Bank implements java.io.Serializable {
   @Id @GeneratedValue(strategy=GenerationType.AUTO)
   private int id;

@Embeddable // An object “inlined” in Bank’s DB row
   public class Address { 
      protected String streetAddr1; 
      protected String streetAddr2; 
      protected String city; 
      protected String state; 
      protected String zipCode; 
   }

@Embedded
   private Address address;

@OneToMany(cascade = CascadeType.ALL, fetch = FetchType.EAGER, 
              mappedBy="bank")
   private Collection<Account> accounts = new ArrayList<Account>();

public int getId() {
      return id;
   }

public void setId(int id) {
      this.id = id;
   }

public void addAccount(Account account) {
      account.setBank(this);
      accounts.add(account);
   }

public Collection<Account> getAccounts() {
      return accounts;
   }

16. Adapted from [http://www.onjava.com/pub/a/onjava/2006/05/17/standardizing-with-ejb3-java-persistence-api.html](http://www.onjava.com/pub/a/onjava/2006/05/17/standardizing-with-ejb3-java-persistence-api.html)

### Liens (page 196)

- [http://www.onjava.com/pub/a/onjava/2006/05/17/standardizing-with-ejb3-java-persistence-api.html](http://www.onjava.com/pub/a/onjava/2006/05/17/standardizing-with-ejb3-java-persistence-api.html)
