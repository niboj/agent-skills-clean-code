# Args: The Rough Draft

201
Args: The Rough Draft

Most freshman programmers (like most grade-schoolers) don’t follow this advice par-
ticularly well. They believe that the primary goal is to get the program working. Once it’s
“working,” they move on to the next task, leaving the “working” program in whatever state
they ﬁnally got it to “work.” Most seasoned programmers know that this is professional
suicide.

Args: The Rough Draft

Listing 14-8 shows an earlier version of the Args class. It “works.” And it’s messy.

Listing 14-8 
Args.java (first draft)

import java.text.ParseException;
import java.util.*;

public class Args {
  private String schema;
  private String[] args;
  private boolean valid = true;
  private Set<Character> unexpectedArguments = new TreeSet<Character>();
  private Map<Character, Boolean> booleanArgs = 
    new HashMap<Character, Boolean>();
  private Map<Character, String> stringArgs = new HashMap<Character, String>();
  private Map<Character, Integer> intArgs = new HashMap<Character, Integer>();
  private Set<Character> argsFound = new HashSet<Character>();
  private int currentArgument;
  private char errorArgumentId = '\0';
  private String errorParameter = "TILT";
  private ErrorCode errorCode = ErrorCode.OK;

private enum ErrorCode {
    OK, MISSING_STRING, MISSING_INTEGER, INVALID_INTEGER, UNEXPECTED_ARGUMENT}

public Args(String schema, String[] args) throws ParseException {
    this.schema = schema;
    this.args = args;
    valid = parse();
  }

private boolean parse() throws ParseException {
    if (schema.length() == 0 && args.length == 0)
      return true;
    parseSchema();
    try {
      parseArguments();
    } catch (ArgsException e) {
    }
    return valid;
  }

private boolean parseSchema() throws ParseException {
    for (String element : schema.split(",")) {

202
Chapter 14: Successive Reﬁnement

Listing 14-8 (continued)
Args.java (first draft)

if (element.length() > 0) {
        String trimmedElement = element.trim();
        parseSchemaElement(trimmedElement);
      }
    }
    return true;
  }

private void parseSchemaElement(String element) throws ParseException {
    char elementId = element.charAt(0);
    String elementTail = element.substring(1);
    validateSchemaElementId(elementId);
    if (isBooleanSchemaElement(elementTail))
      parseBooleanSchemaElement(elementId);
    else if (isStringSchemaElement(elementTail))
      parseStringSchemaElement(elementId);
    else if (isIntegerSchemaElement(elementTail)) {
      parseIntegerSchemaElement(elementId);
    } else {
      throw new ParseException(
        String.format("Argument: %c has invalid format: %s.", 
                      elementId, elementTail), 0);
    }
  }

private void validateSchemaElementId(char elementId) throws ParseException {
    if (!Character.isLetter(elementId)) {
      throw new ParseException(
        "Bad character:" + elementId + "in Args format: " + schema, 0);
    }
  }

private void parseBooleanSchemaElement(char elementId) {
    booleanArgs.put(elementId, false);
  }

private void parseIntegerSchemaElement(char elementId) {
    intArgs.put(elementId, 0);
  }

private void parseStringSchemaElement(char elementId) {
    stringArgs.put(elementId, "");
  }

private boolean isStringSchemaElement(String elementTail) {
    return elementTail.equals("*");
  }

private boolean isBooleanSchemaElement(String elementTail) {
    return elementTail.length() == 0;
  }

private boolean isIntegerSchemaElement(String elementTail) {
    return elementTail.equals("#");
  }

203
Args: The Rough Draft

Listing 14-8 (continued)
Args.java (first draft)

private boolean parseArguments() throws ArgsException {
for (currentArgument = 0; currentArgument < args.length; currentArgument++) 
    {
      String arg = args[currentArgument];
      parseArgument(arg);
    }
    return true;
  }

private void parseArgument(String arg) throws ArgsException {
    if (arg.startsWith("-"))
      parseElements(arg);
  }

private void parseElements(String arg) throws ArgsException {
    for (int i = 1; i < arg.length(); i++)
      parseElement(arg.charAt(i));
  }

private void parseElement(char argChar) throws ArgsException {
    if (setArgument(argChar))
      argsFound.add(argChar);
    else {
      unexpectedArguments.add(argChar);
      errorCode = ErrorCode.UNEXPECTED_ARGUMENT;
      valid = false;
    }
  }

private boolean setArgument(char argChar) throws ArgsException {
    if (isBooleanArg(argChar))
      setBooleanArg(argChar, true);
    else if (isStringArg(argChar))
      setStringArg(argChar);
    else if (isIntArg(argChar))
      setIntArg(argChar);
    else
      return false;

return true;
  }

private boolean isIntArg(char argChar) {return intArgs.containsKey(argChar);}

private void setIntArg(char argChar) throws ArgsException {
    currentArgument++;
    String parameter = null;
    try {
      parameter = args[currentArgument];
      intArgs.put(argChar, new Integer(parameter));
    } catch (ArrayIndexOutOfBoundsException e) {
      valid = false;
      errorArgumentId = argChar;
      errorCode = ErrorCode.MISSING_INTEGER;

204
Chapter 14: Successive Reﬁnement

Listing 14-8 (continued)
Args.java (first draft)

throw new ArgsException();
    } catch (NumberFormatException e) {
      valid = false;
      errorArgumentId = argChar;
      errorParameter = parameter;
      errorCode = ErrorCode.INVALID_INTEGER;
      throw new ArgsException();
    }
  }

private void setStringArg(char argChar) throws ArgsException {
    currentArgument++;
    try {
      stringArgs.put(argChar, args[currentArgument]);
    } catch (ArrayIndexOutOfBoundsException e) {
      valid = false;
      errorArgumentId = argChar;
      errorCode = ErrorCode.MISSING_STRING;
      throw new ArgsException();
    }
  }

private boolean isStringArg(char argChar) {
    return stringArgs.containsKey(argChar);
  }

private void setBooleanArg(char argChar, boolean value) {
    booleanArgs.put(argChar, value);
  }

private boolean isBooleanArg(char argChar) {
    return booleanArgs.containsKey(argChar);
  }

public int cardinality() {
    return argsFound.size();
  }

public String usage() {
    if (schema.length() > 0)
      return "-[" + schema + "]";
    else
      return "";
  }

public String errorMessage() throws Exception {
    switch (errorCode) {
      case OK:
        throw new Exception("TILT: Should not get here.");
      case UNEXPECTED_ARGUMENT:
        return unexpectedArgumentMessage();
      case MISSING_STRING:
        return String.format("Could not find string parameter for -%c.", 
                             errorArgumentId);

205
Args: The Rough Draft

Listing 14-8 (continued)
Args.java (first draft)

case INVALID_INTEGER:
        return String.format("Argument -%c expects an integer but was '%s'.", 
                             errorArgumentId, errorParameter);
      case MISSING_INTEGER:
        return String.format("Could not find integer parameter for -%c.", 
                             errorArgumentId);
    }
    return "";
  }

private String unexpectedArgumentMessage() {
    StringBuffer message = new StringBuffer("Argument(s) -");
    for (char c : unexpectedArguments) {
      message.append(c);
    }
    message.append(" unexpected.");

return message.toString();
  }

private boolean falseIfNull(Boolean b) {
    return b != null && b;
  }

private int zeroIfNull(Integer i) {
    return i == null ? 0 : i;
  }

private String blankIfNull(String s) {
    return s == null ? "" : s;
  }

public String getString(char arg) {
    return blankIfNull(stringArgs.get(arg));
  }

public int getInt(char arg) {
    return zeroIfNull(intArgs.get(arg));
  }

public boolean getBoolean(char arg) {
    return falseIfNull(booleanArgs.get(arg));
  }

public boolean has(char arg) {
    return argsFound.contains(arg);
  }

public boolean isValid() {
    return valid;
  }

private class ArgsException extends Exception {
  }
}

