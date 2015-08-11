# Introduction #

Porting the first version of Smallapack on Squeak (in 2006) has not been that easy. Here are a few historical notes taken while porting.

# Details #

Problems encountered porting Smallapack on Squeak:

**first problem:** (minor) line end conventions in file.

  * I develop under linux where line end convention is LF.
  * I found Squeak very tyrannic with its Mac CR convention...
  * All my attempts to work around failed and i had to resolve myself converting my files to CR before going to Squeak...

**second problem:** lack of FFI examples

  * How to pass an array of structures? (the Complex Matrix case)
  * How to load a library before another? (mostly in Unix environment)
  * How to define a specific library path?

> All these questions were resolved slowly...

> I proposed a new feature to automagically free allocated memory at http://bugs.squeak.org/view.php?id=3692
> I did not invent much, this kind of utility exists in VW for a long time.

> I also experimented an infinite loop as described at http://bugs.squeak.org/view.php?id=3691

**third problem:** method can only have 15 arguments

> LAPACK have some functions with more than 15...<br>
<blockquote>I circumvent this problem using a trick: pass a single array of arguments.<br>
I implemented Compiler tweak for having this automated (and not crafted by hand...)<br>
This can be found at <a href='http://bugs.squeak.org/view.php?id=2918'>http://bugs.squeak.org/view.php?id=2918</a></blockquote>

<b>fourth problem:</b> a strange bug in unix FFI<br>
<br>
<blockquote>This bug is described at <a href='http://bugs.squeak.org/view.php?id=3929'>http://bugs.squeak.org/view.php?id=3929</a><br>
Yet, i am stuck by this one...<br>
It prevents my SUnit TestCase to work.<br>
<i>update: I finally solved this one and the patch is integrated in Squeak VM. Anyway, Eliot Miranda has totally cleaned FFI on the cog vm</i></blockquote>

<b>fifth problem:</b> understand Squeak tools Monticello, SqueakMap, ...<br>
<br>
<blockquote>Not really a problem, i find Monticello is great.<br>
But as a Newbie, there's always a learning curve...</blockquote>

<b>sixth problem:</b> no Callback framework<br>
<br>
<blockquote>I need such framework for example in Schur algorithm (a function for sorting eigenvalues is necessary)<br>
<i>update: it seems now possible with Aliens, but not yet implemented in Smallapack</i></blockquote>

<b>seventh problem:</b> bugs in Number library<br>
<br>
<blockquote>especially, with floating point arithmetic...<br>
To be fair, most of these bugs are found in major Smalltalk implementations (VW, Squeak, Dolphin, ST/X, gst, ...)<br>
But Squeak had a little bit more bugs than others...<br>
You can see some of my patches at:<br>
<a href='http://bugs.squeak.org/view.php?id=3564'>http://bugs.squeak.org/view.php?id=3564</a> , <a href='http://bugs.squeak.org/view.php?id=3568'>3568</a> , <a href='http://bugs.squeak.org/view.php?id=3512'>3512</a> , <a href='http://bugs.squeak.org/view.php?id=3360'>3360</a> ,  <a href='http://bugs.squeak.org/view.php?id=3504'>3504</a> , <a href='http://bugs.squeak.org/view.php?id=3493'>3493</a> , <a href='http://bugs.squeak.org/view.php?id=3374'>3374</a> , <a href='http://bugs.squeak.org/view.php?id=3373'>3373</a> , <a href='http://bugs.squeak.org/view.php?id=2688'>2688</a> , <a href='http://bugs.squeak.org/view.php?id=3133'>3133</a></blockquote>


<b>What i like in Squeak:</b>

<ul><li>FFI is somehow more simple than VW DLLCC.<br>
</li><li>The ability to work in Smalltalk memory with ByteArray is also simpler than allocating/freeing external heap.<br>
</li><li>Squeak community is great.<br>
</li><li>Monticello<br>
</li><li>Mantis bug database</li></ul>

All in all, porting to Squeak was a very interesting experience!
