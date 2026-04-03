# The Purpose of Formatting

76
Chapter 5: Formatting

You should take care that your code is nicely formatted. You should choose a set of
simple rules that govern the format of your code, and then you should consistently apply
those rules. If you are working on a team, then the team should agree to a single set of
formatting rules and all members should comply. It helps to have an automated tool that
can apply those formatting rules for you.

The Purpose of Formatting

First of all, let’s be clear. Code formatting is important. It is too important to ignore and
it is too important to treat religiously. Code formatting is about communication, and
communication is the professional developer’s ﬁrst order of business. 
Perhaps you thought that “getting it working” was the ﬁrst order of business for a
professional developer. I hope by now, however, that this book has disabused you of that
idea. The functionality that you create today has a good chance of changing in the next
release, but the readability of your code will have a profound effect on all the changes
that will ever be made. The coding style and readability set precedents that continue to
affect maintainability and extensibility long after the original code has been changed
beyond recognition. Your style and discipline survives, even though your code does not.
So what are the formatting issues that help us to communicate best?

Vertical Formatting

Let’s start with vertical size. How big should a source ﬁle be? In Java, ﬁle size is closely
related to class size. We’ll talk about class size when we talk about classes. For the
moment let’s just consider ﬁle size.
How big are most Java source ﬁles? It turns out that there is a huge range of sizes and
some remarkable differences in style. Figure 5-1 shows some of those differences. 
Seven different projects are depicted. Junit, FitNesse, testNG, Time and Money,
JDepend, Ant, and Tomcat. The lines through the boxes show the minimum and maxi-
mum ﬁle lengths in each project. The box shows approximately one-third (one standard
deviation1) of the ﬁles. The middle of the box is the mean. So the average ﬁle size in the
FitNesse project is about 65 lines, and about one-third of the ﬁles are between 40 and
100+ lines. The largest ﬁle in FitNesse is about 400 lines and the smallest is 6 lines.
Note that this is a log scale, so the small difference in vertical position implies a very
large difference in absolute size.

1.
The box shows sigma/2 above and below the mean. Yes, I know that the ﬁle length distribution is not normal, and so the stan-
dard deviation is not mathematically precise. But we’re not trying for precision here. We’re just trying to get a feel.

77
Vertical Formatting

Figure 5-1
File length distributions LOG scale (box height = sigma)

Junit, FitNesse, and Time and Money are composed of relatively small ﬁles. None
are over 500 lines and most of those ﬁles are less than 200 lines. Tomcat and Ant, on the
other hand, have some ﬁles that are several thousand lines long and close to half are over
200 lines. 
What does that mean to us? It appears to be possible to build signiﬁcant systems
(FitNesse is close to 50,000 lines) out of ﬁles that are typically 200 lines long, with an
upper limit of 500. Although this should not be a hard and fast rule, it should be considered
very desirable. Small ﬁles are usually easier to understand than large ﬁles are.

The Newspaper Metaphor

Think of a well-written newspaper article. You read it vertically. At the top you expect a
headline that will tell you what the story is about and allows you to decide whether it is
something you want to read. The ﬁrst paragraph gives you a synopsis of the whole story,
hiding all the details while giving you the broad-brush concepts. As you continue down-
ward, the details increase until you have all the dates, names, quotes, claims, and other
minutia.
We would like a source ﬁle to be like a newspaper article. The name should be simple
but explanatory. The name, by itself, should be sufﬁcient to tell us whether we are in the
right module or not. The topmost parts of the source ﬁle should provide the high-level

![Image extraite page 108](./images/image-026.jpeg)

78
Chapter 5: Formatting

concepts and algorithms. Detail should increase as we move downward, until at the end
we ﬁnd the lowest level functions and details in the source ﬁle.
A newspaper is composed of many articles; most are very small. Some are a bit larger.
Very few contain as much text as a page can hold. This makes the newspaper usable. If the
newspaper were just one long story containing a disorganized agglomeration of facts,
dates, and names, then we simply would not read it.

Vertical Openness Between Concepts

Nearly all code is read left to right and top to bottom. Each line represents an expression or
a clause, and each group of lines represents a complete thought. Those thoughts should be
separated from each other with blank lines. 
Consider, for example, Listing 5-1. There are blank lines that separate the package
declaration, the import(s), and each of the functions. This extremely simple rule has a pro-
found effect on the visual layout of the code. Each blank line is a visual cue that identiﬁes
a new and separate concept. As you scan down the listing, your eye is drawn to the ﬁrst
line that follows a blank line.

Listing 5-1 
BoldWidget.java

package fitnesse.wikitext.widgets;

import java.util.regex.*;

public class BoldWidget extends ParentWidget {
  public static final String REGEXP = "'''.+?'''";
  private static final Pattern pattern = Pattern.compile("'''(.+?)'''",
    Pattern.MULTILINE + Pattern.DOTALL
  );

public BoldWidget(ParentWidget parent, String text) throws Exception {
    super(parent);
    Matcher match = pattern.matcher(text);
    match.find();
    addChildWidgets(match.group(1));
  }

public String render() throws Exception {
    StringBuffer html = new StringBuffer("<b>");
    html.append(childHtml()).append("</b>");
    return html.toString();
  }
}

