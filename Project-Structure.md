As mentioned in the above section, we used Dune to help build and test our project.

# File Organization

The project is currently split into three main folders: [backend](/mcbeth/backend), [lib](/mcbeth/lib), and [debugging-tests](/mcbeth/tests).

The [backend](/mcbeth/backend) directory contains the files in MCL's Backend library. More details on this library are discussed in the [Backend section of MCL Libraries](#backend).

The [lib](/mcbeth/lib) directory contains the external libraries that MCL programs require in order to run. Details about these libraries are discussed in the [Libraries](#libraries) section below.

The [debugging-tests](/mcbeth/debugging-tests) directory contains various tests used during development. How to run these tests and create new tests are explained in the [Running Tests](#running-tests) section below.

# Libraries

## Lacaml

[Lacaml](https://github.com/mmottl/lacaml) provides the linear algebra operations needed to calculate and store quantum state information. More information about what the Lacaml external library is is provided [under the Installation section](/seunomonije/mclang/wiki/Installation#lacaml).

We primarily rely on the [Lacaml.Z](http://mmottl.github.io/lacaml/api/lacaml/Lacaml/Z/index.html) module for calculations involving double precision complex numbers. We also use the [Lacaml.Io](http://mmottl.github.io/lacaml/api/lacaml/Lacaml/Io/index.html) module for pretty printing matrices and vectors. Links to these and other helpful modules are listed below.

### Helpful Module Links:

- [Lacaml](http://mmottl.github.io/lacaml/api/lacaml/Lacaml/index.html): the main module
- [Lacaml.Io](http://mmottl.github.io/lacaml/api/lacaml/Lacaml/Io/index.html): functions for representing matrices and vectors as strings
- [Lacaml.Z](http://mmottl.github.io/lacaml/api/lacaml/Lacaml/Z/index.html): functions using double precision complex numbers
- [Lacaml.Z.Vec](http://mmottl.github.io/lacaml/api/lacaml/Lacaml/Z/Vec/index.html): creating and performing operations on vectors
- [Lacam.Z.Mat](http://mmottl.github.io/lacaml/api/lacaml/Lacaml/Z/Mat/index.html): creating and performing operations on matrices

The Lacaml library is refered to as `lacaml` in dune files -- [dune file link](https://github.com/mmottl/lacaml/blob/master/src/dune).

## Lacamlext

[Lacamlext](/mcbeth/lib/lacamlext) is a custom-made library which extends the Lacaml library to include more functions. To use the the library, include `open Lacamlext;;` at the very beginning of any file which using the Lacaml module.

### Functions

- Print<br>
  `Lacaml.Z.Vec` and `Lacaml.Z.Mat` are extended to include functions which pretty print a vector or matrix to standard output.<br>
  - `val print : Vec.t -> unit`
  - `val print : Mat.t -> unit`
- Scalar Multiplication<br>
  `Lacaml.Z.Vec` and `Lacaml.Z.Mat` are extended to include scalar multiplication functions which multiply each element of a vector or matrix by a complex scalar:<br>
  - `val scal_mul : Complex.t -> Vec.t -> Vec.t`
  - `val scal_mul : Complex.t -> Mat.t -> Mat.t`
- Tensor Product<br>
  `Lacaml.Z.Vec` and `Lacaml.Z.Mat` are extended to include tensor product functions:<br>

  - `val tensor_prod : Vec.t -> Vec.t -> Vec.t`
  - `val tensor_prod : Mat.t -> Mat.t -> Mat.t`
  - `val tensor_prod_list : Vec.t list -> Vec.t`
  - `val tensor_prod_list : Mat.t list -> Mat.t`
  - `val tensor_prod_arr : Vec.t array -> Vec.t`
  - `val tensor_prod_arr : Mat.t array -> Mat.t`

  `tensor_prod` calculates the tensor product between two vectors or two matrices; i.e., x<sub>1</sub> &otimes; x<sub>2</sub>.

  `tensor_prod_list` and `tensor_prod_arr` produces the tensor product of multiple vectors or matrices, evaluating the list or array from left to right; i.e., x<sub>1</sub> &otimes; x<sub>2</sub> &otimes; &hellip; &otimes; x<sub>n</sub>.

## Complexenv (Cenv)

[Complexenv](/mcbeth/lib/complexenv), or Cenv for short, is a custom-made external library to make the use of complex numbers easier in OCaml. Cenv contains new helpful functions and redefines arithmatic operators to use complex numbers instead of integers. It uses the complex numbers type `Complex.t` defined the OCaml standard library [Complex module](https://ocaml.org/api/Complex.html); this same type is [used in Lacaml](http://mmottl.github.io/lacaml/api/lacaml/Lacaml/Z/index.html#type-num_type).

### Functions

- `val c : float -> float -> Complex.t`<br>
  The function `c re im` creates a new complex number given two floats, `re` and `im`. `re` is the real part of the complex number and `im` is the imaginary part.<br>
  Note: when passing negative numerals as arguments, the numeral must be wrapped in parenthesis and use `-.` to negate the value. E.g., to create the complex number "-1.3+1.0i" call `c (-.1.3) 1.0`.
- `val cstr : Complex.t -> string`<br>
  The function `cstr n` converts the complex number `n` into a string. For example, say `n` was a complex number with the real part equal to 3.0 and the imaginary party equal to 2.1; `cstr n` would produce the string, "3.00+2.1i".

### Redefined Operators

- Addition (`x + y`)
- Subtraction (`x - y`)
- Unary Negation (`-x`)
- Multiplication (`x * y`)
- Division (`x / y`)
- Exponentiation (`x ** y`; "x to the power of y")

The Cenv library is refered to as `cenv` in dune files -- [dune file link](/mcbeth/lib/complexenv/dune).

## Created Dune Libraries

To ease development, two libraries are currently defined in the [main dune file](/mcbeth/dune) for the project. These libraries simply group other modules and libraries together.

### mcl

The `mcl` library groups all of the parts of MCL into one dune library so all of MCL can be included in a build by just adding `mcl` to a dune stanza's `libraries` field. Currently, `mcl` just includes [the backend](#backend). MCL libraries, i.e., "the parts of MCL," are further discussed in the [MCL Libraries](#mcl-libraries) section.

### linalg

The `linalg` library groups the `lacaml` and `cenv` external libraries into one dune library so all linear algebra functions can be included in a build by just adding `linalg` to a dune stanza's `libraries` field.

# Test Cases

We also use Dune to manage test cases via its `runtest` command and `tests` stanza. All tests are contained in subdirectories of the [tests](/mcbeth/tests) directory.

## Running Tests

To run all tests, run `dune runtest tests --force`.

To run only a subset of tests, run `dune runtest tests/subdir --force` where `subdir` is the subdirectory containing the desired subset of tests.

### The `--force` Flag

Adding the `--force` flag to the end of the runtest command forces all of the specified test cases run. Without the flag, only tests which have been modified since the last runtest call will run.

Not using the force flag is useful when creating or developing tests. Because only modified tests will run, no already developed tests will run and, therefore, the output will only contain the current tests being worked on.

## Creating Tests

Tests are defined by adding the module name to the dune file in the tests' subdirectory.

Each dune file looks something like this:

```
;; Example Tests

(tests
  (names example1 test1337 prog7)
  (libraries mcl linalg)
)
```

The `names` field lists each test that should be included. In this example, the tests "example1", "test1337", and "prog7" are included. Each test name should have a corresponding `.ml` file in the same directory; for example, "example1" should have a corresponding "example1.ml" file.

The `libraries` field lists all libraries that running these tests depends on. In this example, these tests need the "mcl" and "linalg" libraries.

Say we wish to add the test "new_test" to some set of tests.

If "new_test" is being added to an already created subset of tests, then paste the "new_test.ml" file in the desired subdirectory of [tests](/mcbeth/tests) and then add "new_test" to that subdirectory's dune file's `names` field. For example, the `names` field of the above example file would now be:

```
  (names example1 test1337 prog7 new_test)
```

If "new_test" is the first test in a new subset of tests, then create a new subdirectory in [tests](/mcbeth/tests) and create a file based on the example file above. For the `names` field, just include "new_test":

```
  (names new_test)
```

## Available Test Cases

The following test case subsets are currently in the [tests](/mclang/tests) directory:

- [la](/mcbeth/debugging-tests/la): linear algebra test cases
- [wf](/mcbeth/debugging-tests/wf): test cases for the `well_formed` function in [backend/run.ml](/mcbeth/backend/run.ml)
- [one](/mcbeth/debugging-tests/one): a single test case, [one.ml](/mcbeth/tests/one/one.ml), used for running quick tests

TODO: add test cases within each subset
