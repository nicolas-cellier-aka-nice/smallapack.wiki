# Introduction #

A first port of Smallapack to Dolphin has been achieved.

# Details #

What you need to run Smallapack in Dolphin?

  * Dolphin version 5.1 or X6 http://www.object-arts.com/
  * A BLAS and LAPACK dynamic libraries [SmallapackPrerequisites](SmallapackPrerequisites)
  * Burning River Complex implementation - zip could formely be found at http://www.nls.net/mp/jarvis/Bob/DolphinGoodies.htm - but since the link is dead, a copy of the package has been placed in this project. It shall not be considered as part of Smallapack though, and is governed by its own license (BSD)
  * extensions to Complex (Smallapack-ComplexExtensions.pac)
  * the Smallapack packages (Smallapack-External.pac, Smallapack-Algorithm.pac, Smallapack-Matrix.pac, Smallapack-SUnitTests.pac)
Optionnaly, stuff that helped generating external interfaces (Smallapack-Builder.pac), VB regex being prerequisite - see http://www.object-arts.com/downloads/6.0/regex11.pac.

I had to place a blas.dll and lapack.dll into Dolphin installation directory.

Port is roughly coming from squeak with regex editing for adapting some behavior and class names...

There must still be some unused methods and unimplemented calls... and of course bugs.

Warning: the packages are not guaranteed to be the latest version previously available since both my previous PC and my former http site ncellier.ifrance.com are dead...
