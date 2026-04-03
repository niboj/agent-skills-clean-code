# Redundant Comments

60
Chapter 4: Comments

Here, for example, is a case I found in FitNesse, where a comment might indeed have
been useful. But the author was in a hurry or just not paying much attention. His mum-
bling left behind an enigma:

public void loadProperties()
{
try
{
      String propertiesPath = propertiesLocation + "/" + PROPERTIES_FILE;
      FileInputStream propertiesStream = new FileInputStream(propertiesPath);
      loadedProperties.load(propertiesStream);
}
catch(IOException e)
{
// No properties files means all defaults are loaded
}
}

What does that comment in the catch block mean? Clearly it meant something to the
author, but the meaning does not come through all that well. Apparently, if we get an
IOException, it means that there was no properties ﬁle; and in that case all the defaults are
loaded. But who loads all the defaults? Were they loaded before the call to
loadProperties.load? Or did loadProperties.load catch the exception, load the defaults,
and then pass the exception on for us to ignore? Or did loadProperties.load load all the
defaults before attempting to load the ﬁle? Was the author trying to comfort himself about
the fact that he was leaving the catch block empty? Or—and this is the scary possibility—
was the author trying to tell himself to come back here later and write the code that would
load the defaults?
Our only recourse is to examine the code in other parts of the system to ﬁnd out what’s
going on. Any comment that forces you to look in another module for the meaning of that
comment has failed to communicate to you and is not worth the bits it consumes.

Redundant Comments

Listing 4-1 shows a simple function with a header comment that is completely redundant.
The comment probably takes longer to read than the code itself.

Listing 4-1 
waitForClose

// Utility method that returns when this.closed is true. Throws an exception
// if the timeout is reached.
public synchronized void waitForClose(final long timeoutMillis) 
  throws Exception
{
if(!closed)
{
wait(timeoutMillis);
if(!closed)
throw new Exception("MockResponseSender could not be closed");
}
}

61
Bad Comments

What purpose does this comment serve? It’s certainly not more informative than the
code. It does not justify the code, or provide intent or rationale. It is not easier to read than
the code. Indeed, it is less precise than the code and entices the reader to accept that lack of
precision in lieu of true understanding. It is rather like a gladhanding used-car salesman
assuring you that you don’t need to look under the hood.
Now consider the legion of useless and redundant javadocs in Listing 4-2 taken from
Tomcat. These comments serve only to clutter and obscure the code. They serve no docu-
mentary purpose at all. To make matters worse, I only showed you the ﬁrst few. There are
many more in this module.

Listing 4-2 
ContainerBase.java (Tomcat)

public abstract class ContainerBase
  implements Container, Lifecycle, Pipeline, 
  MBeanRegistration, Serializable {

/**
   * The processor delay for this component.
   */
  protected int backgroundProcessorDelay = -1;

/**
   * The lifecycle event support for this component.
   */
  protected LifecycleSupport lifecycle = 
    new LifecycleSupport(this);

/**
   * The container event listeners for this Container.
   */
  protected ArrayList listeners = new ArrayList();

/**
   * The Loader implementation with which this Container is
   * associated.
   */
  protected Loader loader = null;

/**
   * The Logger implementation with which this Container is    
   * associated.
   */
  protected Log logger = null;

/**
   * Associated logger name.
   */
  protected String logName = null;

62
Chapter 4: Comments

Listing 4-2 (continued)
ContainerBase.java (Tomcat)

/**
   * The Manager implementation with which this Container is 
   * associated.
   */
  protected Manager manager = null;

/**
   * The cluster with which this Container is associated.
   */
  protected Cluster cluster = null;

/**
   * The human-readable name of this Container.
   */
  protected String name = null;

/**
   * The parent Container to which this Container is a child.
   */
  protected Container parent = null;

/**
   * The parent class loader to be configured when we install a 
   * Loader.
   */
  protected ClassLoader parentClassLoader = null;

/**
   * The Pipeline object with which this Container is 
   * associated.
   */
  protected Pipeline pipeline = new StandardPipeline(this);

/**
   * The Realm with which this Container is associated.
   */
  protected Realm realm = null;

/**
   * The resources DirContext object with which this Container 
   * is associated.
   */
  protected DirContext resources = null;
