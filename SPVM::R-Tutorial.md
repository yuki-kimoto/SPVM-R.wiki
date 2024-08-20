### Math Examples

```
  use R::OP::Double as DOP;
  use R::OP::Matrix::Double as DMOP;
  
  # Scalar
  my $sca1 = DOP->c(3);
  
  # Vector
  my $vec1 = DOP->c([(double)1, 2]);
  my $vec2 = DOP->c([(double)3, 4]);
  
  # Addition
  my $add = DOP->add($vec1, $vec2);
  
  # Subtruction
  my $sub = DOP->sub($vec1, $vec2);
  
  # Scalar multiplication
  my $scamul = DOP->scamul($sca1, $vec1);
  
  # Innner product
  my $inner_vec1_vec2 = DOP->inner($vec1, vec2);
  
  # Absolute
  my $abs_vec1 = DOP->abs($vec1);
  my $abs_vec2 = DOP->abs($vec2);
  
  # Cosine for angle
  my $cos = DOP->div($inner_vec1_vec2, DOP->mul($abs_vec1, $abs_vec2));
  
  # Matrix and liner conversion
  my $mat1 = DMOP->matrix_by_row(
    [(double)
      1, 0,
      0, 1
    ],
    2, 2
  );
  my $ret_vec = DMOP->mul($mat1, $vec1);
```

## Matrix Examples

[[SPVM::R Matrix Examples]]

## Data Frame Examples

[[SPVM::R Data Frame Examples]]
