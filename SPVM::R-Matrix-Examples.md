SPVM::R Matrix Examples.

## Identity matrix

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

```
my $n = 3;
my $mat = MDOP->identity($n);
```

