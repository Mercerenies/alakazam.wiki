
# Anonymous Functions

The Alakazam placeholder objects can be used with the following
operators. Aside from a few exceptions which are listed at the bottom,
either side of the placeholder operator expression can be a constant
without causing any issues.

    _1.property_name
    _1[_2]
    _1 + _2
    _1 - _2
    _1 * _2
    _1 / _2
    _1 // _2
    _1 % _2
    _1 ** _2
    _1 << _2
    _1 >> _2
    _1 & _2
    _1 ^ _2
    _1 | _2
    - _1
    + _2
    _1 == _2
    _1 != _2
    _1 < _2
    _1 <= _2
    _1 > _2
    _1 >= _2

Exceptions:

* The `_1.property_name` syntax only works if `property_name` is *not*
  a magic method name and will fail if the anonymous function is
  called with an object that lacks a `__dict__`.
* The `_1[_2]` syntax will fail if the object being subscripted is not
  an anonymous object. So `_1[some_expr]` will work but
  `some_expr[_1]` will not. In this case, explicitly wrapping the
  expression with `zz.var` will solve the problem, as in
  `zz.var(some_expr)[_1]`.
* Due to limitations in Python's overloading capabilities, the chained
  comparison operator syntax cannot be used with these placeholder
  objects. So `_1 < _2` will work but `_1 < _2 < _3` will produce a
  function that behaves in an undefined manner.

Remember, placeholder expressions are for *very short* lambdas. If
your expression is complicated enough that you have to wonder "Will
this work correctly?", it's probably complicated enough that you
should be explicitly using Python's `lambda` keyword. For instance,
`_1 + _2` is better than `lambda x, y: x + y`, but `(_1 + _2) % _3 >
_1` should probably use an explicit `lambda`, or even a named
function.
