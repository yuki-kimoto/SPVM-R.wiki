SPVM::R Matrix Examples.

## Create Matrix

Create a matrix.

```
use R::OP::Double as DOP;
use R::OP::Matrix::Double as MDOP;

# 3 * 3 Matrix
my $data = [(double)1, 2, 3, 4, 5, 6, 7, 8, 9];
my $mat = MDOP->matrix($data, 3, 3);
```

The following is the same as above, but simple.

```
# 3 * 3 Matrix
my $mat = MDOP->matrix(DOP->seq(1, 9), 3, 3);
```

Output:

```
warn $mat->to_string;
```

```
     [,0] [,1] [,2]
[0]    1    4    7
[1]    2    5    8
[2]    3    6    9
```

The data order is column major.

If you want to write initial data by row major order, use `matrix_byrow`.

```
my $data = [
  (double)
  1, 2, 3
  4, 5, 6
  7, 8, 9
];
my $mat = MDOP->matrix_byrow($data, 3, 3);
```

Output:

```
warn $mat->to_string;
```

```
     [,0] [,1] [,2]
[0]    1    2    3
[1]    4    5    6
[2]    7    8    9
```

Using `seq` method.

```
my $mat = MDOP->matrix_byrow(DOP->c(1, 9), 3, 3);
```

## Get Row Number and Column Number

Get row number and column number.

```
my $mat = MDOP->matrix_byrow(DOP->c(1, 9), 3, 3);

# Row number
my $nrow = $mat->nrow;

# Column number
my $ncol = $mat->ncol;
```

## Slice Matrix

Get row and column by slicing matrix.

```
use R::OP::Int as IOP;

my $data = [
  (double)
  1, 2, 3
  4, 5, 6
  7, 8, 9
];
my $mat = MDOP->matrix_byrow($data, 3, 3);

# 1, 4, 7
my $col_vec = $mat->slice([IOP->undef, IOP->c([0])])->drop_dim;

# 1, 2, 3
my $row_vec = $mat->slice([IOP->c([0]), IOP->undef])->drop_dim;
```

## Identity Matrix

Identity matrix.

```
my $data = [
  (double)
  1, 0, 0
  0, 1, 0
  0, 0, 1
];
my $mat = MDOP->matrix_byrow($data, 3, 3);
```

The following is the same as avobe, but simple.

```
my $n = 3;
my $mat = MDOP->identity($n);
```

## Diagonal Matrix

Diagonal matrix.

```
use R::OP::Double as DOP;
use R::OP::Matrix::Double as MDOP;

my $data = [
  (double)
  1, 0, 0
  0, 2, 0
  0, 0, 3
];
my $mat = MDOP->matrix_byrow($data, 3, 3);
```

The following is the same as avobe, but simple.

```
my $mat = MDOP->diag(DOP->c([(double)1, 2, 3]));
```

## Scalar Matrix

Scalar matrix.

```
use R::OP::Double as DOP;
use R::OP::Matrix::Double as MDOP;

my $data = [
  (double)
  2, 0, 0
  0, 2, 0
  0, 0, 2
];
my $mat = MDOP->matrix_byrow($data, 3, 3);
```

The following is the same as avobe, but simple.

```
my $mat = MDOP->diag(DOP->rep(2, 3));
```

## Matrix Addition

Matrix addition.

```
use R::OP::Double as DOP;
use R::OP::Matrix::Double as MDOP;

my $mat1 = MDOP->matrix_byrow(DOP->seq(1, 9), 3, 3);

my $mat2 = MDOP->matrix_byrow(DOP->seq(-1, -9), 3, 3);

my $mat_ret = DOP->add($mat1, $mat2);
```

## Matrix Subtraction

Matrix subtraction.

```
use R::OP::Double as DOP;
use R::OP::Matrix::Double as MDOP;

my $mat1 = MDOP->matrix_byrow(DOP->seq(1, 9), 3, 3);

my $mat2 = MDOP->matrix_byrow(DOP->seq(-1, -9), 3, 3);

my $mat_ret = DOP->sub($mat1, $mat2);
```

## Matrix Multiplication

Matrix multiplication.

```
use R::OP::Double as DOP;
use R::OP::Matrix::Double as MDOP;

my $mat1 = MDOP->matrix_byrow(DOP->seq(1, 9), 3, 3);

my $mat2 = MDOP->matrix_byrow(DOP->seq(-1, -9), 3, 3);

my $mat_ret = MDOP->mul($mat1, $mat2);
```

Note `MDOP->mul`, not `DOP->mul`.

A matrix * a vector.

