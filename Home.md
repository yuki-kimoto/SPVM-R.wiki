Welcome to the SPVM::R wiki!

## Tutorial

[[SPVM::R Tutorial|SPVM::R Tutorial]]

[[SPVM::R Data Frame Examples]]

## Examples

[[SPVM::R Matrix Examples]]

[[SPVM::R Data Frame Examples]]

## Difference between SPVM::R and R language

The subtraction operation in R language is `sub` method in SPVM::R.

Character type in R language is string type in SPVM::R.

`NULL` in R language is `undef` in SPVM::R.

`as.character` function in R language is `to_string_ndarray` in SPVM::R.

`as.xxx` function in R language is `to_xxx_ndarray` in SPVM::R.

`Conj` function in R language is `conj` in SPVM::R.

`Re` function in R language is `re` in SPVM::R.

`Im` function in R language is `im` in SPVM::R.

`logical` type does not exists in SPVM::R.

Automatical type conversions are not performed in SPVM::R.

Broadcast are not performed in SPVM::R. Use `rep_length` manually.

Index starts from 0 in SPVM::R.

Minus index is not supported in SPVM::R.

Slice operation does not drop its dimension.

## The Reason for Difference between SPVM::R and R language

Lower case letters and `_` are prefered than upper case letters.

`to` is prefered than `as`.

`_` is prefered than `.`(is_xxx is prefered than is.xxx).

## Cook Book

### How to append elements.

A new n-dimension array must be created because a n-dimension array is fixed-length data structure.

```
use R::Operation::Double as DOP;

my $x = DOP->c([(double)1, 2]);

my $y = DOP->c([(double)3]);

my $z = DOP->c(Array->merge_double($x->data, $y->data));
```

## Features SPVM::R distribution does not contains

Features SPVM::R distribution does not contains are

- File IO
- Statistics features except for sum, max, min, mean.
- Charts
- apply functions
- Vector/Matrix features in R::OP::Int/R::OP::Long class.

These may be released as CPAN modules.

R distribution itself only contains n-dimension array of integer, floating-point and complex number, their operations, data frame class, data frame operations, matrix operations.

## FAQ

### How to bind Eigen C++ library to my SPVM::R::Foo module?

See the implementations of <a href="https://github.com/yuki-kimoto/SPVM-R/tree/master/lib/SPVM/R/OP/Matrix">SPVM::R::Matrix::Foo</a>.

