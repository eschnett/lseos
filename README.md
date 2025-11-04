# Lattimer-Swesty Equation of State code

This repository contains a copy of the code published on the
[Lattimer-Swesty EOS Web
Site](https://www.astro.sunysb.edu/dswesty/lseos.html). That web site
is currently having certificate issues, and this repository provides a
copy that is easier to access. If the `lseos` code becomes accessible
e.g. on Github then I might delete this repository again.

F. Douglas Swesty told me he created his web site in 1991 (?); open
source licensing were not common then, and thus this code does not
come with a licence. He also told me that he "would probably use some
version of the GPL license", and very generously left the final
licence choice to me.

Please read the LSEOS web site for information, and read the code
documentation as well before you try using it.

## Original README

When you unpacked the lseos_v2.7.tar file you should have gotten the
following files:

 - `lseos_v2.7.f`:  F77 source code for the LS eos v2.7 

- `*.inc`: Four include files needed by the F77 source code.

- `pnttst.f`: An example of how to call the EOS subroutine; this code
  is also useful for testing the EOS at an specific (T, rho, Ye)
  point.

- `makefile`: makefile for building the pnttst example; you must
  uncomment the appropriate FORT, LINK, FFLAGS, & LFLAGS macros for
  your platform, or alternatively, you can set your own.

- `*.atb`: boundary & Maxwell construction for the K=180, K=220, &
  K=375 MeV parameter sets.

- `notes.ps1`, `notes.tex`:  User notes in PostScript & LaTeX form.

- `README`: This file.

- `CHANGES`:  Changes from earlier versions of the LS EOS

**Read the user notes before you try to use the code**

**If you have used an older version of this code, please read the
`CHANGES` file for changes to code that may affect you**
