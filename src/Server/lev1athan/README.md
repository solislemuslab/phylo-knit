# LEV1ATHAN: license and source code

phylo-knit includes two programs from
[LEV1ATHAN](https://skelk.sdf-eu.org/lev1athan/), `Lev1athan.jar` and
`NewickToTriplet.jar` (in the folder above this one). They are separate programs
that phylo-knit runs, and phylo-knit's MIT license does not cover them.

Copyright (C) 2009 Katharina T. Huber, Leo van Iersel, Steven Kelk and
Radoslaw Suchecki

LEV1ATHAN is free software: you can redistribute it and/or modify it under the
terms of the GNU General Public License, version 3, as published by the Free
Software Foundation. It is distributed WITHOUT ANY WARRANTY; without even the
implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. The
full license is in [COPYING](COPYING). It is distributed here under this
license with the agreement of its authors.

If you use LEV1ATHAN, please cite:

> Huber KT, van Iersel L, Kelk S, Suchecki R. A Practical Algorithm for
> Reconstructing Level-1 Phylogenetic Networks. IEEE/ACM Transactions on
> Computational Biology and Bioinformatics, 2011.
> https://doi.org/10.1109/TCBB.2010.17

## Files

The source files are unmodified copies from the LEV1ATHAN page, downloaded in
December 2026.

- `Heuristic.java`: source of LEV1ATHAN (`Lev1athan.jar`).
- `NewickToTriplet.jj`: source of `NewickToTriplet.jar`.
- `COPYING`: the GNU General Public License, version 3.

phylo-knit runs the `.jar` files, so these source files do not need to be
compiled. To compile them, use a Java compiler and
[JavaCC](https://javacc.github.io/javacc/):

```bash
javac Heuristic.java
javacc NewickToTriplet.jj
javac NewickToTriplet.java
```

## Newick parser

`NewickToTriplet` is based on the Newick parser of TreeJuxtaposer, part of the
[Olduvai project](https://sourceforge.net/projects/olduvai/). TreeJuxtaposer's
source code carries the following license:

```
Copyright (c) 2002 Compaq Computer Corporation

SOFTWARE RELEASE

Permission is hereby granted, free of charge, to any person obtaining
a copy of this software and associated documentation files (the
"Software"), to deal in the Software without restriction, including
without limitation the rights to use, copy, modify, merge, publish,
distribute, sublicense, and/or sell copies of the Software, and to
permit persons to whom the Software is furnished to do so, subject to
the following conditions:

- Redistributions of source code must retain the above copyright
  notice, this list of conditions and the following disclaimer.

- Redistributions in binary form must reproduce the above copyright
  notice, this list of conditions and the following disclaimer in the
  documentation and/or other materials provided with the distribution.

- Neither the names of Compaq Research, Compaq Computer Corporation
  nor the names of its contributors may be used to endorse or promote
  products derived from this Software without specific prior written
  permission.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
IN NO EVENT SHALL COMPAQ COMPUTER CORPORATION BE LIABLE FOR ANY CLAIM,
DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR
OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR
THE USE OR OTHER DEALINGS IN THE SOFTWARE.
```
