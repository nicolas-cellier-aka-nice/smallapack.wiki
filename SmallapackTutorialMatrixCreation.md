# Introduction #

There are many possibilities available to create a `LapackMatrix`, because Smallapack is compatible with several other matrix library (Smallpack and Squeak for example).<br>
The reader shall already be aware of available matrix classes <a href='SmallapackTutorialMatrixClass.md'>SmallapackTutorialMatrixClass</a>.<br>
<br>
<br>
<h1>Details</h1>

<b>Creating a matrix initialized with zeroes</b> (like <i>matlab</i> <code>zeros(m,n)</code>)<br>
<br>
Suppose you want to create a 3 rows by 2 columns matrices of double:<br>
<blockquote><code>LapackDGEMatrix nrow: 3 ncol: 2.</code><br>
A synonym compatible with Smallpack protocol is:<br>
<code>LapackDGEMatrix nRows: 3 nCols: 2.</code><br>
A synonym compatible with Squeak protocol is:<br>
<code>LapackDGEMatrix rows: 3 columns: 2.</code><br>
Another possibility is to specify the shape with a Point or an Array:<br>
<code>LapackDGEMatrix shape: 3 @ 2.</code><br>
<code>LapackDGEMatrix shape: #(3 2).</code><br>
When providing a single integer, the shape will be square:<br>
<code>LapackDGEMatrix shape: 3.</code><br>
Also, the message <b>#zeros:</b> is synonym of <b>#shape:</b>, and so is <b>#dimensions:</b>.<br>
<code>LapackDGEMatrix zeros: 3 @ 2.</code><br>
In case of single row or column, just use one keyword:<br>
<code>LapackDGEMatrix nrow: 3.</code><br>
<code>LapackDGEMatrix ncol: 4.</code></blockquote>

<b>Creating a matrix filled with a unique value</b> (like <i>matlab</i> <code>value*ones(m,n)</code>)<br>
<br>
A 3 by 2 complex matrix in single precision:<br>
<blockquote><code>LapackCGEMatrix nrow: 3 ncol: 2 withAll: 1 - 2 i.</code><br>
Squeak matrix compatible protocol #<b>rows:columns:element:</b> is also understood.<br>
For the case of filling with 1, a message similar to <b>#shape:</b> is available:<br>
<code>LapackDGEMatrix ones: 3 @ 2.</code><br>
<code>LapackDGEMatrix ones: #(3 2).</code><br>
<code>LapackDGEMatrix ones: 3.</code></blockquote>

<b>Creating an identity matrix</b> (like <i>matlab</i> <code>eye(m,n)</code>)<br>
<br>
Two synonyms are possible:<br>
<blockquote><code>LapackCGEMatrix eye: 3.</code><br>
<code>LapackCGEMatrix identity: 3.</code><br>
Also non square shapes are possible:<br>
<code>LapackSGEMatrix eye: 2 @ 3.</code><br>
<code>LapackSGEMatrix identity: #(3 2).</code></blockquote>

<b>Creating a matrix from existing sequenceable collections</b>

It is possible to construct a matrix from a collection of collections, each representing a row or a column.<br>
<blockquote><code>LapackDGEMatrix rows: #( (11 12 13) (21 22 23) ).</code><br>
<code>LapackDGEMatrix columns: #( (11 21 31) (12 22 32) ).</code><br>
Specifying the diagonal is also possible (the matrix will be square):<br>
<code>LapackDGEMatrix diagonal: #( (11 22 33) ).</code><br>
If the matrix a a single row or column, it can be specified too:<br>
<code>LapackDGEMatrix row: #(11 12 13).</code><br>
<code>LapackDGEMatrix column: #(11 21 31).</code><br>
If is also possible to create a matrix from a collection with raw contents (data concatenated column after column - which is FORTRAN compatible column-major order):<br>
<code>LapackDGEMatrix fromSequence: #(11 21 31 12 22 32) nrow: 3 ncol: 2.</code></blockquote>

<b>Creating a matrix with a generator block</b>

The block is taking two parameters,the row number and column number:<br>
<blockquote><code>LapackDGEMatrix rows: 3 columns: 2 tabulate: [:i :j | i*10+j ].</code></blockquote>

<b>Creating a matrix with a pseudo random number generator</b>

The generator is the one of LAPACK xLARNV and two distributions are available, a normal (mean zero, variance 1) and a uniform (between 0 and 1) distributions. Like <b>#shape:</b>, the messages take a shape parameter:<br>
<blockquote><code>LapackDGEMatrix randNormal: 3 @ 2.</code><br>
<code>LapackDGEMatrix randUniform: #(3 2).</code><br>
It is possible to control the seed of the PRNG with an Array of four integers, but <b>BEWARE</b> the seed array is MODIFIED and will contain the next seed when the message returns.<br>
<code>LapackCGEMatrix randUniform: #(3 2) withSeed: (Array with: 3 with: 5 with: 7 with: 11).</code><br>
Note that for a complex matrix as above both real and imaginary part are drawn.</blockquote>

<b>Creating a matrix by converting, transforming, extracting another matrix</b>

See <a href='SmallapackTutorialMatrixConverting.md'>SmallapackTutorialMatrixConverting</a>
