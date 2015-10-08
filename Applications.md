## Assumptions on a Calvin application

* An _application_ is a set of actors and a graph describing the connections
* The application graph is static during application lifetime
* Actor _classes_ are uniquely identifiable
* Actor _instances_ are uniquely identifiable
* If a actor instance is migrated it retains its unique id
* Actors run on _nodes_
* Actors communicate over _ports_
* Each input port receives tokens from exactly one output port
* Each output port may connect to one or more connected input ports (fan-out)
* Fan-out delivers the same sequence to all readers 

## Writing CalvinScript Applications

The structure of a CalvinScript is as follows:

1. an optional list of component declarations
2. an optional program 

### A CalvinScript program

A program consists of a list of instantiations and a list of connections (and comments).

An instantiation (of an actor) is is a statement of the form:

    <actor>:<Namespace>.<ActorType>(<named_argument_list>)

e.g.

    src:std.Counter()
    output1:io.StandardOut()

where we have created two actors, `src` and `output1` of type `Counter` and
`StandardOut`, belonging to the `std` and `io` namespace, respectively.

A connection describes how actors are connected over ports using the form:

    <actor>.<outport> > <actor>.<inport>

e.g.

    src.integer > output1.token

where the integer sequence produced by `src` on its `integer` output port is
connected to the `token` input port of the `output1` actor.
The resulting application will write a sequence of integer to the log.

Together, the instantiations and connections describe the application graph.

### A CalvinScript component declaration

To provide a means for hierarchy and reuse, it is possible to declare _components_ in CalvinScript.

A component declaration has the form:

    component <ComponentName>(<argname_list>) <inport_list> -> <outport_list> {
      <program>
    }

Reading the above from left to right we have a keyword `component`, a name for
the new component, a possibly empty list of the names of the arguments to the
component instantiation, a list of input port names and a list of output port
names (either of which may be empty), and a CalvinScript program between the
curly brackets. When referring to the ports of the component from within the same, 
they should be prefixed with `.`.

As always, an example might be useful:

    component DelayedCounter(delay) -> integer {
      """
      Produce a sequence of numbers with a short delay between numbers
      """
    
      ctr : std.Counter()
      delay : std.Delay(delay = delay)

      ctr.integer > delay.token
      delay.token > .integer
    }
    
    dctr : DelayedCounter(delay=0.5)
    out  : io.StandardOut()

    dctr.integer > out.token


In the above script, the component is immediately usable since it is defined in
the same source file as the program using it. For other users to enjoy its
benefits, it can be installed locally. To install a component, use the compiler
with the `--install` directive on the file where one or more components was
defined, together with the namespace under which to install the components. NB.
Only components will ever be installed, never scripts themselves nor the
program following the component declaration.

Example:

    $ csinstall --script script.calvin --all --namespace usr

This will install all components found in script `script.calvin` in namespace `usr`.
These will behave just like any other actor, and can be used by other scripts.