Taking those blank lines out, as in Listing 5-2, has a remarkably obscuring effect on the
readability of the code.

79
Vertical Formatting

Listing 5-2 
BoldWidget.java

package fitnesse.wikitext.widgets;
import java.util.regex.*;
public class BoldWidget extends ParentWidget {
  public static final String REGEXP = "'''.+?'''";
  private static final Pattern pattern = Pattern.compile("'''(.+?)'''",
    Pattern.MULTILINE + Pattern.DOTALL);
  public BoldWidget(ParentWidget parent, String text) throws Exception {
    super(parent);
    Matcher match = pattern.matcher(text);
    match.find();
    addChildWidgets(match.group(1));}
  public String render() throws Exception {
    StringBuffer html = new StringBuffer("<b>");
    html.append(childHtml()).append("</b>");
    return html.toString();
  }
}

This effect is even more pronounced when you unfocus your eyes. In the ﬁrst example
the different groupings of lines pop out at you, whereas the second example looks like a
muddle. The difference between these two listings is a bit of vertical openness.

Vertical Density

If openness separates concepts, then vertical density implies close association. So lines
of code that are tightly related should appear vertically dense. Notice how the useless
comments in Listing 5-3 break the close association of the two instance variables.

Listing 5-3

public class ReporterConfig {

/**
   * The class name of the reporter listener
   */
  private String m_className;

/**
   * The properties of the reporter listener
   */
  private List<Property> m_properties = new ArrayList<Property>();

public void addProperty(Property property) {
    m_properties.add(property);
  }

Listing 5-4 is much easier to read. It ﬁts in an “eye-full,” or at least it does for me. I
can look at it and see that this is a class with two variables and a method, without having to
move my head or eyes much. The previous listing forces me to use much more eye and
head motion to achieve the same level of comprehension.

80
Chapter 5: Formatting

Listing 5-4

public class ReporterConfig {
  private String m_className;
  private List<Property> m_properties = new ArrayList<Property>();

public void addProperty(Property property) {
    m_properties.add(property);
  }

Vertical Distance

Have you ever chased your tail through a class, hopping from one function to the next,
scrolling up and down the source ﬁle, trying to divine how the functions relate and
operate, only to get lost in a rat’s nest of confusion? Have you ever hunted up the chain of
inheritance for the deﬁnition of a variable or function? This is frustrating because you are
trying to understand what the system does, but you are spending your time and mental
energy on trying to locate and remember where the pieces are.
Concepts that are closely related should be kept vertically close to each other [G10].
Clearly this rule doesn’t work for concepts that belong in separate ﬁles. But then closely
related concepts should not be separated into different ﬁles unless you have a very good
reason. Indeed, this is one of the reasons that protected variables should be avoided. 
For those concepts that are so closely related that they belong in the same source ﬁle,
their vertical separation should be a measure of how important each is to the understand-
ability of the other. We want to avoid forcing our readers to hop around through our source
ﬁles and classes.

Variable Declarations. Variables should be declared as close to their usage as possi-
ble. Because our functions are very short, local variables should appear a the top of each
function, as in this longish function from Junit4.3.1.

private static void readPreferences() {
InputStream is= null;
try {
is= new FileInputStream(getPreferencesFile());
setPreferences(new Properties(getPreferences()));
getPreferences().load(is);
} catch (IOException e) {
try {
if (is != null)
is.close();
} catch (IOException e1) {
}
}
}

Control variables for loops should usually be declared within the loop statement, as in this
cute little function from the same source.

81
Vertical Formatting

public int countTestCases() {
int count= 0;
for (Test each : tests)
count += each.countTestCases();
return count;
}

In rare cases a variable might be declared at the top of a block or just before a loop in a
long-ish function. You can see such a variable in this snippet from the midst of a very long
function in TestNG.

...
for (XmlTest test : m_suite.getTests()) {
TestRunner tr = m_runnerFactory.newTestRunner(this, test);
      tr.addListener(m_textReporter);
      m_testRunners.add(tr);

invoker = tr.getInvoker();

for (ITestNGMethod m : tr.getBeforeSuiteMethods()) {
        beforeSuiteMethods.put(m.getMethod(), m);
      }

for (ITestNGMethod m : tr.getAfterSuiteMethods()) {
        afterSuiteMethods.put(m.getMethod(), m);
      }
    }
...

Instance variables,  on the other hand, should be declared at the top of the class. This
should not increase the vertical distance of these variables, because in a well-designed
class, they are used by many, if not all, of the methods of the class.
There have been many debates over where instance variables should go. In C++ we
commonly practiced the so-called scissors rule, which put all the instance variables at the
bottom. The common convention in Java, however, is to put them all at the top of the class.
I see no reason to follow any other convention. The important thing is for the instance vari-
ables to be declared in one well-known place. Everybody should know where to go to see
the declarations. 
Consider, for example, the strange case of the TestSuite class in JUnit 4.3.1. I have
greatly attenuated this class to make the point. If you look about halfway down the listing,
you will see two instance variables declared there. It would be hard to hide them in a better
place. Someone reading this code would have to stumble across the declarations by acci-
dent (as I did).

public class TestSuite implements Test {
static public Test createTest(Class<? extends TestCase> theClass, 
                                String name) {
     ...
}

82
Chapter 5: Formatting

public static Constructor<? extends TestCase> 
  getTestConstructor(Class<? extends TestCase> theClass) 
  throws NoSuchMethodException {
...
}

public static Test warning(final String message) {
...
}

private static String exceptionToString(Throwable t) {
...
}

private String fName;

private Vector<Test> fTests= new Vector<Test>(10);

public TestSuite() {
}

public TestSuite(final Class<? extends TestCase> theClass) {
     ...
}

public TestSuite(Class<? extends TestCase>  theClass, String name) {
...
}
  ... ... ... ... ...
}

Dependent Functions. If one function calls another, they should be vertically close,
and the caller should be above the callee, if at all possible. This gives the program a natural
ﬂow. If the convention is followed reliably, readers will be able to trust that function deﬁni-
tions will follow shortly after their use. Consider, for example, the snippet from FitNesse
in Listing 5-5. Notice how the topmost function calls those below it and how they in turn
call those below them. This makes it easy to ﬁnd the called functions and greatly enhances
the readability of the whole module.

Listing 5-5 
WikiPageResponder.java

public class WikiPageResponder implements SecureResponder {
  protected WikiPage page;
  protected PageData pageData;
  protected String pageTitle;
  protected Request request;
  protected PageCrawler crawler;

public Response makeResponse(FitNesseContext context, Request request)
    throws Exception {
    String pageName = getPageNameOrDefault(request, "FrontPage");

83
Vertical Formatting

Listing 5-5 (continued)
WikiPageResponder.java

loadPage(pageName, context);
    if (page == null)
      return notFoundResponse(context, request);
    else
      return makePageResponse(context);
  }

private String getPageNameOrDefault(Request request, String defaultPageName)
  {
    String pageName = request.getResource();
    if (StringUtil.isBlank(pageName))
      pageName = defaultPageName;

return pageName;
  }

protected void loadPage(String resource, FitNesseContext context)
    throws Exception {
    WikiPagePath path = PathParser.parse(resource);
    crawler = context.root.getPageCrawler();
    crawler.setDeadEndStrategy(new VirtualEnabledPageCrawler());
    page = crawler.getPage(context.root, path);
    if (page != null)
      pageData = page.getData();
  }

private Response notFoundResponse(FitNesseContext context, Request request)
    throws Exception {
    return new NotFoundResponder().makeResponse(context, request);
  }

private SimpleResponse makePageResponse(FitNesseContext context)
    throws Exception {
    pageTitle = PathParser.render(crawler.getFullPath(page));
    String html = makeHtml(context);

SimpleResponse response = new SimpleResponse();
    response.setMaxAge(0);
    response.setContent(html);
    return response;
  }
...

As an aside, this snippet provides a nice example of keeping constants at the appropri-
ate level [G35]. The 
"FrontPage"
constant could have been buried in the
getPageNameOrDefault function, but that would have hidden a well-known and expected
constant in an inappropriately low-level function. It was better to pass that constant down
from the place where it makes sense to know it to the place that actually uses it.

84
Chapter 5: Formatting

Conceptual Afﬁnity. Certain bits of code want
to be near other bits. They have a certain
conceptual afﬁnity. The stronger that afﬁnity, the
less vertical distance there should be between
them.
As we have seen, this afﬁnity might be based
on a direct dependence, such as one function call-
ing another, or a function using a variable. But
there are other possible causes of afﬁnity. Afﬁnity
might be caused because a group of functions per-
form a similar operation. Consider this snippet of
code from Junit 4.3.1:

public class Assert {
static public void assertTrue(String message, boolean condition) {
if (!condition)
fail(message);
}

static public void assertTrue(boolean condition) {
assertTrue(null, condition);
}

static public void assertFalse(String message, boolean condition) {
assertTrue(message, !condition);
}

static public void assertFalse(boolean condition) {
assertFalse(null, condition);
}
...

These functions have a strong conceptual afﬁnity because they share a common naming
scheme and perform variations of the same basic task. The fact that they call each other is
secondary. Even if they didn’t, they would still want to be close together.

Vertical Ordering

In general we want function call dependencies to point in the downward direction. That is,
a function that is called should be below a function that does the calling.2 This creates a
nice ﬂow down the source code module from high level to low level. 
As in newspaper articles, we expect the most important concepts to come ﬁrst, and
we expect them to be expressed with the least amount of polluting detail. We expect the
low-level details to come last. This allows us to skim source ﬁles, getting the gist from the

2.
This is the exact opposite of languages like Pascal, C, and C++ that enforce functions to be deﬁned, or at least declared, 
before they are used.

![Image extraite page 115](./images/image-027.jpeg)
