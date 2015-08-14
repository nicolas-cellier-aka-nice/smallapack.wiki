# Introduction #

There are many possibilities available to create a `LapackMatrix`, because Smallapack is compatible with several other matrix library (Smallpack and Squeak for example).<br>
The reader shall already be aware of available matrix classes [Tutorial_MatrixClass](Tutorial_MatrixClass).<br>
<br>
<h1>Details</h1>

<b>Creating a matrix initialized with zeroes</b> (like <i>matlab</i> `zeros(m,n)`)<br>
<br>
Suppose you want to create a 3 rows by 2 columns matrices of double:

```Smalltalk
LapackDGEMatrix nrow: 3 ncol: 2.
```

A synonym compatible with Smallpack protocol is:

```Smalltalk
LapackDGEMatrix nRows: 3 nCols: 2.
```

A synonym compatible with Squeak protocol is:

```Smalltalk
LapackDGEMatrix rows: 3 columns: 2.
```

Another possibility is to specify the shape with a Point or an Array:

```Smalltalk
LapackDGEMatrix shape: 3 @ 2.
```

```Smalltalk
LapackDGEMatrix shape: #(3 2).
```

When providing a single integer, the shape will be square:

```Smalltalk
LapackDGEMatrix shape: 3.
```

Also, the message <b>#zeros:</b> is synonym of <b>#shape:</b>, and so is <b>#dimensions:</b>.

```Smalltalk
LapackDGEMatrix zeros: 3 @ 2.
```

In case of single row or column, just use one keyword:

```Smalltalk
LapackDGEMatrix nrow: 3.
```

```Smalltalk
LapackDGEMatrix ncol: 4.
```

<b>Creating a matrix filled with a unique value</b> (like <i>matlab</i> `value*ones(m,n)`)<br>
<br>
A 3 by 2 complex matrix in single precision:

```Smalltalk
LapackCGEMatrix nrow: 3 ncol: 2 withAll: 1 - 2 i.
```

Squeak matrix compatible protocol #<b>rows:columns:element:</b> is also understood.<br>
For the case of filling with 1, a message similar to <b>#shape:</b> is available:

```Smalltalk
LapackDGEMatrix ones: 3 @ 2.
```

```Smalltalk
LapackDGEMatrix ones: #(3 2).
```

```Smalltalk
LapackDGEMatrix ones: 3.
```

<b>Creating an identity matrix</b> (like <i>matlab</i> `eye(m,n)`)<br>
<br>
Two synonyms are possible:

```Smalltalk
LapackCGEMatrix eye: 3.
```

```Smalltalk
LapackCGEMatrix identity: 3.
```

Also non square shapes are possible:

```Smalltalk
LapackSGEMatrix eye: 2 @ 3.
```

```Smalltalk
LapackSGEMatrix identity: #(3 2).
```

<b>Creating a matrix from existing sequenceable collections</b><br>
<br>
It is possible to construct a matrix from a collection of collections, each representing a row or a column.

```Smalltalk
LapackDGEMatrix rows: #( (11 12 13) (21 22 23) ).
```

```Smalltalk
LapackDGEMatrix columns: #( (11 21 31) (12 22 32) ).
```

Specifying the diagonal is also possible (the matrix will be square):

```Smalltalk
LapackDGEMatrix diagonal: #( (11 22 33) ).
```

If the matrix a a single row or column, it can be specified too:

```Smalltalk
LapackDGEMatrix row: #(11 12 13).
```

```Smalltalk
LapackDGEMatrix column: #(11 21 31).
```

It is also possible to create a matrix from a collection with raw contents (data concatenated column after column - which is FORTRAN compatible column-major order):

```Smalltalk
LapackDGEMatrix fromSequence: #(11 21 31 12 22 32) nrow: 3 ncol: 2.
```

<b>Creating a matrix with a generator block</b><br>
<br>
The block is taking two parameters,the row number and column number:

```Smalltalk
LapackDGEMatrix rows: 3 columns: 2 tabulate: [:i :j | i*10+j ].
```

<b>Creating a matrix with a pseudo random number generator</b><br>
<br>
The generator is the one of LAPACK xLARNV and two distributions are available, a normal (mean zero, variance 1) and a uniform (between 0 and 1) distributions. Like <b>#shape:</b>, the messages take a shape parameter:

```Smalltalk
LapackDGEMatrix randNormal: 3 @ 2.
```

```Smalltalk
LapackDGEMatrix randUniform: #(3 2).
```

It is possible to control the seed of the PRNG with an Array of four integers, but <b>BEWARE</b> the seed array is MODIFIED and will contain the next seed when the message returns.

```Smalltalk
LapackCGEMatrix randUniform: #(3 2) withSeed: (Array with: 3 with: 5 with: 7 with: 11).
```

Note that for a complex matrix as above both real and imaginary part are drawn.

<b>Creating a matrix by converting, transforming, extracting another matrix</b><br>
<br>
See [Tutorial_MatrixConverting](Tutorial_MatrixConverting)
