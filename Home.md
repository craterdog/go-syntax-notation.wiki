[<img src="https://craterdog.com/images/CraterDog.png" width="30%">](https://craterdog.com)

### Overview
When defining a new programming language a developer often uses a formal
meta-language that captures the rules for writing code using the new programming
language.  Traditionally, this formal meta-language has been something like
[Extended Backus-Naur Form (EBNF)](https://en.wikipedia.org/wiki/Extended_Backus%E2%80%93Naur_form)
for the grammatical rule definitions and
[Regular Expressions Patterns (regex)](https://en.wikipedia.org/wiki/Regular_expression)
for the primitive token definitions.

This `github` project combines simplified versions of these two representations
into the _Crater Dog Syntax Notation™_ (CDSN) along with Go classes that can be
used to parse, validate and reformat language grammars defined using CDSN.  CDSN
itself is defined using CDSN like the famous M.C. Escher drawing of two hands.

<img src="https://raw.githubusercontent.com/wiki/craterdog/go-syntax-notation/docs/images/TwoHands.jpg" width="60%"><p>

A more typical language syntax consists of a set of _rule definitions_, _regular
expressions_, and _fragment expressions_ captured in a `syntax.cdsn` file as
demonstrated
[here](https://github.com/bali-nebula/go-document-notation/blob/main/v3/syntax.cdsn).

The following diagram demonstrates how the key components of this project
interact to parse, validate and format a language syntax captured in a
`syntax.cdsn` file:

![Syntax Reformatting](https://raw.githubusercontent.com/wiki/craterdog/go-syntax-notation/docs/images/SyntaxReformatting.jpg)

### Rule Definitions
Rule definitions are used by a
[parser](https://en.wikipedia.org/wiki/Parsing#Parser)
when parsing a stream of tokens—each associated with a particular regular
expression pattern.  Each rule name begins with an _uppercase_ letter with
`CamelCase` for the remaining letters.  The rule definition itself may specify
the names of specific regular expression patterns or of other rules.  The
matching of rules by the parser is done in the order the rules are listed in the
CDSN syntax file (typically `syntax.cdsn`).

Each rule definitions must be either a single (inline) definition or a multiline
(multiple choice) definition where each choice references a single rule name,
expression name, or literal string.  For example:
```
$Collection: "[" Item* "]"  ! An inline definition.

$Item:
    Association  ! The first choice rule.
    Value  ! The second choice rule.
    Keyword  ! The third choice rule.

$Association: symbol ":" Value  ! Another inline definition.

$Value:
    number  ! The first choice expression.
    symbol  ! The second choice expression.
    string  ! The third choice expression.

$Keyword:
    "true"  ! The first choice literal string.
    "false"  ! The second choice literal string.

```
Notes may be appended to any inline rule definition or any multiline choice
by prefixing the note with a "! " string.

⚠️  A multiline rule definition cannot _mix_ rule names, expression names, and
literal strings in its choice list.

An inline rule definition may be directly or indirectly recursive as long as the
recursion is not "left-recursive" for example:
```
$Expression: Number "+" Expression  ! This is right recursive - OK.

$Expression: Expression "+" Number  ! This is left recursive - BAD.
```

The stream of tokens that are processed by the parser will generally contain
both _space_ and _newline_ tokens.  By default, these are ignored by the parser.
Sometimes, however, it may be useful to allow newline tokens in a language
grammar, but this must be done **very** carefully.  Each newline specified in a
grammar rule definition must follow a delimiter token in the token stream.

⚠️  This approach is useful for dealing with languages like Go that are not
completely "context-free" and require a newline separating two parts of certain
rules.  The [Go Class Model Notation](https://github.com/craterdog/go-class-model/blob/main/v8/syntax.cdsn)
link listed in the side bar in the upper right corner [↗️](Home) of this page
demonstrates this.

Each term within an inline rule definition can be constrained by one of the
following cardinalities:
 * `term{M}` - Exactly M instances of the specified term.
 * `term{M..N}` - M to N instances of the specified term.
 * `term{M..}` - M or more instances of the specified term.
 * `term*` - Zero or more instances of the specified term.
 * `term+` - One or more instances of the specified term.
 * `term?` - An optional term.

⚠️  Unlike some language specification notations, the terms in an inline rule
definition cannot be grouped within parentheses.  Instead the grouping must
be factored out as another inline rule and referenced as such.  For example:
```
$Catalog: "[" (symbol ":" Value)+ "]"  ! This is NOT allowed.

$Catalog: "[" Association+ "]"  ! This IS allowed.

$Association: symbol ":" Value  ! This rule has been factored out.
```
The approach makes the language specification easier to read, and the parser
implementation for it simpler and faster.

### Regular Expressions
Regular expressions are used by a
[scanner](https://en.wikipedia.org/wiki/Lexical_analysis)—that scans the source
text—to generate a stream of tokens which are then processed by the parser. Each
regular expression name begins with a _lowercase_ letter with `camelCase` for
the remaining letters.  The syntax used by CDSN for specifying regular
expression patterns is a greatly simplified version of the commonly used
definition stated
[here](https://en.wikipedia.org/wiki/Regular_expression).

Here are some typical examples:
```
$angle: '~' ('0' | AMPLITUDE)

$quote: '"' CHARACTER* '"'

$note: "! " ~[CONTROL]*

```
⚠️  Notice that unlike a rule definition, a regular expression pattern may
contain parentheses denoting precedence and a "|" character for separating
alternatives.  A tilda in front of square brackets denotes any characters
*except* those defined within the brackets:
```
    ~['a'..'z' '0'..'9'] instead of the traditional [^a-z0-9]
```
This representation is more intuitive and easier to read than the traditional
notation.

A regular expression pattern cannot specify the name of a rule within its
pattern—but may specify the names of other regular expressions, quoted text
strings or glyph characters.  An expression may also contain any of the
_intrinsic_ character types:
 * `ANY` - Any language specific character.
 * `CONTROL` - Any environment specific (non-printable) control character.
 * `DIGIT` - Any language specific digit.
 * `EOL` - The environment specific end-of-line character.
 * `LOWER` - Any language specific lowercase character.
 * `UPPER` - Any language specific uppercase character.

Each intrinsic character type name is all capital letters.

Regular expression patterns cannot be recursive.  The scanning of a pattern is
_greedy_ and will match as many repeated token types as possible, unless the
pattern contains the `ANY` intrinsic character type in which it matches the
shortest possible match.  Spaces within a regular expression pattern are
considered part of the regular expression and are _not_ ignored.

Square brackets are used to enclose a _filtered_ set of allowed characters or
ranges of characters.  A "~" prefix may be prepended to a filtered set stating
that those characters should instead be excluded rather than included in the
pattern.

### Fragment Expressions
Often the same fragment of a regular expression is used in multiple regular
expressions.  When this happens it is better to separate out the fragment
expression into its own definition.  Each fragment expression name is all
_uppercase_ letters, just like the names of intrinsic expressions.  And like the
intrinsic expressions they cannot be used in rule definitions, only in other
expression definitions.

Here is a quick example showing an expression and its fragments and intrinsics:
```
$character: ESCAPE | ~['"' CONTROL]

$BASE16: ['0'..'9' 'a'..'f']

$ESCAPE: '\' (UNICODE | ['a' 'b' 'f' 'n' 'r' 't' 'v' '"' '\'])

$UNICODE: ('x' BASE16{2}) | ('u' BASE16{4}) | ('U' BASE16{8})

```
In this example, `CONTROL` is an intrinsic character type and the rest of the
all uppercase names are for fragment expressions.

⚠️  Note that regular expressions and fragment expressions are actually defined
in separate sections of the `syntax.cdsn` file, but shown together in the
example to make it easier to follow.

### Getting Started
Before you can take advantage of any automatic code generation you will need to
define a `syntax.cdsn` file containing the syntax definition for your language.
To view examples of formal language grammars defined using CDSN—including CDSN
itself—click on links listed in the side bar in the upper right corner [↗️](Home)
of this page.

Once you have defined your syntax definition in a `syntax.cdsn` file, you can
generate an entire working Go project using the `go-development-tools`
command-line programs defined
[here](https://github.com/craterdog/go-development-tools/wiki).
This project can be used to parse, validate and reformat the `syntax.cdsn` file.

### Under the Covers
The package structure for this `github` project is as follows:

![Package Structure](https://raw.githubusercontent.com/wiki/craterdog/go-syntax-notation/docs/images/PackageModel.jpg)

The class model for the `grammar` package is:

![Grammar Package](https://raw.githubusercontent.com/wiki/craterdog/go-syntax-notation/docs/images/GrammarClassModel.jpg)

And the default constructors and global functions for the `module` package are:

![Module Package](https://raw.githubusercontent.com/wiki/craterdog/go-syntax-notation/docs/images/ModuleClassModel.jpg)

