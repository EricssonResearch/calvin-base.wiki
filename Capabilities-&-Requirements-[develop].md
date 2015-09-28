## Runtime capabilities

As of release 0.3.0, the runtime capabilities have been somewhat formalised (and will be formalised further in upcoming release.) It is now possible to query the runtime for its capabilities, via the calvinsys object, and check if a certain capability is present on a runtime. 

This is currently only used with the `requires` attribute of an Actor, in order to ensure an actor can be instantiated and execute on the runtime.

## Actor requirements

In principle, there is nothing preventing an actor from importing any python package and make free use of its functionality. However, in order to make full use of the Calvin framework, an actor should be completely free of external dependencies, and only use platform specifics exposed via the runtime it is executing on.

In release 0.3.0, an actor can list all required capabilities in a `requires` list, and this list is checked when the actor is instantiated, and the actor can then make use of the associated capability.

For example, the actor `io.FileReader` needs access to file handling functionality, thus includes the requirement

```python
    requires = ['calvinsys.io.filehandler']
```

In order to then use the functionality, the following is included the `init` function of the actor:

```python
   self.use('calvinsys.io.filehandler', shorthand='file')
```

This gives the actor access to all filehandler functionality using, e.g.

```python
   self['file'].open(filename, mode)
```