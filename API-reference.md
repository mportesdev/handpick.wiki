pick
----

__pick(data, predicate=None, *, collections=True, dict_keys=False, strings=False, bytes_like=False)__

  Pick objects from ``data`` based on ``predicate``.

  Traverse ``data`` recursively and yield all objects for which
  ``predicate(obj)`` is True or truthy. ``data`` should be an iterable
  collection.

  ``predicate`` must be callable, must take one argument, and should
  return a Boolean value. If ``predicate`` is omitted or None, all objects
  are picked.

  By default, collections of other objects are yielded just like any
  other objects. To exclude collections, pass ``collections=False``.

  When traversing a mapping, only its values are inspected by default.
  To inspect both keys and values of mappings, pass ``dict_keys=True``.

  By default, strings are not treated as collections of other objects
  and therefore not iterated by the recursive algorithm. This can be
  changed by passing ``strings=True``. Empty strings and strings of
  length 1 are never iterated.

  By default, bytes-like sequences (bytes and bytearrays) are not
  treated as collections of other objects and therefore not iterated
  by the recursive algorithm. This can be changed by passing
  ``bytes_like=True``.

Predicate
---------

__Predicate(func=None, *, suppressed_errors=(TypeError, ValueError, LookupError, AttributeError))__

  Decorator wrapping a function in a predicate object.

  The decorated function can be combined with other predicates using
  the operators ``&`` (and) and ``|`` (or), as well as negated using the
  operator ``~`` (not).

  ``suppressed_errors`` can be used to customize which exception classes
  will be suppressed by the predicate.

  Predicate objects are intended to be used as the ``predicate``
  argument to the ``pick`` function.

is_type
-------

__is_type(type_or_types)__

  Predicate factory. Return a predicate that returns True if
  object is an instance of specified type(s).

  ``type_or_types`` must be a type or tuple of types.

no_error
--------

__no_error(func)__

  Predicate factory. Return a predicate that returns True if ``func``
  can be applied on object without an exception being raised,
  False otherwise.

values_for_key
--------------

__values_for_key(data, key)__

  Pick values associated with a specific key.

  Traverse ``data`` recursively and yield a sequence of dictionary
  values that are mapped to ``key``. ``key`` may be a list of multiple
  keys.

max_depth
---------

__max_depth(data)__

  Return maximum nested depth of ``data``.

  ``data`` should be an iterable collection. Depth is counted from zero,
  i.e. the direct elements of ``data`` are in depth 0.

