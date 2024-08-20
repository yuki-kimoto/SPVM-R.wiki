## Create a N-Dimensional Array

Create n-dimensional arrays.

### int type

Create n-dimensional arrays of int type.

```
use R::OP::Int as IOP;

# Scalar
my $ndarray = IOP->c(1));

# Vector
my $ndarray = IOP->c([1, 2]);

# Matrix(2 row, 3 column)
my $ndarray = IOP->c([1, 2, 3, 4], [2, 3]);
```

### double type

Create n-dimensional arrays of double type.

```
use R::OP::Double as DOP;

# Scalar
my $ndarray = DOP->c((double)1));

# Vector
my $ndarray = DOP->c([(double)1, 2]);

# Matrix(2 row, 3 column)
my $ndarray = DOP->c([(double)1, 2, 3, 4], [2, 3]);
```


## Examples

### Math Examples

[[SPVM::R Math Examples]]

### Matrix Examples

[[SPVM::R Matrix Examples]]

### Data Frame Examples

[[SPVM::R Data Frame Examples]]
