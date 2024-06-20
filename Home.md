Welcome to the SPVM::R wiki!

## Difference between R class in SPVM and R language

The subtraction operation in R language is `sub` method in R class in SPVM.

Character type in R language is string type in R class in SPVM.

`as_character` function in R language is `to_string` in R class in SPVM.

`as_xxx` function in R language is `to_xxx` in R class in SPVM.

`logical` type does not exists in R class in SPVM.

 `is_infinite` function in R language is `isinf` in R class in SPVM.

 `is_nan` function in R language is `isnan` in R class in SPVM.

`Conj` function in R language is `conj` in R class in SPVM.

`Re` function in R language is `re` in R class in SPVM.

`Im` function in R language is `im` in R class in SPVM.

`ceiling` function in R language is `ceil` in R class in SPVM.

Automatical type conversions are not performed in R class in SPVM.

## The Reason for Difference between R class in SPVM and R language

If C99 functions exists(`ceil`, `isinf`, `isnan`, etc), their names are used.

Lower case letters and `_` are prefered than upper case letters.

`to` is prefered than `as`.

## Cook Book

### How to append elements.

A new n-dimension array must be created because a n-dimension array is fixed-length data structure.

```
my $op = R::Operation::Double->new;

my $x = $op->c([1.0, 2.0]);

my $y = $op->c([3.0]);

my $z = $op->c(Array->merge_double($x->data, $y->data));

```

## Features SPVM::R distribution does not contains

Statistics

Charts

These may be released as CPAN modules.

R distribution itself only contains n-dimension array of integer, floating-point and complex number and their operations, and matrix operations.

