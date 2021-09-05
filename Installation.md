
## Installation

### Quick Start

#### Linux

The following commands worked to install all needed dependencies on Ubuntu 20.04:

```
sudo apt-get install opam
opam init
eval $(opam config env)
opam install dune
opam install dune-configurator
sudo apt-get install libblas-dev liblapack-dev
```

### MacOS

It's recommended to use package manager [Homebrew](https://brew.sh/) to download dependencies that aren't reliant on Opam.
Translating the quick start above, this looks like:

```
brew install opam
opam init
eval $(opam config env)
opam install dune
opam install dune-configurator
brew install openblas lapack
```

Note that MacOS comes pre installed with the [vecLib framework](https://developer.apple.com/documentation/accelerate/veclib) which
already contains both BLAS and LAPACK. You can point this project to those pre-existing installations, or download a fresh
set.

When cloning the repository, be sure to pull in all submodules with it by running `git submodule update --init --recursive`.

More detail is available in the following sections.

### Opam

Opam is a package manager for OCaml projects -- the language MCL is primarily written in. Opam allows for the quick and easy installation of required packages; specifically, we use it to install and manage the Dune build system, discussed below.

Install Opam via `apt` by running `sudo apt install opam`. Then, run `opam init` and follow the instructions. Typically, it will instruct you to run `eval $(opam config env)` or something similar.

For more installation options and instructions, visit https://opam.ocaml.org/doc/Install.html.

Learn more about Opam at https://opam.ocaml.org/.

### Dune

We use Dune to build and test our project. Mentioned briefly earlier, Dune is a build system used to manage OCaml projects. It helps compile, run, and test OCaml code.

Install Dune by running `opam install dune`.

For more installation options and to learn more about Dune, visit https://github.com/ocaml/dune.

### Lacaml

Lacaml is an OCaml library from linear algebra. It interfaces with the [BLAS](http://www.netlib.org/blas/) and [LAPACK](http://www.netlib.org/lapack/) linear algebra libraries, which are widely used for fast performing fast linear algebra operations.

The Lacaml library is included as the submodule "lacaml" located in the [lib](/mclang/lib) directory but still requires some dependencies to be installed.

First, the Lacaml library requires the [dune-configurator library](https://opam.ocaml.org/packages/dune-configurator/). Install it by running `opam install dune-configurator`.

Second, the Lacaml library requires the BLAS and LAPACK libraries. Install them both by running `sudo apt-get install libblas-dev liblapack-dev`.

Learn more about Lacaml at https://mmottl.github.io/lacaml/ and https://github.com/mmottl/lacaml.

### Troubleshooting

TODO