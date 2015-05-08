# PySAL Python 2.7 -> PySAL Python 3.4+

In order to have Python 2.7 and Python 3.4+ compliant code, we need to convert the PySAL code upwards from a "modern" Python 2.7 codebase. Since some constructs in PySAL (like `FileIO`) started before Python 2.7 was out, we need to have a solid, effective PySAL written in solid 2.7 idioms before we can convert it using automated conversion tools like `2to3` that target Python 2.7 as the base version.  

If this is done, we can still focus on a 2.7+ codebase and use automated conversion to gain Python 3 compatibility.  

### Converting the Code

The easy way to get the current working version of the 2to3 conversion branch is to clone [Levi's py3conv branch](https://github.com/ljwolf/pysal/tree/py3conv). To run Pysal in Python3, make sure you have `python-modernize` and `2to3` installed, then run the `mk3` script. For developers, note that this script will make a new `2to3` branch with the converted code, forcibly deleting any `2to3` branch. To recover the state of the `py3conv` branch, use `mk2`. A good workflow is to add and commit in the `py3conv` branch, then use `mk3` and run tests in 3. Afterwards, use `mk2` to return to the original branch with your modifications. 

The hard way to get this is to use `python-modernize` and `2to3` together, manually creating the branches as needed. 

First:

`git checkout -b modernize`

Then, use [python-modernize](https://github.com/mitsuhiko/python-modernize) to convert PySAL into something with consistent 2.7 idioms. This may break compatibility with Python 2.5 and below. Once you have `python-modernize`  installed and in your `$PATH`, use the command:

 `python-modernize -nw --future-unicode ./pysal` 

in the root of the git directory to convert all the code within the module to modern Python 2.7 idioms. This command will overwrite all files that change without making backups. In addition, this replaces ambiguous unicode strings with Python 2.7's native compatibility package, `__future__`. This does _NOT_ convert `FileIO`'s use of `io.StringIO` and the `struct` module being used where `BytesIO` may be the more natural Python 2.7 idiom. This code is also still valid Python 2.7 code. 

Then, make _another_ branch where the final valid Python 3 code will go. Call it `python3` or `2to3` or whatever you like. The important point is to avoid mixing the modernized 2.7 code with 3 code. 

`git checkout -b python3`

Then, use the standard `2to3` Python module to convert the now-modernized PySAL base to Python 3 using the function call 

`2to3 -nw ./pysal`

from the same place you ran the `python-modernize` command. This will overwrite all changed files without making a backup, so that you can add and commit the code easily using git. From here, if you start a `python3` interpreter in the git root, you should be able to `import pysal` without it failing. _This does not mean the library works in total_.

##What's Broken?
###FileIO

Passing all tests in FileIO.

###Nosetests
test each testing directory separately using `nosetests3 -w ./test`, as `nosetests3` will exit out of the testing suite prematurely otherwise. Not sure why. 

Also, configuring the `.travis.yml` to test python3 and 2.7 is a must going forward. 

###not FileIO
- [x] `cg`: all pass
- [ ] `ESDA` : errors in a few tests, many seem to be float-behavior related. [(tests)](https://gist.github.com/ljwolf/4110c820f96ace352429#file-esda)
- [ ] `meta` : no tests. But, we know it's use of `urllib2` will need to be rewritten.
- [ ] `network`: no tests. 
- [x] `Inequality`: all pass
- [ ] `Region`: many tests error out on `keyerrors`. No clue yet. [(tests)](https://gist.github.com/ljwolf/4110c820f96ace352429#file-region)
- [x] `spatial_dynamics` : all pass
- [ ] `spreg` : We'll just list test by test:
    - [x] `tests_diagnostics_*` all work
    - [ ] `tests_error_sp.py` [fails out](https://gist.github.com/ljwolf/31c10d2f9fe7bd1f79a3 with `AssertionError` on a matrix:
```
         x: array([[  5.2916e+02,  -1.5783e+01,  -8.3802e+00],
                   [ -1.5783e+01,   5.4023e-01,   2.3112e-01],
                   [ -8.3802e+00,   2.3112e-01,   1.4498e-01]])
         y: array([[  5.2916e+02,  -1.5783e+01,  -8.3802e+00],
                   [ -1.5783e+01,   5.4024e-01,   2.3112e-01],
                   [ -8.3802e+00,   2.3112e-01,   1.4498e-01]])
```
This matrix only varies by a single digit, so I'm not sure where the 11% mismatch is coming from. Seems harmless enough. 
    - [x] `test_error_sp_het.py` passes
    - [ ] `test_error_sp_het_regimes.py` fails on some float/int stuff. After fixing floor divisions, we end up failing out due to `y must be nx1 and w must be an nxn PySAL W object`. Unfortunately, this means that `pysal.lat2W(16,16)` is returning a `W` with 271 elements...

```
In [9]: pysal.lat2W(latt, latt)
Out[9]: <pysal.weights.weights.W at 0x7fe7838816a0>

In [10]: W2 = pysal.lat2W(latt, latt)

In [11]: W2.n
Out[11]: 271
```

I am currently totally perplexed. 
    - [ ] Others to come
- [ ] `weights`: fixed the simple float conversion issues in [tests](https://gist.github.com/ljwolf/4110c820f96ace352429#file-weights). Now, "regular" builder works, but `rtree` is broken. 