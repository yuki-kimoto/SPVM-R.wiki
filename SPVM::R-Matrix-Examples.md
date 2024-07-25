SPVM::R Matrix Examples.

## Identity Matrix

Identity matrix.

```
use R::OP::Matrix::Double as MDOP;

my $data = [
  (double)
  1, 0
  0, 1
];
my $mat = MDOP->matrix_byrow($data, 2, 2);
```

The following is the same as avobe, but simple.

```
my $n = 2;
my $mat = MDOP->identity($n);
```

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