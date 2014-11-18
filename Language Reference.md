_This is a language reference for bryg 0.4. It has not been fully edited for the current version._

This reference explains the bryg template language for the JVM and only touches on the Java API briefly. The latter will be explained in detail on another page.

The reader of this reference is expected to know Java. This document is not a tutorial, it merely describes the features of the language.


# Introduction

Bryg is a statically typed language, similar to Java. The type system of bryg is essentially the same as Java's, but types can not be defined in bryg. The first time a template is loaded, the source is parsed with ANTLR and compiled with a custom compiler to JVM bytecode.

Bryg tries to infer types where it can, but due to the limitations of the JVM regarding generic types, this is not always possible. Where types are expected, a type can always be specified by the programmer, either for clarity or to ensure type safety.

A template consists of (possibly multiple) fragments, which are functions that can be called from bryg code or through the Java API. This API call is **dynamically typed**, which was inevitable, since the code that calls the fragment functions is compiled before the template.

Bryg is mainly a template language; While the high-level features and static type system might suggest otherwise, it is not intended for purposes not linked to text generation. Additionally, while bryg is designed to be used to generate other text than HTML, in its current state it is intended to produce HTML and this language reference reflects that in examples and text alike. This does **not** mean that bryg is a markup language: It is a programming language first, with syntax and semantics that allow easy and intuitive text generation.


# Environment

_Some information in this section may be better suited for the Java API guide._

An environment loads templates and prepares them for execution. It also holds the model for global variables. You can use multiple environments in a single program to separate different responsibilities of a program.

Each environment can have its own class name resolver, which crawls specified packages to find out class names. This works like a Java import, but across the environment. There is currently no way to resolve naming conflicts, so be sure to use multiple environments if your project gets too big.

Template names are first requested by the programmer, which means that the environment commonly does not know a template until it is requested (or referenced from another template). The source loader, which accesses the template source (commonly from the file system), can use the template name to get to the source. The file source loader sees packages as file paths, so for example the full name `app.example.Test` leads to the file `<root>/app/example/Test.bryg`.


# Structure

A bryg template consists of:

* Zero or more input parameter declarations, which are called the _general parameters_.
* Followed by zero or more statements, which are the statements of the `render` fragment. The `render` fragment is **always** defined.
* Followed by zero or more fragment definitions.

## Input Parameters

Input parameters must be declared with a type and an alphanumeric id:

    in String name

The keyword `in` indicates a parameter. You can substitute that keyword with `opt`, to indicate an **optional** parameter:

    opt String name

Optional parameters are allowed to be `null`, while mandatory parameters are not. Note that `null` equals _not defined_ in the context of input parameters.

Primitive parameters (e.g. `int` or `float`) may not be optional, since they can not be null. If you need optional ones, use their corresponding box types (e.g. `Integer` or `Float`).

## Fragments

A fragment is a callable function of a template. You can define zero or more fragments per template:

    frag heading
      h1: Hello Fragment

A fragment can also specify input parameters:

    frag heading
      in String name
      h1: Hello \{name}

It should be clarified here that fragments **do not** return any value.

Fragments can be called via template fragment calls. From Java, they are called via the _Unit.call_ method.

## Scopes

A scope determines the existence of a variable declaration.

There is a global scope, which exists in the whole environment, hence across all templates. The template scope exists across the whole template and includes the general parameter variables. Local scopes range across blocks.

Every scope, except the global scope, has a parent, which is the scope it was created in. A local scope may have the template scope as a parent, or another local scope. Declaring a variable in a scope, while the variable is already declared in a parent scope, overshadows the parent scope's variable for the duration of the current scope.

Variables overshadow functions when both were declared in the same scope. Otherwise, the normal rules apply.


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
  * Access expressions
* The following control flow statements are defined:
  * If-else
  * While
  * Each
  They are explained below.
* Variable declarations allow to declare a variable.
* Block function calls, which take a block as an additional parameter. Currently, only special functions can be called with a block, as Java does not support this feature and you can not declare functions in bryg.
* Template fragment calls, which allow to call other templates and closures from bryg.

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

Due to the way how interpolations are currently parsed, a `}` is not allowed inside an interpolation at all, **including** strings. This should generally not be a problem, but this limitation will be fixed in a future version.

### Numbers

Bryg supports integer, float and double literals.

Integers are noted down in decimal form and have the type `int`:

    42

Long integers have the type `long` and must have an `l` or `L` suffix:

    12468l
    10000000000L

Float literals have the type `float` and must have an `f` or `F` suffix:

    0.5f
    0.66F

