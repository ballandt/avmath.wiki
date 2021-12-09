![avmath](https://github.com/ballandt/avmath/blob/master/docs/avmath.svg)

---
Avmath is a library project that uses python algorithms to numerically solve
math problems. Its interface is based on mathematical habits of
writing. It particularly concentrates on the concepts of linear algebra
and analysis, but also generates its own functions based on Taylor-series.

The module tries always to use the most math-like
syntax possible. Therefore, the function names
are influenced by the mathematical manners of writing.
Also, the methods of the mathematical objects,
especially mathematical operations are oriented on
the most common mathematical usage of the operation.

---
# Version history

Avmath 3 introduced the possibility to accurately
calculate linear algebra using fractions. The
numerical methods of the analysis part are improved
as possible. Yet some calculations need a large
time and are not very accurate.

Avmath 2 ended the former dependency to the math module. All mathematical
problems are now solved independently. There have been changes in function
names and parameters because of necessary syntax changes. Also, a function
implementation was made. The Taylor-functions sometimes lack of speed and
accuracy.

Avmath 1 was the first GitHub version of avmath. It had the basic functionalities
of the later avmath, but especially advanced matrix and function features were missing.
It existed releases 1.0.0; 1.1.0 and 1.2.0; but due to an mishap, they were deleted. These
releases can yet be found on PyPi.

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

# Developments

The following developments are planned to improve avmath:

* Improvements of extrema finders of analysis for smaller calculation times (v3.1.0)
* Calculations of eigenvectors and eigenvalues (v3.2.0)
* Improvment on transparency of the code
* Exclusion of the documentation from the code (v3.1.0)
* Consistent type hints
* Own types for special mathematical objects as roots (v3.2.0 / v3.3.0)