206
Chapter 14: Successive Reﬁnement

I hope your initial reaction to this mass of code is “I’m certainly glad he didn’t leave it
like that!” If you feel like this, then remember that’s how other people are going to feel
about code that you leave in rough-draft form. 
Actually “rough draft” is probably the kindest thing you can say about this code. It’s
clearly a work in progress. The sheer number of instance variables is daunting. The odd
strings like “TILT,” the HashSets and TreeSets, and the try-catch-catch blocks all add up to
a festering pile.
I had not wanted to write a festering pile. Indeed, I was trying to keep things reason-
ably well organized. You can probably tell that from my choice of function and variable
names and the fact that there is a crude structure to the program. But, clearly, I had let the
problem get away from me. 
The mess built gradually. Earlier versions had not been nearly so nasty. For example,
Listing 14-9 shows an earlier version in which only Boolean arguments were working.

Listing 14-9 
Args.java (Boolean only)

package com.objectmentor.utilities.getopts;

import java.util.*;

public class Args {
  private String schema;
  private String[] args;
  private boolean valid;
  private Set<Character> unexpectedArguments = new TreeSet<Character>();
  private Map<Character, Boolean> booleanArgs = 
    new HashMap<Character, Boolean>();
  private int numberOfArguments = 0;

public Args(String schema, String[] args) {
    this.schema = schema;
    this.args = args;
    valid = parse();
  }

public boolean isValid() {
    return valid;
  }

private boolean parse() {
    if (schema.length() == 0 && args.length == 0)
      return true;
    parseSchema();
    parseArguments();
    return unexpectedArguments.size() == 0;
  }

private boolean parseSchema() {
    for (String element : schema.split(",")) {
      parseSchemaElement(element);
    }

207
Args: The Rough Draft

Listing 14-9 (continued)
Args.java (Boolean only)

return true;
  }

private void parseSchemaElement(String element) {
    if (element.length() == 1) {
      parseBooleanSchemaElement(element);
    }
  }

private void parseBooleanSchemaElement(String element) {
    char c = element.charAt(0);
    if (Character.isLetter(c)) {
      booleanArgs.put(c, false);
    }
  }

private boolean parseArguments() {
    for (String arg : args)
      parseArgument(arg);
    return true;
  }

private void parseArgument(String arg) {
    if (arg.startsWith("-"))
      parseElements(arg);
  }

private void parseElements(String arg) {
    for (int i = 1; i < arg.length(); i++)
      parseElement(arg.charAt(i));
  }

private void parseElement(char argChar) {
    if (isBoolean(argChar)) {
      numberOfArguments++;
      setBooleanArg(argChar, true);
    } else
      unexpectedArguments.add(argChar);
  }

private void setBooleanArg(char argChar, boolean value) {
    booleanArgs.put(argChar, value);
  }

private boolean isBoolean(char argChar) {
    return booleanArgs.containsKey(argChar);
  }

public int cardinality() {
    return numberOfArguments;
  }

public String usage() {
    if (schema.length() > 0)
       return "-["+schema+"]";

208
Chapter 14: Successive Reﬁnement

Listing 14-9 (continued)
Args.java (Boolean only)

else
      return "";
  }

public String errorMessage() {
    if (unexpectedArguments.size() > 0) {
      return unexpectedArgumentMessage();
    } else
      return "";
  }

private String unexpectedArgumentMessage() {
    StringBuffer message = new StringBuffer("Argument(s) -");
    for (char c : unexpectedArguments) {
      message.append(c);
    }
    message.append(" unexpected.");

return message.toString();
  }

public boolean getBoolean(char arg) {
    return booleanArgs.get(arg);
  }
}

