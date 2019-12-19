Here are some known limitations of VarClang as well as areas which could be improved. Also see the "Issues" section on GitHub.

# Undisciplined Annotations

VarClang cannot handle undisciplined annotations. That is, `#if` or `#ifdef` directives that occur in the middle of a statement.

For example:

```cpp
int i =
#ifdef A
0
#else
1
#endif
;
```

Handling undisciplined annotations will likely involve handling split tokens in more places in the Parser.

# More Complicated `#if` Expressions

VarClang currently supports the following syntaxes:

```cpp
#ifdef A

#ifndef A

#if defined A

#if !defined A

#if defined(A)

#if !defined(A)
```

If it sees a more complicated expression, such as one involving `&&` or `||`, the method `Preprocessor::TryParsePresenceCondition` will return `nullptr` and the `#if` directive will be evaluated the way that clang normally does.

`TryParsePresenceCondition` needs to be updated so that it can parse more complicated (but still Boolean) expressions such as `#if defined(A) && !defined(B)` and not return `nullptr`.

# `#elif` Directives

Analysis of `#elif` directives has not been implemented. TypeChef implements this by encoding `#elif`s as nested `#if`s.

# Implement More Analyses

Currently, 2 analyses are implemented: a check for repeated declarations and a check for missing declarations.

Some form of type checking should eventually be implemented. This could be done by creating a new `Type` class which represents all the different types that a variable has been declared as.