The fraction portion of a float literal may be omitted:

    42f

Double literals have the type `double`:

    0.5

There is no suffix, neither is it allowed to omit the fraction part of the number.

### Null

The literal `null` is a reference that points to a non-existent object:

    mut Object a = null

The type of `null` is `Object`.

### Booleans

The keywords `true` and `false` are boolean values:

    mut flag = false

Their type is `boolean`.

## Operators

Most operators are like their Java counterparts, so if you work with Java regularly (or any language similar to Java), you might only want to check how some operators differ from Java:

* The `instanceof` operator has been renamed to `is`.
* The `!`, `&&` and `||` operators have been renamed to `not`, `and` and `or`, respectively.
* References are compared with `===` and `!==`, using the (value) equality operators `==` and `!=` on objects calls the `equals(Object o)` method of the **left operand**.
* The unary `+` operator has been removed.
* The unary `-` needs to be enclosed in parentheses.

All operators try coercion where applicable.

### Parentheses

Expressions may be grouped with parentheses to override the order of operations:

    a * (b + c)

In the example above, `b + c` would be evaluated before `a * (...)`, although the precedence of a multiplication is higher than the precedence of an addition.

### Order of Operations

Operators are evaluated from left to right in the following order:

* Postfix (`++`, `--`)
* Prefix (`++`, `--`, `-`)
* Unary Operator (`~`, `not`)
* Multiplication/Division/Remainder (`*`, `/`, `%`)
* Addition/Subtraction (`+`, `-`)
* Shift (`<<`, `>>>`, `>>`)
* Relational (`<=`, `>=`, `>`, `<`)
* Type Test (`is`)
* Value Equality (`==`, `!=`)
* Referential Equality (`===`, `!==`)
* Bitwise and (`&`)
* Bitwise xor (`^`)
* Bitwise or (`|`)
* Logical and (`and`)
* Logical or (`or`)
* Assignment (`=`, `+=`, `-=`, `*=`, `/=`, `%=`, `&=`, `|=`, `^=`, `<<=`, `>>>=`, `>>=`)

An assignment is evaluated from right to left, but does currently not return a value.

### Increment and Decrement

The increment operators add 1 to a variable, the decrement operators subtract 1 from a variable. Only variables are currently supported, not fields.

An increment or decrement operator can be used on variables with a number type.

The postfix operators yield the value of the variable first and operate on it then, while the prefix operators follow the opposite order.

    mut a = 5
    a++         // Yields 5 (Return value before increment)
    a--         // Yields 6 (Return value before decrement)
    --a         // Yields 4 (Decrement before returning value)
    ++a         // Yields 5 (Increment before returning value)

### Negation prefix

The `-` prefix negates a numeric expression. In contrast to Java, a negation has to be enclosed in parentheses:

    val b = (-1) * a

