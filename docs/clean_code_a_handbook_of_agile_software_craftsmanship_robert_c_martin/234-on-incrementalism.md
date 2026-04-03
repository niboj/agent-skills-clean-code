# On Incrementalism

212
Chapter 14: Successive Reﬁnement

Listing 14-10 (continued)
Args.java (Boolean and String)

public boolean getBoolean(char arg) {
    return falseIfNull(booleanArgs.get(arg));
  }

private boolean falseIfNull(Boolean b) {
    return b == null ? false : b;
  }

public String getString(char arg) {
    return blankIfNull(stringArgs.get(arg));
  }

private String blankIfNull(String s) {
    return s == null ? "" : s;
  }

public boolean has(char arg) {
    return argsFound.contains(arg);
  }

public boolean isValid() {
    return valid;
  }
}

You can see that this is starting to get out of hand. It’s still not horrible, but the mess is
certainly starting to grow. It’s a pile, but it’s not festering quite yet. It took the addition of
the integer argument type to get this pile really fermenting and festering.

So I Stopped

I had at least two more argument types to add, and I could tell that they would make things
much worse. If I bulldozed my way forward, I could probably get them to work, but I’d
leave behind a mess that was too large to ﬁx. If the structure of this code was ever going to
be maintainable, now was the time to ﬁx it.
So I stopped adding features and started refactoring. Having just added the String and
integer arguments, I knew that each argument type required new code in three major
places. First, each argument type required some way to parse its schema element in order
to select the HashMap for that type. Next, each argument type needed to be parsed in the
command-line strings and converted to its true type. Finally, each argument type needed a
getXXX method so that it could be returned to the caller as its true type. 
Many different types, all with similar methods—that sounds like a class to me. And so
the ArgumentMarshaler concept was born.

On Incrementalism

One of the best ways to ruin a program is to make massive changes to its structure in the name of
improvement. Some programs never recover from such “improvements.” The problem is that
it’s very hard to get the program working the same way it worked before the “improvement.”

213
Args: The Rough Draft

To avoid this, I use the discipline of Test-Driven Development (TDD). One of the cen-
tral doctrines of this approach is to keep the system running at all times. In other words,
using TDD, I am not allowed to make a change to the system that breaks that system.
Every change I make must keep the system working as it worked before.
To achieve this, I need a suite of automated tests that I can run on a whim and that ver-
iﬁes that the behavior of the system is unchanged. For the Args class I had created a suite
of unit and acceptance tests while I was building the festering pile. The unit tests were
written in Java and administered by JUnit. The acceptance tests were written as wiki pages
in FitNesse. I could run these tests any time I wanted, and if they passed, I was conﬁdent
that the system was working as I speciﬁed.
So I proceeded to make a large number of very tiny changes. Each change moved the
structure of the system toward the ArgumentMarshaler concept. And yet each change kept
the system working. The ﬁrst change I made was to add the skeleton of the
ArgumentMarshaller to the end of the festering pile (Listing 14-11).

Listing 14-11
ArgumentMarshaller appended to Args.java

private class ArgumentMarshaler {
    private boolean booleanValue = false;

public void setBoolean(boolean value) {
      booleanValue = value;
    }

public boolean getBoolean() {return booleanValue;}
  }

private class BooleanArgumentMarshaler extends ArgumentMarshaler {
  }

private class StringArgumentMarshaler extends ArgumentMarshaler {
  }

private class IntegerArgumentMarshaler extends ArgumentMarshaler {
  }
}

Clearly, this wasn’t going to break anything. So then I made the simplest modiﬁcation
I could, one that would break as little as possible. I changed the HashMap for the Boolean
arguments to take an ArgumentMarshaler.

private Map<Character, ArgumentMarshaler> booleanArgs = 
    new HashMap<Character, ArgumentMarshaler>();

This broke a few statements, which I quickly ﬁxed.

...
private void parseBooleanSchemaElement(char elementId) {
    booleanArgs.put(elementId, new BooleanArgumentMarshaler());
  }
..
