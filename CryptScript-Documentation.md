# Classes

## Interpreter

Top-level class that runs the interactive interpreter, lexer, and parser

### Methods

#### `Start(string)`

The main loop of the interpreter. Takes a filename to be read and interpreted. Starts the interactive console interpreter when null is passed in as filename.

#### `ThrowError(Error)`

Causes execution of the program to stop and displays an error message for the given error.

## Lexer

Parses raw string input into Tokens.

### Methods

#### `Tokenize(string)`

Converts the given string into a list of Cryptscript Tokens.

## Line

Container class for a line of code, as a list of Tokens. Used for keeping track of line numbers easily.

## Parser

The most central class of the entire interpreter. Responsible for executing code, and evaluating large mathematical expressions.

### Methods

#### `PreParse(List<Token>)`

Takes a list of tokens and performs some necessary pre-parsing steps, which consists of grouping some tokens together, such as the tokens that make up a called routine, an indexed object, or an explicit list or dictionary.

#### `Parse(Line, bool)`

The main workhorse of the interpreter. Takes a single line of code and executes it. Also takes a boolean for whether or not this function call is a sub-parser, i.e. it is called from somewhere other than the Interpreter's main loop.

#### `EvaluateExpression(List<Token>)`

Parses a list of Tokens containing any mathematical expression into a single instance of the Expression class.

#### `ParseCommaSyntax(List<Token>)`

Splits a list of Tokens into many smaller lists of Tokens where commas are found.

#### `CreateFromToken(Token)`

Creates an instance of IObject from the given Token.

#### `CreateObject(object)`

Creates an instance of IObject from a primitive type.

#### `FindClosingBrace(List<Token>, int)`

Finds the closing parenthesis, square brace, or curly brace corresponding to the brace at the given index of the given list of Tokens.

