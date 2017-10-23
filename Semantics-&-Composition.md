# Semantics

FShade's composition is motivated by function composition and extends the concept to multi-parameter functions. Every shader takes a number of inputs and produces a number of outputs. In order to identify these in-/outputs FShade introduces so called *Semantics* which can be applied to records as field-attributes.

```fsharp
type Vertex =
    {
        [<Semantic("Thing")>] t : V4d
        [<Position>] p : V4d
    }
```

Note that ```[<Position>]``` is just a shorthand for ```[<Semantic("Position")>]```.

These semantic annotations are used for two different things by FShade:
1. Some special semantics are associated with system values (e.g. Position or some other system intrinsics)
2. The composition works by binding semantics together.

# Shader Compostion
The ```compose``` function works by chaining two shaders together sequentially (using the left outputs as inputs for the right). A little example illustrates the process.
Consider the following abstract shader ABIs
![shaders](img/shader21.png)

When composing these two shaders the result will look like
![compose](img/shader31.png)

Several things can be seen here:
1. *B* takes the color from *A* but does not produce a color. That is why *A*'s color gets passed to the output
2. *A* and *B* both produce a normal but since we're composing *A* with *B* (and not the other way round) we finally end up with *B*'s normal
3. *B* expects a kind which is not produced by *A* so it gets passed from the input directly to *B*

As this example illustrates FShade needs to be able to **pass** values through shaders which is relatively easy for vertex and fragment shaders but can be hard (or even impossible) for geometry or tessellation shaders.
FShade provides constructs that allow that kind of value-passing which will be described in more detail later on. For the moment let's just assume that these things just work and FShade takes care of all the parameter passing.

# Effect Composition
TODO: composition for whole Effects

# Linking
TODO: linking Effects makes their inputs tight

# Tools
TODO: SourceVertexIndex, etc.