This design decision was made to [circumvent serious ambiguities](http://pennekamp.me/2014/11/18/negative-ambiguities.html).

### Arithmetic

The addition operator (`+`) adds two numeric values together:

    5 + 10      // Yields 15

The operator is overloaded to concatenate Strings. If one of the two operands is a String, the other operand is converted to a String (internally, with the help of a `StringBuilder` object):

    'Hello, ' + name + '!'

The substraction operator (`-`) subtracts the right numeric operand from the left numeric operand:

    5 - 10      // Yields -5

The multiplication operator (`*`) multiplies two numeric values:

    5 * 10      // Yields 50

The division operator (`/`) divides the left numeric value by the right numeric value:

    20 / 10     // Yields 2
    5 / 10      // Yields 0, because all operands are integers,
                //   and the result is rounded down in this case.

The remainder operator (`%`) computes the remainder of the left operand when divided by the right operand:

    5 % 10      // Yields 5
    5 % 3       // Yields 2

All arithmetic operands work like the corresponding JVM bytecode instructions.

### Bitwise Operators

The bitwise not (`~`) flips all bytes of an integer expression:

    val a = 0
    ~a          // Yields 0xFFFFFFFF

The bitwise and (`&`) applies the bitwise AND operation to two integers:

    val a = 3
    val b = 2
    a & b       // Yields 0x00000002

The bitwise xor (`^`) applies the bitwise XOR operation to two integers:

    val a = 3
    val b = 2
    a ^ b	    // Yields 0x00000001

The bitwise or (`|`) applies the bitwise OR operation to two integers:

    val a = 1
    val b = 2
    a | b       // Yields 0x00000003

As bryg is a template language, these operators are probably not frequently used, but they are still included to provide powerful expressions, not streamline them where it is not necessary.

### Shift Operators

The left shift operator (`<<`) shifts the left integer operand to the left, by an amount determined by the right integer operand:

    val a = 1
    a << 2      // Yields 4

The right signed shift operator (`>>`) shifts the left integer operand to the right, by an amount determined by the right integer operand. Signed means that the sign of the integer is preserved:

    val a = -16
    a >> 2      // Yields -4

The right unsigned shift operator (`>>>`) shifts the left integer operand to the right, by an amount determined by the right integer operand. Unsigned means that the sign of the integer is not preserved, which is the contrast to the signed right shift operator:

    val a = -16
    a >>> 2     // Yields 1073741820

All shift operations work according to the respective JVM bytecode instructions.

### Relational Operators

The less than or equals operator (`<=`) returns `true` if the left numeric operand is less than or equal the right numeric operand:

    1 <= 4      // Yields true

The greater than or equals operator (`>=`) returns `true` if the left numeric operand is greater than or equal the right numeric operand:

    1 >= 4      // Yields false

The greater than operator (`>`) returns `true` if the left numeric operand is greater than the right numeric operand:

    1 > 4       // Yields false

The less than operator (`<`) returns `true` if the left numeric operand is less than the right numeric operand:

    1 < 4       // Yields true

### Type Test

The `is` operator does the same as the Java `instanceof` operator. It has not been implemented yet.

### Equality

There are two forms of equality:

* Value equality compares two objects or primitives by value. For objects this means that they are compared with the `equals` method declared in the Java `Object` class. Primitive values are compared with their respective instructions.
* Referencial equality can only apply to objects, because the references (stored in variables) of two objects are compared. Referencial equality is a stronger form of value equality, because it is guaranteed that the value of two objects is equal when both references point to the same object. Hence the _stronger_ syntax (Three characters instead of two).

The value equality operator (`==`) checks whether two values are equal:

    1 == 2      // Yields false

Objects are compared according to the rules above. The value inequality operator (`!=`) is the same as `not (a == b)`.

The referencial equality operator (`===`) checks whether two references are equal:

    in Object a
    in Object b
    a === b     // Yields true if a and b have the same reference, otherwise false

The referencial inequality operator (`!==`) is the same as `not (a === b)`.

### Logical Operators

Logical operators are lexically keywords, in contrast to other operators. This was chosen to distinguish these operators further.

The logical `not` inverts a boolean expression:

    mut flag = true
    not flag        // Yields false

The logical `and` takes two boolean expressions:

    true and false  // Yields false

The `and` operator does not evaluate the right expression if the left expression already yielded `false`.

The logical `or` takes two boolean expressions:

    true or false   // Yields true

The `or` operarator does not evaluate the right expression if the left expression already yielded `true`.

### Assignment

The assignment operator (`=`) assigns the right operand to the left mutable variable or field:

    a = 15
    human.age = 55

Assignment operators can not be chained, because they do not yield a value. This technically disqualifies them as expressions, but the grammar clearly sees them as expressions. This is a formal issue that will be addressed, but the current state can be seen as working as intended, when not looking too closely.

As listed above in the order of operations, there are a few operators that can be combined with an assignment. In general,

    a op= b

is the same as

    a = a op b

Thus `a += b` means

    a = a + b

The following operators can be combined with an assignment in this way:

* Arithmetic Operators (`+=`, `-=`, `*=`, `/=`, `%=`)
* Bitwise Operators (`&=`, `|=`, `^=`)
* Shift Operators (`<<=`, `>>>=`, `>>=`)

Note that for example the `+=` operator does not behave exactly like the equivalent in Java when it comes to coercion. For example, this Java code is valid:

    int i = 5
    double d = 37.0
    i += d

The equivalent code in bryg would not be valid, because we can't cast a `double` down to an `int` implicitly. We believe that coercion rules should behave consistently, regardless of the syntax used, so this is an intentional fix for the inconsistent Java coercion.


## Type Casts

You can cast a value to a different type by using the following syntax:

    (Type) value

Note that you do not need to manually cast a value if the compiler does that by coercion already.

You can, for example, cast a long value to an int (which is not covered by coercion):

    (int) l


## Control Flow Statements

The conditions and other information are usually enclosed in parentheses:

    if (flag) statement

This is the same for all control flow statements. When the statement takes a block, however, the parentheses may be omitted:

    if flag
      statement

Although control flow statements can take a statement, to simplify the explanation, we will speak about blocks in both contexts.

### If-else

An `if` takes a condition and executes its block _if_ the condition is true:

    if not dead
      : Oh, thank god.

Otherwise, an optional `else` block will be executed:

    if unicornsExist
      : Yay!
    else
      : Oww. :(

### While

A `while` executes its block _while_ a condition is true:

    while n > 1
      n /= 2

### Each

An `each` iterates an `Iterable` (A `List` or a `Map`, for example):

    in List<Person> persons
    each person in persons
      person.alive = false

It is important to say that the element variable (in the example above `person`) is immutable (but not its fields if it is an object) and bound to the scope of the `each`.

If the element type can not be inferred (which is due to the lack of generic type information at runtime, when bryg templates are compiled), you need to specify the type:

    each Boat boat in harbor.boats ()
      boat.sink ()

The type can be specified at any time, and is then checked against the inferred type if possible.

Arrays are currently not supported in bryg.


## Variable Declarations

Variables need to be declared with either `mut`, which makes the variable mutable, or `val`, which makes the variable immutable. Only mutable variables' values can be changed:

    val a = 0
    mut b = 5
    a += b      // Illegal, as a is immutable
    b += a      // Legal, as b is mutable

However, if a variable with an object type is immutable, only the reference is immutable, non-final fields of the object can still be changed.

A variable declaration needs a name, which must be a valid identifier. The variable is then declared in the current scope under said name.

You can specify a type. This is necessary when a type can not be inferred from the expression, but specifying a type can also be beneficial to type safety, as the specified and inferred type are checked for compatibility, if both are available:

    val Object obj = 0     // This throws an error, because int is not compatible with Object
                           // This is possible in Java (through boxing) and may be allowed in bryg in the future as well.

To allow the compiler to infer a type, you can initialize the variable directly. **Currently**, this is mandatory, as default values are not implemented yet. In the **future**, this will still be mandatory for immutable variables and variables with types that do not have a default value (such as objects without a 0-parameter constructor).


## Access Expressions

When invoking a method on or using a field of an object, you need to _access_ the object. Access expressions have the same syntax and semantics as their counterparts in Java:

    map.put (person.name, person)
    val size = map.size ()

The executed method is selected in two steps:
1. A method is searched that exactly matches the signature of the requested methods (name and argument types).
2. A method with the same name, but parameter types that can be reached by argument coercion is searched. If two or more possible methods are found, an ambiguity error is thrown.


## Variable Expressions

A variable declared in the scope can simply be accessed via its name:

    val answer = 42
    : The answer is \{answer}.


## Function Calls

There are a few different forms of function calls:

* **Method calls** are explained in the Access Expressions section.
* **Function calls** call a function and possibly yield a value.
* **Block function calls** are like function calls, but accept a block as a parameter.
* **Template fragment calls** allow to call other templates and closures.

Arguments of template fragment calls and (block) function calls are allowed to have a **predicate**.

### Function Calls

Only special functions can be called with bryg function calls. Java methods must be called with an access expression.

Function calls in bryg are not required to have parentheses if they take no arguments:

    br

In this example, `br` could be a variable or a function. If `br` is both a function and a variable, the variable supercedes the function.

Arguments may be named, which is important in regards to _special functions_:

    section(id 'content', class 'orange-box')

Note that the argument name and the argument are simply separated by a space.

Argument names are allowed to have hyphens:

    meta(http-equiv 'Content-Type', content 'text/html; charset=UTF-8')

This is mandatory to support all HTML attributes, such as `http-equiv` and `data-*`.

### Block Function Calls

Bryg function calls may take a block or a statement as an argument:

    section(id 'content')
      b: Hi!

In the example above, both functions (`section`, `b`) take a block or statement as an argument. Note that the `b` function call takes the a statement instead of a block.

### Template Fragment Calls

Other templates in the same environment can be called with a template fragment call:

    @functions.Iterate (name 'test', n 30)

The `@` is an indicator to the compiler that a template fragment follows. The `@` is followed by the full name of the template and possibly a fragment name. In this case, the `render` fragment is called as the default fragment of the template.

If you want to call a template at a relative package path, you can use a dot right after the `@`. For example, we might have templates called `app.App`, `app.Test` and `app.example.Wall`. You can call the last two from `app.App` like this:

    @.Test ()
    @.example.Wall ()

If another fragment should be called, you can specify its name:

    @Arithmetic add (1, 5)

Arguments may be named, but this is not required, as you can see in the example immediately above. If all arguments are named, the order of arguments is not important. If at least one argument is unnamed, all arguments have to be passed in the order in which the parameters are declared. The programmer should decide whether a name should be specified or not, if the choice is given by the compiler. Generally, we recommend specifying the name for boolean arguments.

An external fragment call (which calls a fragment outside the current template) needs to both supply general arguments and (fragment-specific) arguments. The `render` fragment only expects general arguments, if there are any. An internal fragment call does not need to supply general arguments, as they have been set at that point. An internal fragment call from a closure calls a fragment of the template the closure was defined in. An internal fragment call looks like this:

    @heading ('Hello World')

If there is a variable defined with the same name as the fragment and Closure as a type, the variable is preferred. Variables with an other type than Closure **do not** supercede fragment functions with the same name.

#### Closures

Closure variables can be called with the same syntax. Take the following template (`Test`):

    in Closure closure
    @closure (name 'Marco')

In contrast to normal fragment calls, all arguments to a closure need to be named.

We can call the template and pass a closure:

    in String place
    @Test
      in String name
      : Greetings from \{place}, \{name}.

When a closure is defined like this, bryg searches for **one** `Closure` input parameter of the template that is called and passes it to this parameter. It is _not_ possible to define more than one closure per template call. Closures can not take a closure parameter (_This will probably be allowed in the future_).

A closure can have input parameters like a template, but it can also capture variables declared outside the closure. Captured variables are immutable to discourage changing them to no effect outside the closure.

When a closure captures a variable, it is copied to the closure's scope. Objects are not cloned, so changing an object's state in the closure will have effect on the same object outside the closure, since only the reference is copied.

### Argument Predicates

The existence of an argument of a call (except a method call) can be _invalidated_ by an argument predicate. The predicate is a boolean expression. The argument is not passed to the function or template if the predicate is `false`:

    tr(class 'odd' if i % 2 == 1)

In the case of templates, an argument predicate

    @Test (a if flag)

is semantically equivalent to

    mut Integer a = 0
    if (flag)
      a = null
    @Test (a)

with one exception: In the latter example, the variable is still attached to the model. This makes no difference, since `null` equals _undefined_ in the context of models.


# Coercion

Coercion implicitly converts a value to a different expected type. Coercion can only happen between certain types. Coercion rules in Bryg mostly follow Java rules.

## Primitive Types

Boolean and character values are not subject to coercion. Byte and short count as integers.

* If integer types differ, the values are promoted to long if at least one type is long, otherwise to int.
* If floating point types differ, the values are promoted to double.
* A floating point value and an integer value are handled according to these rules:
  * Long values are always promoted to double values. If the floating point value is a float, it is promoted to double as well.
  * If the floating point value is a float, the integer value is promoted to float. Otherwise, both values are promoted to double.

### Boxing and Unboxing

When an object is expected, a primitive value is automatically boxed into the corresponding object type.

When a primitive value is expected and a boxed primitive is supplied, the object is automatically unboxed. For example, input parameters are automatically unboxed.

Boxing and unboxing happens in cases where coercion is currently supported.

## Class Types

An object can be coerced to a superclass or (super-)interface type.

Currently, this type of coercion is only supported in method calls.


# Special Functions

## HTML Tags

HTML tags are implemented as functions. HTML tags that can have content (e.g. `body`), are implemented as block functions.

Tags and attributes are supported according to the HTML5 specification. While additional tags must be registered as special functions, invalid attributes merely cause a warning.

## Discard

The `discard` function suppresses printing expression results:

    mut i = 0
    while i < 10
      : Hi!
      discard ++i

In the example above, the index `i` would not be printed. Discards can be nested.


# Lexical Characteristics

## Keywords

The following keywords are currently defined in bryg:

* and
* each
* else
* false
* frag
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

## Indentation

A block is recognized if the indentation on the next line is greater than the indentation on the current line. This indentation is placed on a stack. The end of the block is reached when any of the following lines (lines consisting **only** of whitespace and comments are not considered) has an indentation less than that placed on the stack for the respective block.

Block strings are read in the same way.

In general, a bryg document should be indented with spaces, but tabs are handled as well. In the style of Python, the bryg lexer does the following when it encounters a tab:

A tab counts as 1 or 2 spaces. Is the indentation a multiple of 2, 2 spaces are added to the indentation. Otherwise, only 1 space is added. This means that, for example, a space and a tab at the beginning of a line count only as 2 indents, instead of 3, were we using a fixed tab value. We chose the value of 2, because we expect the standard indentation per block to be 2, instead of 4 or 8, because HTML code often relies on deeply nested structures.

If you want to use tabs, set the indentation in your text editor to 2 for bryg files. The algorithm above allows you to mix spaces and tabs freely, but this is generally bad practice, because other programs (and programmers) might display tabs differently, which will be confusing **especially** if you mix tabs and spaces. We recommend just using spaces.
