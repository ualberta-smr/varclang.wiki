This page highlights the main modifications that have been made to the clang codebase to support variability-aware analysis. It will not go line-by-line through every little change that has been made as the git history is available.

This is organized by clang library. See [clang documentation](https://clang.llvm.org/docs/InternalsManual.html) for information on how the clang codebase is organized into libraries.

# Basic

This is where we have put the new `PresenceCondition` class. This class basically holds Boolean expressions in a tree-like structure. `PresenceCondition` is an abstract base class that is extended by classes for literals, True, NOT, OR, and AND. The `PresenceCondition` class contains methods which use the results of a SAT solver. We have used cryptominisat5 as it has a simple C++ interface. The purpose of the `solve_map` member is to cache the results of SAT solving so we can eliminate some unnecessary calls to the SAT solver.

`PresenceCondition`s are used in a lot of places. They are assigned to tokens in the lexing/preprocessing phase and also to declarations after they have been parsed. They are also used in the Sema class when analysis in done.

See the following files:
* `include/clang/Basic/Conditional.h`
* `lib/Basic/Conditional.cpp`

# Lex

In clang, the `Preprocessor` class and the various lexer classes are part of the Lex library. The preprocessor and lexer are closely intertwined. The `Preprocessor` controls multiple different types of lexers. Most of the modifications are done in the preprocessor class as the is cleaner than modifying multiple different lexer classes.

## `Token` Class

We added the field `Variability::PresenceCondition* condition` to the token class. This lets us "tag" each token with its presence condition.

## `Preprocessor` Class

### Assigning Presence Conditions to Tokens

The `Preprocessor` class is responsible for assigning presence conditions to Tokens. This is done in the method `Preprocessor::Lex` by the calls to `AssignConditional(Result)` in the `switch(CurLexerKind)` statement. `Preprocessor::AssignConditional` is a new helper method that we created which sets the `condition` field of a token. It uses another helper method (which we also created) called `Preprocessor::ComputeConditional` which computes the current presence condition that should be assigned to the current token.

### VariabilityStack

We added a new member to the `Preprocessor` class. This new member `std::vector<VariabilityLocation> VariabilityStack;`, keeps track of the current level of nested `#if`/`#ifdef`s used in variability-aware analysis. The `PreprocessorLexer` class already has a stack to keep track of the level of nested `#if`/`#ifdef` directives, however this stack keeps track of *every* `#if` or `#ifdef` that gets entered. When assigning presence conditions to tokens we are only interested in `#if`/`#ifdef`s that are relevant to our analysis. For example, an `#if 1` block is not affected by macro definitions. Entries get pushed to `VariabilityStack` *only* if the `#if`/`#ifdef` is relevant for variabilty-aware analysis. Each entry in `VariabilityStack` is a `VariabilityLocation` struct which records the location of the `#if`/`#ifdef`, the presence condition represented by that `#if`/`#ifdef`. This struct also which has a flag `bool isDef` which indicates whether or not we should negate its presence condition. This allows us to easily handle `#else` directives by flipping the value of this flag.

The method `Preprocessor::ComputeConditional` simply takes the conjuction of all the presence conditions on `VariabilityStack` in order to compute the overall current presence condition.

### Handling Directives

The `Preprocessor` is also responsible for handling `#if` and `#ifdef`/`#ifndef` directives. This is done in the methods `Preprocessor::HandleIfDirective`, `Preprocessor::HandleIfdefDirective`, `Preprocessor::HandleElseDirective`, and `Preprocessor::HandleEndifDirective`.

#### `Preprocessor::HandleIfdefDirective`

This handles both `#ifdef` and `#ifndef` directives. Normally, this method just checks to see if a macro is defined and either skips or continues lexing the block. We have modified it so that before either continuing or skipping the block, it checks to see if the macro name was in the config file. If the macro name was in the config file, we push an entry to `VariabilityStack` and don't skip the block.

Note that we don't consider `#ifdef`s for analysis if they contain macro names that are not in the config file. These `#ifdef`s are handled normally by clang (either skipping or continuing in the block). When we implement conditional macros, we should attempt to "normalize" every macro name so that it is written in terms of macros that *are* in the config file. See the Limitations page in this wiki as well as issue #55.

#### `Preprocessor::HandleIfDirective`

This method was modified in a similar way to `HandleIfdefDirective` in the sense that we first determine if the `#if` directive is relevant for variability-aware analysis and if so, we push an entry to `VariabilityStack`. However, `#if` directives are slightly more complicated as they could involve more complicated expressions such as `#if defined(A) && !defined(B)`.

A new helper method `Preprocessor::TryParsePresenceCondition` was created which attempts to parse the expression after `#if` and returns a `PresenceCondition` pointer. If `TryParsePresenceCondition` fails, it returns `nullptr`. On success, it returns a non-null pointer. Currently it is only able to parse very simple expressions (see Limitations page). This method will return null when there are non-Boolean expressions (e.g. `#if 1 > 0`) so that we don't attempt to perform variability-aware analysis on these.

We have modified the method `HandleIfDirective` to call `TryParsePresenceCondition` at the beginning. If `TryParsePresenceConditions` fails and returns null, we backtrack and evaluate the conditional expression the normal way that clang would. If it was successful, we push an entry to `VariabilityStack`.

An important detail is that we save the preprocessor's `CachedTokens` vector at the beginning of this method and restore it at the end. This is because backtracking uses this `CachedTokens` vector. This was causing bugs where caching here was interfering with caching elsewhere. See issue #44 for a longer explanation.

#### `Preprocessor::HandleElseDirective`

This method is normally only called when an `#if`/`#ifdef` is *not* skipped, therefore it assumes that it has to skip the rest of the block from the `#else` to the `#endif`. Instead, we check to see if the corresponding `#if`/`#ifdef` was used for variability-aware analysis. This is done by the new helper method `Preprocessor::isVariabilityIfLoc`. If it was, we flip the `isDef` field of the top entry in `VariabilityStack`. This effectively negates the presence condition of the top entry on `VariabilityStack`.

#### `Preprocessor::HandleEndifDirective`

Similar to `HandleElseDirective`, we first call `isVariabilityIfLoc` to check if the corresponding `#if`/`#ifdef` location was used for variability-aware analysis. If so, we pop from `VariabilityStack`.

### Macro Expansion

When a macro definition such as `#define MY_MACRO 1 + 1` is processed by clang, the tokens in the replacement list (in this example, `1 + 1`) are lexed and stored. If the macro is seen later, the preprocessor can simply insert the already-lexed tokens into the token stream. The tricky thing about this is that tokens are assigned the presence condition of their definition location which might be different than that of the expansion location.

As a temporary fix, we have made clang re-assign the presence condition for macro expansion tokens to be *only* the presence condition of the expansion site. we have left issue #48 open because the current fix is only a temporary workaround.

See pull request #50 for how we re-assigned the presence condition of macro expansion tokens.

## `Lexer` Class

After a relevant `#if` or an `#ifdef` is encountered, a split token is inserted. This makes it easier for the parser to see where it needs to perform its backtracking routine.

See `lib/Lex/Lexer.cpp` under the `HandleDirective` label.

## Split Token

We created a new kind of token called "split". See `include/clang/Basic/TokenKinds.def` for the line `TOK(split)`.

# Parse

## New Stmt and Decl classes

Clang's AST is comprised of Stmts and Decls. We created a new Stmt class and a new Decl class called a `VariantStmt` and `VariantDecl` respectively.

Note that the `VariantDecl` class is not currently being utilized. A `VariantDecl` is created in the method `LookupResult::TryAndResolveContextualAmbiguity` but not actually returned.

A `VariantStmt`, on the other hand, is used to represent an `#ifdef` (and potentially and `#else` clause) inside a function body. For example, for the following program:

```cpp
void foo() {
  #ifdef A
  int i = 0;
  #else
  int i = 1
  #endif
}
```

The parser will create a `VariantStmt` in the AST with one branch containing `int i = 0;` and the other branch containing `int i = 1;`. Note that this is only done for statments/declarations that occur in function bodies. For external declarations (declarations that occur outside of function bodies), we don't create `VariantStmt`s, we simple parse every declaration and assign it the correct presence condition. Try running VarClang with the `-Xclang -ast-print` option to see the difference between how ifdefs are parsed inside a function body vs outside.

TODO: why aren't we using `VariantDecl` (other than we don't need it)?

TODO: document creating new Stmt and Decl

## Consuming, Skipping, or Splitting

When the Parser is about to consume the next token it has 3 choices:
1. Consume the token normally.
2. Skip the token.
3. Begin a split at that token. I.e. that token was at the beginning of an #ifdef and we will need to backtrack and re-parse from this point.

The method `Parser::SplitOrConsume` is used to decide which of these 3 options to take.

If the token is a split, and the presence condition of the split token indicates that a split is necessary, this method will set a backtrack position at that location. We don't set a backtrack position at every split token. For example if there are 2 #ifdefs with equivalent conditions right next to each other, they are treated as one. This solved some weird issues where the parser wouldn't "join" after passing the #endif (see issue #14).

If the presence condition of the token indicates that it should be skipped by the parser (because the current parser condition is not responsible for it) then we lex the next token until a token that should not be skipped is encountered.

Otherswise, the token is consumed normally.

## Parsing Stmts in a Function Body

* Clang already supported backtracking
* Define splitting/joining

## Parsing Decls

* This applies to decls inside and outside a function body
* Added condition field to Decl class
* Consume split and set scope
  * This had to be done in multiple clang methods

# Sema

TODO
