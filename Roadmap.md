This roadmap lays out planned features for the next releases. It focuses on new features, so it is not a detailed TODO list.


## v0.3

### Template Block Parameter

A template can now accept at most **one** block as a parameter:

    ; Profile.bryg
    in String name
    in Block block
    
    html
      head title: \{heading}'s Profile
      body
        block

Which can be called like this:

    @Profile(name 'Marco')
      b: Hi!
    
The type `Block` is an interface that can be implemented by Java as well, and passed via a Model from outside of bryg. The function that executes the block code is called implicitly.

When a block is defined directly in bryg, it can use the model of the bryg file the block was defined in.

### Improved Coercion 

Coercion will be implemented for method and function calls, where possible, and the boxing/unboxing of primitives will be improved.


## v0.4

### Fragment Definitions

Fragment functions can be declared in the template. Each fragment can be called from inside and outside the template. Statements outside of fragments still belong to the `render` function. Input parameters outside of fragments (called _general parameters_) are not only the input for the `render` function, but also for all fragment functions. 

For example (Welcome.bryg):

    in String name
    
    head()
    : Welcome, \{name}!

    frag head
      h2 name

In the example above, a fragment function `head` is declared. The fragment can either be called from the template directly, in which case only parameters specific to `head` need to be supplied – the general input parameters are already supplied, or from another template:

    @.Welcome head(name 'Doug')

This is akin to a normal template fragment call, but with the specific fragment function name after the template name. Note that `@Template render(...)` is the same as `@Template(...)`.

Fragment functions can declare their own input parameters:

    frag list
      in List<Object> objects
      ul
        each object in objects
          li object

Fragment functions do **not** return a value. Function definitions _may_ be introduced in a later version, but the programmer should consider to keep most of the logic that does not directly affect a view/template outside the template engine.

### Omission of Parameter Names in Template Fragment Calls

Currently, when calling a template, all arguments must be named:

    @AdditionVisualization(a 12, b 8)
    
When the arguments are in the right order (parameters in order of declaration, general before fragment-specific), names can now be omitted:

    @AdditionVisualization(12, 8)
    
Note that, for the sake of clarity, the latter is not always the best approach. For example, boolean values should generally be named:

    @Test(debug true)
    
instead of

    @Test(true)
    
unless the purpose of the parameter is perfectly clear from the template name. 


## Before v1.0

### Improved Error Handling

The lexer, parser and JIT should give adequate information about a failed compilation, with more than one JIT error (currently conveyed with the use of BrygJitExceptions) per compilation.