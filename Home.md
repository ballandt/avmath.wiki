![avmath](https://github.com/ballandt/avmath/blob/master/docs/avmath.svg)

---
Avmath is a Python module for mathematical purposes. It contains functionalities
for simple mathematical usage as sine or logarithm functions and submodules for
more advanced applied math in the topics of analysis and linear algebra.

The module uses a mathematical syntax. The classes and functions are named
in a mathematical manner and the class operations enable a mathematical
workflow. Its issue is to calculate as accurate as possible and not firstly
the aspect of time.

[Learn how to use avmath](Getting-started)

---
# Version history

Avmath 3 introduced the possibility to accurately calculate objects
inlinear algebra using fractions. Many obsolete parts were deleted.
Many bugs of version 2 were closed and new features implemented.

Avmath 2 ended the former dependency to the math module. All mathematical
problems are now solved independently. There have been changes in function
names and parameters because of necessary syntax changes and corrections in
names. Also, the implementation of functions was done.
The Taylor-functions sometimes lack of speed andaccuracy. Many functions and
methods had visible and invisible bugs.

Avmath 1 was the first GitHub version of avmath. It had the basic functionalities
of the later avmath, but especially advanced matrix and function features were missing.

Even though avmath 1 was the first version on GitHub, there existed older
versions of avmath - or former: evmath. The last version of evmath can be
found on PyPi too. Yet there was no documentation of changes.

The first drafts of avmath are dated on the 22nd of March 2021.

---
## Features

* [Basic features](Avmath-root)
  * __fractions__
    * Basic operations
    * reducing
  * __primes__
    * detection of primes
    * primes < 100
  * __trigonometry__
    * trigonometrical functions (sine, cosine, tangent)
    * inverse trigonometrical functions (arc sine, arc cosine, arc tangent)
    * hyperbolic functions (hyperbolic sine, hyp. cosine, hyp. tangent)
    * inverted hyperbolic functions (inverse hyp. sine, inv. hyp. cosine, inv. hyp. tangent)
  * __faculties__
    * simple and double faculties
  * __constants__
    * pi
    * e
    * phi
    * gamma

* [Linear algebra](algebra)
  * __tuples__
    * Basic iterable operations
    * basic mathematical operations
    * parent class for vector and matrix
  * __vectors__
    * basic operations
    * vector product, spat product
    * angle between vectors
  * __matrices__
    * matrix visual representation
    * basic operations
    * determinant
    * transposed matrix
    * cofactor matrix
    * adjunct of matrix
    * inverse matrix
    * row echelon form, reduced row echelon form
    * rank of a matrix
  * __point structures__
    * circumference
    * area
  * __systems of linear equations__

* [Analysis](analysis)
  * __functions__
    * usual input possibility
    * basic calculations
    * maxima / minima
    * roots
    * numerical first and second differentiation
    * numerical integral
    * tangent and normal functions

# Developments

The following developments are planned to improve avmath:

* Calculations of eigenvectors and eigenvalues
* Improvment on transparency of the code
* Consistent type hints
* Own types for special mathematical objects as roots

See [Development plans](Developments)