Although you can ﬁnd plenty to complain about in this code, it’s really not that bad.
It’s compact and simple and easy to understand. However, within this code it is easy to see
the seeds of the later festering pile. It’s quite clear how this grew into the latter mess.
Notice that the latter mess has only two more argument types than this: String and
integer. The addition of just two more argument types had a massively negative impact on
the code. It converted it from something that would have been reasonably maintainable
into something that I would expect to become riddled with bugs and warts. 
I added the two argument types incrementally. First, I added the String argument,
which yielded this:

Listing 14-10 
Args.java (Boolean and String)

package com.objectmentor.utilities.getopts;

import java.text.ParseException;
import java.util.*;

public class Args {
  private String schema;
  private String[] args;
  private boolean valid = true;
  private Set<Character> unexpectedArguments = new TreeSet<Character>();
  private Map<Character, Boolean> booleanArgs = 
    new HashMap<Character, Boolean>();

209
Args: The Rough Draft

Listing 14-10 (continued)
Args.java (Boolean and String)

private Map<Character, String> stringArgs = 
    new HashMap<Character, String>();
  private Set<Character> argsFound = new HashSet<Character>();
  private int currentArgument;
  private char errorArgument = '\0';

enum ErrorCode {
    OK, MISSING_STRING}

private ErrorCode errorCode = ErrorCode.OK;

public Args(String schema, String[] args) throws ParseException {
    this.schema = schema;
    this.args = args;
    valid = parse();
  }

private boolean parse() throws ParseException {
    if (schema.length() == 0 && args.length == 0)
      return true;
    parseSchema();
    parseArguments();
    return valid;
  }

private boolean parseSchema() throws ParseException {
    for (String element : schema.split(",")) {
      if (element.length() > 0) {
        String trimmedElement = element.trim();
        parseSchemaElement(trimmedElement);
      }
    }
    return true;
  }

private void parseSchemaElement(String element) throws ParseException {
    char elementId = element.charAt(0);
    String elementTail = element.substring(1);
    validateSchemaElementId(elementId);
    if (isBooleanSchemaElement(elementTail))
      parseBooleanSchemaElement(elementId);
    else if (isStringSchemaElement(elementTail))
      parseStringSchemaElement(elementId);
  }

private void validateSchemaElementId(char elementId) throws ParseException {
    if (!Character.isLetter(elementId)) {
      throw new ParseException(
        "Bad character:" + elementId + "in Args format: " + schema, 0);
    }

}

private void parseStringSchemaElement(char elementId) {
    stringArgs.put(elementId, "");
  }

210
Chapter 14: Successive Reﬁnement

Listing 14-10 (continued)
Args.java (Boolean and String)

private boolean isStringSchemaElement(String elementTail) {
    return elementTail.equals("*");
  }

private boolean isBooleanSchemaElement(String elementTail) {
    return elementTail.length() == 0;
  }

private void parseBooleanSchemaElement(char elementId) {
    booleanArgs.put(elementId, false);
  }

private boolean parseArguments() {
for (currentArgument = 0; currentArgument < args.length; currentArgument++) 
    {
      String arg = args[currentArgument];
      parseArgument(arg);
    }
    return true;
  }

private void parseArgument(String arg) {
    if (arg.startsWith("-"))
      parseElements(arg);
  }

private void parseElements(String arg) {
    for (int i = 1; i < arg.length(); i++)
      parseElement(arg.charAt(i));
  }

private void parseElement(char argChar) {
    if (setArgument(argChar))
      argsFound.add(argChar);
    else {
      unexpectedArguments.add(argChar);
      valid = false;
    }
  }

private boolean setArgument(char argChar) {
    boolean set = true;
    if (isBoolean(argChar))
      setBooleanArg(argChar, true);
    else if (isString(argChar))
      setStringArg(argChar, "");
    else
      set = false;

return set;
  }

private void setStringArg(char argChar, String s) {
    currentArgument++;
    try {

211
Args: The Rough Draft

Listing 14-10 (continued)
Args.java (Boolean and String)

stringArgs.put(argChar, args[currentArgument]);
    } catch (ArrayIndexOutOfBoundsException e) {
      valid = false;
      errorArgument = argChar;
      errorCode = ErrorCode.MISSING_STRING;
    }
  }

private boolean isString(char argChar) {
    return stringArgs.containsKey(argChar);
  }

private void setBooleanArg(char argChar, boolean value) {
    booleanArgs.put(argChar, value);
  }

private boolean isBoolean(char argChar) {
    return booleanArgs.containsKey(argChar);
  }

public int cardinality() {
    return argsFound.size();
  }

public String usage() {
    if (schema.length() > 0)
      return "-[" + schema + "]";
    else
      return "";
  }

public String errorMessage() throws Exception {
    if (unexpectedArguments.size() > 0) {
      return unexpectedArgumentMessage();
    } else
      switch (errorCode) {
        case MISSING_STRING:
          return String.format("Could not find string parameter for -%c.", 
                               errorArgument);
        case OK:
          throw new Exception("TILT: Should not get here.");
      }
    return "";
  }

private String unexpectedArgumentMessage() {
    StringBuffer message = new StringBuffer("Argument(s) -");
    for (char c : unexpectedArguments) {
      message.append(c);
    }
    message.append(" unexpected.");

return message.toString();
  }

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
