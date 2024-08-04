SPVM::R Data Frame Examples.

### Create a Data Frame

Create a data frame.

```
use R::DataFrame;

my $data_frame = R::DataFrame->new;
```

### Add Columns

```
use R::OP::String as STROP;
use R::OP::Int as IOP;
use R::OP::Double as DOP;
use R::OP::Time::Pirce as TPOP;

$data_frame->set_col("Name" => STROP->c(["Mike, "Ken", "Yumi"]));
$data_frame->set_col("Age" => IOP->c([12, 20, 15]));
$data_frame->set_col("Height" => DOP->c([(double)160.7, 173.2, 153.3]));
$data_frame->set_col("Birth" => TPOP->c(["2010-10-15", "2000-07-08", "2020-02-08"]));
```

### Get Row Numbers

Get row numbers.

```
my $nrow = $data_frame->nrow;
```

### Get Column Numbers

Get column numbers.

```
my $ncol = $data_frame->ncol;
```

### Get a Column

Get a column.

```
my $name_ndarray = $data_frame->col("Name");
```

### How to Represent NA Values

If you use a value as NA, use the following representation corresponding to a type.

|Types|NA Representations|
|----|----|
|R::NDArray::Float|nan(Math->NAN)|
|R::NDArray::Double|nan(Math->NAN)|
|R::NDArray::String|undef|
|R::NDArray::StringBuffer|undef|
|R::NDArray::Time::Piece|undef|

Integer types such as R::NDArray::Int class, R::NDArray::Long class cannot represent NA data. Use R::NDArray::Double instead of these integer types.

Examples:

```
$data_frame->set_col("Name" => STROP->c(["Mike, "Ken", undef]));
$data_frame->set_col("Age" => DOP->c([(double)12, Math->NAN, 15]));
```

### Sort Rows

Sort rows.

```
# Age asc
$data_frame->sort(["Age"]);

# Age desc
$data_frame->sort(["Age desc"]);

# Age asc, Height asc
$data_frame->sort(["Age", "Height"]);

# Age asc, Height desc
$data_frame->sort(["Age", "Height desc"]);
```

## FAQ

### How to Bind Data Frame

Use `R::OP::DataFrame#cbind` method or `R::OP::DataFrame#rbind` method.
