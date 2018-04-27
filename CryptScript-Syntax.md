# CryptScript language features and syntax

## Basic types

### Number

All numbers in CryptScript are of this type.  Whole numbers are represented with no decimal point.

**Example:**
```
>>> foo = 21
>>> bar = 3.14
>>> baz = -2
>>> notADecimal = 3.00
>>> notADecimal
3
```
### String

A string of characters. Nothing special here.

The following escape characters are available for use in strings:

| Character | Representation |
| :-: | - |
| \a | Bell |
| \b | Backspace |
| \f | Formfeed |
| \n | New line |
| \r | Carriage return |
| \t | Horizontal tab |
| \v | Vertical tab |
| \' | Single quote |
| \" | Double quote |
| \\ | Backslash |

**Example:**
```
>>> "hello world"
hello world
>>>"\"hello\nworld\""
"hello
world"
```

### Boolean

A boolean value, True or False. True evaluates to 1 and False evaluates to 0. In the other direction, 0 evaluates to False and any other number evaluates to True. Strings, Lists, and Dictionaries evaluate to True if they are not empty. All other types evaluate to True if they are not Zilch.

**Example:**
```
>>> 1 == 1
True
>>> True + 3
4
>>> "" == False and [] == False
True
```

### Zilch

A special type representing no value.

### List

A list of objects. A list can be any size and can contain any type of object. List indices start at 0 and negative indices are relative to the end of the list.

**Example:**
```
>>> words = ["nice", "cool", "good", "okay"]
>>> words[0]
nice
>>> words[-2]
good
>>> coolStuff = [1337, "me", ["I'm in a sub-list", 2]]
```

### Dictionary

A list of unordered key-value pairs. Keys must be immutable and cannot have two entries.

**Example:**
```
>>> coolnessLevels = { "LvInSaNevL": 34, "Anti-Antidote": Zilch, "James": "AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA" }
>>> coolnessLevels["LvInSaNevL"]
34
```

### Routine

A Routine is a section of reusable code that can take arguments and return values. There are some built-in Routines, and users can define their own.

**Example:**
```
>>> routine increment(value)
... submit value + 1
... concur
>>> increment(5)
6
```

## Operators

CryptScript has 6 basic mathematical operators and 9 basic boolean operators

### Mathematical Operators

| Character | Operation |
| - | - |
| + | Addition |
| - | Subtraction |
| * | Multiplication |
| / | Division |
| % | Modulo |
| ^ | Exponentiation |

### Boolean Operators

Some boolean operators can be written multiple ways

| Representation | Operation |
| - | - |
| not, ! | NOT |
| and, && | AND |
| or, \|\| | OR |
| xor, \|> | XOR |
| == | Equality |
| != | Inequality |
| > | Greater than |
| < | Less than |
| >= | Greater than or equal to |
| <= | Less than or equal to |

## Syntax

### Conditionals

Conditional statements execute if the given condition evaluates to True.

**Example:**
```
>>> bushDid9_11 = True
>>> given that bushDid9_11 do
... write("jet fuel can't melt steel beams")
... concur
jet fuel can't melt steel beams
>>> zeroPointNineRepeating = 1
>>> given that zeroPointNineRepeating != 1 do
... write("haha epic prank'd ya")
... otherwise
... write("everything is right with the world")
... concur
everything is right with the world
>>> guessAndCheck = 3
>>> given that guessAndCheck == 1 do
... write("one")
... if however guessAndCheck == 2 do
... write("two")
... if however guessAndCheck == 3 do
... write("three")
... concur
three
```

### Loops

CryptScript contains the following 2 types of loops:

`as long as <condition> do` continues to execute as long as `<condition>` evaluates to True.

`through <variable>, <start>, <end>, <step> do` sets `<variable>` to `<start>` and executes the code block, incrementing `<variable>` by `<step>` towards `<end>` until it reaches or goes beyond `<end>`. if `<step>` is omitted, it is set to 1, and if `<start>` and `<step>` are omitted, they are set to 0 and 1, respectively.

**Examples:**
```
>>> str = "WH"
>>> as long as length(str) < 20 do
... str = str + "E"
... concur
>>> str
WHEEEEEEEEEEEEEEEEEE
>>> through i, 3 do
... write(i)
... concur
0
1
2
>>> sum = 0
>>> through i, 2, 8, 2 do
... sum = sum + i
... concur
>>> ~ sums 2, 4, and 6
>>> sum
12
>>> through i, 0, -10, 2 do
... write(i / 2)
... concur
0
-1
-2
-3
-4
```