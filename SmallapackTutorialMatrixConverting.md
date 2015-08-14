# Introduction #

In Smallapack, it is possible to create a new matrix from existing matrices. See [SmallapackTutorialMatrixCreation](SmallapackTutorialMatrixCreation) for learning how to create a matrix first.


# Details #

**Extracting a sub-matrix**

Extracting a single row/column (like matlab `a(i,:) or a(:,j)`):
> `(LapackSGEMatrix eye: 3 @ 2) atRow: 2.`<br>
<blockquote><code>(LapackSGEMatrix eye: 3 @ 2) atColumn: 1.</code></blockquote>

Extracting several rows/columns:<br>
<blockquote>
<code>(LapackSGEMatrix eye: 5 @ 4) atRows: (1 to: 3).</code><br>
<code>(LapackSGEMatrix eye: 4 @ 5) atColumns: #(1 2 4).</code>
</blockquote>

Extrating an arbitrary sub-matrix:<br>
<blockquote><code>(LapackSGEMatrix eye: 5 @ 4) atRows: (1 to: 3) atColumns: #(1 2 4).</code><br></blockquote>

Extracting main diagonal:<br>
<blockquote><code>(LapackSGEMatrix eye: 5 @ 4) diagonal.</code></blockquote>

Extracting a super diagonal (above diagonal):<br>
<blockquote><code>(LapackSGEMatrix fromSequence: #(11 21 31 12 22 32) nrow: 3 ncol: 2) diagonalAt: 1.</code></blockquote>

Extracting a sub diagonal (below diagonal):<br>
<blockquote><code>(LapackSGEMatrix fromSequence: #(11 21 31 12 22 32) nrow: 3 ncol: 2) diagonalAt: -1.</code></blockquote>

Extracting a triangle:<br>
<blockquote><code>(LapackSGEMatrix ones: 4@3) upperTriangle.</code><br>
<code>(LapackSGEMatrix ones: 4@3) lowerTriangle.</code></blockquote>

Extracting an upper triangle from first subdiagonal up to upper right:<br>
<blockquote><code>(LapackSGEMatrix ones: 4@3) upperTriangle: -1.</code></blockquote>

Extracting an upper triangle from first super diagonal:<br>
<blockquote><code>(LapackSGEMatrix ones: 4@3) upperTriangle: 1.</code></blockquote>

Extracting a lower triangle from first super diagonal, down to lower left:<br>
<blockquote><code>(LapackSGEMatrix ones: 4@3) lowerTriangle: 1.</code></blockquote>

Extracting a upper triangle from second sub diagonal:<br>
<blockquote><code>(LapackSGEMatrix ones: 4@3) lowerTriangle: -2.</code></blockquote>

<b>Concatenating matrices</b>

Concatenating the columns (like matlab <code>[left , right]</code>):<br>
<blockquote><code>(LapackSGEMatrix eye: 3 @ 2) , (LapackSGEMatrix eye: 3 @ 3).</code></blockquote>

Concatenating the rows (like matlab <code>[top ; bottom]</code>):<br>
<blockquote><code>(LapackSGEMatrix eye: 3 @ 2) ,, (LapackSGEMatrix eye: 2 @ 2).</code></blockquote>

Replicating a matrix (like matlab <code>repmat(a,m,n)</code>):<br>
<blockquote><code>(LapackSGEMatrix eye: 3 @ 2) replicateNrow: 5 timesNcol: 4.</code><br>
<code>(LapackSGEMatrix eye: 3 @ 2) replicate: 5 @ 4.</code></blockquote>

Appending/prepending empty rows/columns:<br>
<blockquote><code>(LapackSGEMatrix eye: 3 @ 2) prependRows: 2.</code><br>
<code>(LapackSGEMatrix eye: 3 @ 2) appendRows: 2.</code><br>
<code>(LapackSGEMatrix eye: 3 @ 2) prependColumns: 1.</code><br>
<code>(LapackSGEMatrix eye: 3 @ 2) appendColumns: 2.</code></blockquote>

<b>Reshaping matrices</b>

Making a row or column matrix (the order will be columnwise as the underlying sequence):<br>
<blockquote><code>(LapackSGEMatrix fromSequence: #(11 21 31 12 22 32) nrow: 3 ncol: 2) asRowMatrix.</code><br>
<code>(LapackSGEMatrix fromSequence: #(11 21 31 12 22 32) nrow: 3 ncol: 2) asColumnMatrix.</code></blockquote>

General reshaping:<br>
<blockquote><code>(LapackSGEMatrix eye: 3 @ 2) reshapeNrow: 2 ncol: 3.</code><br>
<code>(LapackSGEMatrix eye: 3 @ 2) reshape: 2 @ 3.</code>
