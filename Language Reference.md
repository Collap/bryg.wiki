_This is a language reference for bryg 0.2, which is currently in **development**._

This reference explains the bryg template language for the JVM and only touches on the Java API briefly. The latter will be explained in detail on another page. 


# Introduction

Bryg is a statically typed language, similar to Java. The type system of bryg is essentially the same as Java's, but types can not be defined in bryg. The first time a template is loaded, the source is parsed with ANTLR and compiled with a custom compiler to JVM bytecode. 

Bryg tries to infer types where it can, but due to the limitations of the JVM regarding generic types, this is not always possible. Where types are expected, a type can always be specified by the programmer, either for clarity or to ensure type safety. 

Bryg does not have function declarations - yet. The source is compiled and results in a function called _render_, which can then be called through the API. This API call is **dynamically typed**, which was inevitable, since the code that calls the _render_ function is compiled before the template. 

Bryg is mainly a template language; While the high-level features and static type system might suggest otherwise, it is not intended for purposes not linked to text generation. Additionally, while bryg is designed to be used to generate other text than HTML, in its current state it is intended to produce HTML and this language reference reflects that in examples and text alike.


# Structure

A bryg template is a source file (.bryg), which consists of zero or more input parameter declarations, followed by zero or more statements. Before the first statement, all input parameters must be declared.

## Input Parameters

Input parameters must be declared with a type and an alphanumeric id:

    in String name

The keyword `in` indicates a parameter. You can substitute that keyword with `opt`, to indicate an **optional** parameter:

    opt String name

Optional parameters are allowed to be `null`, while mandatory parameters are not. Note that `null` equals _not defined_ in the context of input parameters. 

Primitive parameters (e.g. `int` or `float`) may not be optional, since they can not be null. If you need optional ones, use their corresponding box types (e.g. `Integer` or `Float`).

## Scopes

A scope determines the existence of a variable declaration.

There is a global scope, which exists in the whole environment, hence across all templates. The template scope exists across the whole template and includes the input parameter variables. Local scopes range across blocks.

Every scope, except the global scope, has a parent, which is the scope it was created in. A local scope may have the template scope as a parent, or another local scope. Declaring a variable in a scope, while the variable is already declared in a parent scope, overshadows the parent scope's variable for the duration of the current scope.


# Statements

In other template languages, statements need to be indicated, while normal text can just be written down. Bryg is the exact opposite: Text needs to be indicated, while statements can be written without any special syntax. The difference to Java, for example, is that every statement which is an expression is printed out, unless the value is discarded. This makes it easy to print text, while it takes away the awkward syntax of other template languages.

Statements are terminated by newlines.

## Kinds of Statements

There are different kinds of statements, which have different purposes:

* Blocks group statements.
* Expressions have a return value, which can either be used by other statements or printed out. The following expressions are included in bryg:
  * Literals
  * Operators
  * Type casts
  * Function calls
  * Variable expressions
* The following control flow statements are defined:
  * If-else
  * While
  * Each
  They are explained below.
* Variable declarations allow to declare a variable.
* Block function calls, which take a block as an additional parameter. Currently, only special functions can be called with a block, as Java does not support this feature and you can not declare functions in bryg. Calls to other bryg templates do not accept a block either.
* Template fragment calls, which allow to call other templates from bryg.

Each kind is explained in detail below.

## Blocks

A block is a list of one or more statements. A block is indicated by indentation:

    html
      head title: Hello Bryg
      body
        : Hello Bryg

Every block opens a new scope.

## Literals

### Strings

Bryg features 3 ways to specify string literals.

The basic version features single quotes:

    'Hello Bryg'

There is no support for double quotes.

You can also specify a string literal until the end of the line:

    : Hello Bryg

Note that all whitespaces before the first and after the last letter are trimmed, so the string in this example is equivalent to the string in the first example. If you need to preserve whitespaces, use single quote strings.

Multi-line strings are specified with the help of indentation:

    : 
      This is the first line of the block string.
          This text is indented.
      More text.

The colon must be followed by whitespaces and a newline, and the text itself must be indented, otherwise the block string is not valid. The indentation of the text is preserved, so the first (non-blank) line of the text determines the indentation baseline. In the example above, the second line of the text would be indented by 4 spaces, while the other two lines would not be indented.

While they are called _block strings_, technically, they are no blocks. Instead, the lexer recognizes the colon and indentation, and pushes a string token.

#### Interpolation

Expressions can be embedded into strings. It is important to distinguish between statements and expressions here: Only a single expression is allowed in an interpolation.

    in String name
    : Hello \{name}!

The example above prints the parameter `name`. Invoking the template with the name `Bryg` leads to:

    Hello Bryg!

### Numbers

Bryg currently supports integer, float and double literals.

Integers are noted down in decimal form:

    42

There is currently no support for type suffixes, all integers are of the `int` type. This means that currently, integers above 2^31 - 1 can not be represented as a literal. This will be changed in future versions of bryg.

Float literals have the type `float` and must have a `f` or `F` suffix:

    0.5f
    0.66F

The fraction portion of a float literal may be omitted:

    42f

Double literals have the type `double`:

    0.5

There is no suffix, neither is it allowed to omit the fraction part of the number.

### Null

The literal `null` is a reference that points to an non-existent object:

    mut Object a = null

The type of `null` is `Object`.

### Booleans

The keywords `true` and `false` are boolean values:

    mut flag = false

Their type is `boolean`.

## Operators

## Type Casts

## Variable Expressions

## Control Flow Statements

### If-else

### While

### Each

## Variable Declarations

## Function Calls

## Template Fragment Calls


# Coercion




# Special Functions

## HTML Tags

HTML tags are implemented as functions, since function calls can take a block of code.

## Discard


# Lexical Characteristics

## Keywords

The following keywords are currently defined in bryg:

* and
* each
* else
* false
* if
* in
* is
* mut
* not
* null
* opt
* or
* true
* val
* while

Before bryg is ready for production, keywords may be added or removed from the list. Keyword changes beyond that must lead to a new major version of bryg.

## Identifiers

An identifier consists of alphanumeric characters. Underscores are **not** supported yet.

Keywords supersede identifiers. If you need an identifier that equals a keyword, you can use backticks:

    `and` = 42

Backticks can also be used with non-keyword identifiers. This notation does **not** allow any special characters not supported by the normal identifier notation.