# Expression

The base class of all the objects in the tree returned by the parser. It implements the methods that are common to all expressions.


### Attributes

Each Expression object has the following attributes:

  * **type**: a symbol, denoting the expression type, such as :group, :quantifier

  * **token**: a symbol, for the object's token, or opening token (in the case of
    groups and sets)

  * **text**: a string, the text of the expression. For nesting expressions, this attribute only contains the opening text of the expressions, such as `(` or `[`. To get the full text in such cases use the to_s method.

  * **ts**: an integer, the start offset of the expressions within the root expression.

  * **quantifier**: an instance of Expression::Quantifier that holds the details
    of repetition. Has a nil value if the expression is not quantified.

  * **options**: a hash, holds the keys :i, :m, and :x with a boolean value that
    indicates if the expression has a given option. In Ruby 2.0 and later syntax,
    this also includes the :d, :a, and :u keys.


### Methods

Every Expression object also has the following methods:

  * **to_s**: returns the string representation of the expression.

  * **quantified?**: return true if the expression was followed by a quantifier.

  * **quantity**: returns an array of the expression's min and max repetitions.

  * **greedy?**: returns true if the expression's quantifier is greedy.

  * **reluctant?**: returns true if the expression's quantifier is reluctant. _(aliased as lazy?)_

  * **terminal?**: returns false if the expression has subexpressions (i.e. is a Subexpression)

  * **possessive?**: returns true if the expression's quantifier is possessive.

  * **multiline?**: returns true if the expression has the `m` option _(aliased as m?)_

  * **case_insensitive?**: returns true if the expression has the `i` option _(aliased as ignore_case? and i?)_

  * **free_spacing?**: returns true if the expression has the `x` option _(aliased as extended? and x?)_

  * **type?**: tests if the expression is of the given type. Accepts a symbol or an array.

  * **is?**: tests if the expression is of a given token, and optionally, a type.

  * **one_of?**: tests if the expression is one of one or more types or tokens.

  * **strfregexp**: like strftime, but for regexp. _(aliased as strfre)_


On Ruby 2.0 and later:

  * **default_classes?**: returns true if the expression has the `d` option _(aliased as d?)_

  * **ascii_classes?**: returns true if the expression has the `a` option _(aliased as a?)_

  * **unicode_classes?**: returns true if the expression has the `u` option _(aliased as u?)_


## Subexpression

The **Subexpression** class is the base class for expressions that can contain
one or more expressions, like groups.


### Attributes
In addition to the attributes defined in Expression, Subexpression
objects also have the following:

  * **expressions**: an array, holds the sub-expressions for the expression if it
    is a group or alternation expression. Empty if the expression doesn't have
    sub-expressions.

### Methods
And they have have the following extra methods:

  * **<<**: adds sub-expresions to the expression.

  * **[]**: access sub-expressions by index.

  * **each**: iterates over the sub-expressions, if any.

  * **first**, **last**: return the first/last expressions of the subexpression.

  * **length**: returns the number of subexpressions in the expression.

  * **empty?**: return true if the subexpression does not have any subexpressions.

  * **each_expression**: iterates the expression tree as an array.

  * **map**: based on each_expression, returns an array with the results of calling the given block on each expression.

  * **traverse**: traverses the expression tree, depth first.
    _(aliased as walk)_


## Root Expression
The root expression is the special object returned by the parser. It represents the tree of the whole expression.

Root is a subclass of Subexpression and has all of its attributes and methods. The only exception being that root expressions have a `nil` value for their level.


## Sequence Expressions
A special subclass of Subexpression is the Expression::Sequence. It is used to hold the expressions of a branch within an Expression::Alternation expression. For example, the expression 'b[ai]t|h[ai]t|p[ai]t' would result in an Alternation object with 3 sequences, one for each possible alternative, each of which contains 3 expression objects.

The Sequence object is also used to hold the branches of conditional expressions in Ruby 2.0 and later.


***


#### Notes

  * Free spacing expressions that place whitespace or comments between quantifiers
    and their targets return equivalent source from #to_s, as apposed to identical
    source. Equivalent here means that the two sources will match the same text, but
    will not return true if compared as Regexp objects or as strings.
