This roadmap lays out planned features for the next releases. It focuses on new features, so it is not a detailed TODO list.


## v0.3

### Fragment Definitions

_This is the defining feature planned for Bryg 0.3._

Fragment functions can be declared in the template. Each fragment can be called from inside and outside the template. Statements outside of fragments still belong to the `render` function. Input parameters outside of fragments are not only the input for the `render` function, but also for all fragment functions. 

For example (Welcome.bryg):

    in String name
    
    head()
    : Welcome, \{name}!

    frag head
      h2 name

In the example above, a fragment function `head` is declared. The fragment can either be called from the template directly, in which case only parameters specific to `head` need to be supplied – the default input parameters are already supplied, or from another template:

    @.Welcome head(name 'Doug')

This is akin to a normal template fragment call, but with the specific fragment function name after the template name. Note that `@Template render(...)` is the same as `@Template(...)`.

Fragment functions can declare their own input parameters:

    frag list
      in List<Object> objects
      ul
        each object in objects
          li object

Fragment functions do **not** return a value. Function definitions _may_ be introduced in a later version, but the programmer should consider to keep most of the logic that does not directly affect a view/template outside the template engine.

### Improved Coercion 

Coercion will be implemented for method and function calls, where possible, and the boxing/unboxing of primitives will be improved.
