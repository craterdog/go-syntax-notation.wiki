<img src="https://craterdog.com/images/CraterDog.png" width="50%">

### Overview
When defining a programming language a developer often uses a formal
meta-language that captures the rules for writing code using the programming
language.  Traditionally, this formal meta-language has been something like
[Extended Backus-Naur Form (EBNF)](https://en.wikipedia.org/wiki/Extended_Backus%E2%80%93Naur_form)
for the grammatical rule definitions and
[Regular Expressions Patterns (regex)](https://en.wikipedia.org/wiki/Regular_expression)
for the primitive token definitions.

This `github` project combines these two representations into the Crater Dog
Syntax Notation™ (CDSN) along with classes that can be used to parse, validate
and format language grammars defined using CDSN.  CDSN is itself defined using
CDSN like the famous M.C. Escher drawing of two hands.

<img src="https://raw.githubusercontent.com/wiki/craterdog/go-syntax-notation/docs/images/TwoHands.jpg" width="60%">

A full language syntax consists of a set of _rule definitions_ and _regular
expression patterns_.

### Rule Definitions
Rule definitions are used by a parser when parsing a stream of tokens—each
associated with a regular expression pattern.  A rule name begins with an
_uppercase_ letter.  The rule definition itself may specify the names of regular
expression patterns or other rules and are matched by the parser in the order
listed in the CDSN syntax file.

A rule definition may also be directly or indirectly recursive.  The sequence of
terms within in a rule definition may be separated by spaces which are ignored
by the parser.  Newlines are also ignored unless explicitly specified as terms
in one or more of the rule definitions—which is rarely required.

Most terms—within a rule definition—can be constrained by one of the following
cardinalities:
 * `term{M}` - Exactly M instances of the specified term.
 * `term{M..N}` - M to N instances of the specified term.
 * `term{M..}` - M or more instances of the specified term.
 * `term*` - Zero or more instances of the specified term.
 * `term+` - One or more instances of the specified term.
 * `term?` - An optional term.

### Expression Patterns
Regular expression patterns are used by a scanner to generate the stream of
tokens—matching the patterns—which are then processed by a parser.  Each regular
expression name begins with a _lowercase_ letter.

Unlike rule definitions, a regular expression pattern cannot specify the name of
a rule within its pattern—but may specify the name of another regular expression.

Regular expression patterns cannot be recursive, and the scanning of patterns
is greedy and will match as many repeated token types as possible, unless the
pattern contains the `ANY` intrinsic character.  Any spaces within a regular
expression pattern are considered part of the regular expression and are _not_
ignored.

The following _intrinsic_ character types may be used within regular expression
pattern declarations:
 * `ANY` - Any language specific character.
 * `LOWER` - Any language specific lowercase character.
 * `UPPER` - Any language specific uppercase character.
 * `DIGIT` - Any language specific digit.
 * `CONTROL` - Any environment specific (non-printable) control character.
 * `EOL` - The environment specific end-of-line character.

The excluded "~" prefix within a regular expression pattern may only be
prepended to a _filtered_ set of allowed characters.

### Getting Started
Once you have defined your language using CDSN, this `github` project can be
used to parse, validate and format your language syntax defined in a
`Syntax.cdsn` file located in the root directory.
```go
import (
	syn "github.com/craterdog/go-syntax-notation/v5"
	osx "os"
)

// Read in the language syntax.
var syntaxFile = "./Syntax.cdsn"
var bytes, err = osx.ReadFile(syntaxFile)
if err != nil {
	panic(err)
}
var source = string(bytes)

// Parse the language syntax into its abstract syntax tree (AST).
var syntax = syn.ParseSource(source)

// Validate the syntax tree.
syn.ValidateSyntax(syntax)

// Format the syntax tree.
source = syn.FormatSyntax(syntax)

// Write back out the canonically formatted syntax.
bytes = []byte(source)
err = osx.WriteFile(syntaxFile, bytes, 0644)
if err != nil {
	panic(err)
}
```

To view examples of formal language grammars defined using CDSN—including CDSN
itself—click on links listed in the side bar in the upper right corner [↗️](Home)
of this page.

### Under the Covers
The package structure for this `github` project is as follows:
![Package Structure](https://raw.githubusercontent.com/wiki/craterdog/go-syntax-notation/docs/images/Packages.jpg)

The class model for the `grammar` package is:
![Grammar Package](https://raw.githubusercontent.com/wiki/craterdog/go-syntax-notation/docs/images/Grammar.jpg)

And the universal constructors and global functions for the `module` package are:
![Module Package](https://raw.githubusercontent.com/wiki/craterdog/go-syntax-notation/docs/images/Module.jpg)

