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

# Conditional Macros

VarClang does not keep track of the context in which a macro is defined. Furthermore, when a macro is expanded, the expanded tokens are assigned *only* the presence condition of the expansion site. Ideally, the presence condition of the macro definition should be combined in a conjuction with the presence condition of the expansion site. We should also eventually be able to handle multiple definitions of the same macro name by expanding the macro multiple times and assigning the expanded tokens the correct presence conditions.

To fully implement conditional macros, the macro table will have to be modified to work as decribed in [this](http://www.cs.cmu.edu/~ckaestne/pdf/vamos11.pdf) paper.

Conditional macros are also likely to introduce undisciplined annotations.

See issues #48 and #55 for more information.

# Implement More Analyses

Currently, 2 analyses are implemented: a check for repeated declarations and a check for missing declarations.

Some form of type checking should eventually be implemented. This could be done by creating a new `Type` class which represents all the different types that a variable has been declared as.
