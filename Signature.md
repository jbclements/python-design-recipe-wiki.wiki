A signature describes each of the function's inputs and its output, using primitive names (e.g. str, float) and names defined by data definitions. This is part of step two of the design recipe.

The inputs are separated from each other by spaces. The inputs are separated from the output by an arrow, written `->`.

Here are some examples:

```python
# int int -> float
```

```python
# str -> int
```

If you've constructed some data definitions, you can use these in your signatures.

For instance, suppose you've defined an `IntList` and a `MaybeStr`. Then this might be
a signature:

```python
# IntList int -> MaybeStr
```

NOTE: Do not just make up new descriptive names, in the hopes of making your function
more readable.  For instance, let's say your function accepts an interest rate, represented
as a float, and returns profit, represented as a float.

You might be tempted to write your signature as 

```python
# InterestRate -> Profit
```

This is a bad idea, *unless* you decided to write separate data definitions for
`InterestRate` and `Profit`. The reason is that programmers reading your code
and using your interfaces need to know how to construct inputs to your function,
and what kinds of outputs to expect. If you use `InterestRate` in your signature,
I'm going to go looking for a data definition, to see what `InterestRate` means.

If I don't find one, I'm going to conclude that you're a ninny. Don't do this.

