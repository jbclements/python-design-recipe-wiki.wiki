A pile of definitions. Okay, maybe just one. We'll see how it goes.

Nearly everything here is adapted from [*How To Design Programs*](http://www.ccs.neu.edu/home/matthias/HtDP2e/), by Felleisen, Flatt, Findler, and Krishnamurthi. This material adapts it to Python, taking into account Python's issues.

# The Design Recipe

The design recipe is a five- or six-step sequence of steps for designing functions, a.k.a. programs.

* [[Data Definition]] : A data definition describes a set of values in a standardized yet flexible way.
  It takes the form of a comment, supported by class definitions. This is step one of the design recipe.

* [[Signature]] : A signature describes each of the function's inputs and its output, using primitive names
  (e.g. str, float) and names defined by data definitions. This is part of step two of the design recipe.

* [[Purpose Statement]] : A purpose statement is a one-line description of what the function returns, and
  any effects it has. This is part of step two of the design recipe.

* [[Header]] : The first line of the function. This is step three of the design recipe.

* [[Template]] : Step four of the design recipe. The template maps the data definition onto a concrete
  piece of program code.

* [[Complete the Function]] : Okay, now you need to finish the program. This is step five of the 
  design recipe

* Test, redesign, refactor : You are not finished at the end of step five. You must now go back and
make the code better.