```
use R::OP::Double as DOP;
use R::OP::Matrix::Double as MDOP;

my $mat1 = MDOP->matrix_byrow(DOP->seq(1, 9), 3, 3);

my $vec = DOP->seq(1, 3);

my $mat_ret = MDOP->mul($mat1, $vec);
```

## Matrix Scalar Multiplication

```
use R::OP::Double as DOP;
use R::OP::Matrix::Double as MDOP;

my $mat1 = MDOP->matrix_byrow(DOP->seq(1, 9), 3, 3);

my $scalar = DOP->c((double)2);

my $mat_ret = DOP->scamul($mat1, $scalar);
```

## Matrix Scalar Division

```
use R::OP::Double as DOP;
use R::OP::Matrix::Double as MDOP;

my $mat1 = MDOP->matrix_byrow(DOP->seq(1, 9), 3, 3);

my $scalar = DOP->c((double)2);

my $mat_ret = DOP->scadiv($mat1, $scalar);
```

## Transpose Matrix

Transpose a matrix.

```
use R::OP::Double as DOP;
use R::OP::Matrix::Double as MDOP;

my $mat1 = MDOP->matrix_byrow(DOP->seq(1, 9), 3, 3);

my $mat_ret = MDOP->t($mat1);
```

## Get Trace of Matrix

Get the trace of a matrix.

```
use R::OP::Double as DOP;
use R::OP::Matrix::Double as MDOP;

my $mat1 = MDOP->matrix_byrow(DOP->seq(1, 9), 3, 3);

my $ret = DOP->sum(MDOP->slice_diag($mat1));
```

## Determinant

```
use R::OP::Double as DOP;
use R::OP::Matrix::Double as MDOP;

my $mat1 = MDOP->matrix_byrow(DOP->seq(1, 9), 3, 3);

my $ret = MDOP->det($mat1);
```

## Invertible Matrix 

Get invertible matrix.

```
use R::OP::Double as DOP;
use R::OP::Matrix::Double as MDOP;

my $mat1 = MDOP->matrix_byrow(DOP->seq(1, 9), 3, 3);

my $mat_ret = MDOP->solve($mat1);
```

## Find Eigen Values and Eigen Vectors

```
use R::OP::Double as DOP;
use R::OP::Matrix::Double as MDOP;

my $mat1 = MDOP->matrix_byrow(DOP->seq(1, 9), 3, 3);

my $mat_ret_h = MDOP->eigen($mat1);

my $eigen_vectors = $mat_ret_h->get("vectors")->get_double_complex;

my $eigen_values = $mat_ret_h->get("values")->get_double_complex;
```

## Complex Matrix

Complex Matrix.

```
use R::OP::DoubleComplex as DCOP;
use R::OP::Matrix::DoubleComplex as MDCOP;

# 1-i, 2-2i, 3-3i, ...
my $data = [
  1,-1,  2,-2,  3,-3,
  4,-4,  5,-5,  6,-6,
  7,-7,  8,-8,  9,-9
];
my $mat1 = MDCOP->matrix_byrow($data, 3, 3);

my $mat2 = MDCOP->matrix_byrow($data, 3, 3);

my $add = DCOP->add($mat1, $mat2);
```

### Complex Conjugate

Get complex conjugate.

```
use R::OP::DoubleComplex as DCOP;
use R::OP::Matrix::DoubleComplex as MDCOP;

# 1-i, 2-2i, 3-3i, ...
my $data = [
  1,-1,  2,-2,  3,-3,
  4,-4,  5,-5,  6,-6,
  7,-7,  8,-8,  9,-9
];
my $mat1 = MDCOP->matrix_byrow($data, 3, 3);

my $mat_ret = DCOP->conj($mat1);
```

### Adjugate Matrix

Get adjugate matrix.

```
use R::OP::DoubleComplex as DCOP;
use R::OP::Matrix::DoubleComplex as MDCOP;

# 1-i, 2-2i, 3-3i, ...
my $data = [
  1,-1,  2,-2,  3,-3,
  4,-4,  5,-5,  6,-6,
  7,-7,  8,-8,  9,-9
];
my $mat1 = MDCOP->matrix_byrow($data, 3, 3);

my $mat_ret = DCOP->conj(MDCOP->t($mat1));
```

## FAQ

### How to bind matrix.

Use `R::OP::Matrix#cbind` method or `R::OP::Matrix#rbind` method.

### How to check if a n-dimension array is treated as a matrix or a vector.

Use `R::NDArray#is_vector` method for a vector.

Use `R::NDArray#is_matrix` method for a matrix.

Use `R::NDArray#is_squre_matrix` method for a squre matrix.
