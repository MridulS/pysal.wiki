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

Passing all tests now in FileIO.

###Nosetests
test each testing directory separately using `nosetests3 -w ./test`, as `nosetests3` will exit out of the testing suite prematurely otherwise. Not sure why. 

Also, configuring the `.travis.yml` to test python3 and 2.7 is a must going forward. 

###not FileIO
- [x] `cg`: all pass
- [ ] `ESDA` : Errors now are only showing in smoothing, with changes made to weights.
    - [x] `test_gamma.py` works on first try
    - [x] `test_geary.py` works on first try
    - [x] `test_getisord.py` works on first try
    - [x] `test_join_counts.py` works on first try
    - [x] `test_mapclassify.py` has a deprecation warning, but works on first try. 
    - [x] `test_mixture_smoothing.py` works on first try
    - [x] `test_moran.py` works on first try
    - [ ] `test_smoothing.py` needed major floatdiv modification. After that, we [still get array comparison bugs](https://gist.github.com/ljwolf/8d28eb6a81a707b5cf6e#file-esda-test_smoothing-py). The first list comparison looks pretty severe. Something is getting added to the list. The second error is also rather severe, but at least we're in the ballpark.  
- [ ] `meta` : no tests. But, we know it's use of `urllib2` will need to be rewritten. (*maybe* [use requests](https://gist.github.com/kennethreitz/973705) :wink:)
- [x] `network`: once the relative import is resolved, tests pass.
- [x] `Inequality`: all pass
- [x] `Region`: given fixed components `pysal/weights`, the following holds:
    - [x] `test_components.py` works on first try
    - [x] `test_maxp.py`: [assertion errors in all tests](https://gist.github.com/ljwolf/8d28eb6a81a707b5cf6e#file-region-test_maxp-py). @dfolch & @ljwolf fixed. 
    - [x] `test_randomregion.py`: works on first try
- [x] `spatial_dynamics` : all pass
- [ ] `spreg` : We'll just list test by test:
    - diagnostics: all work
    - error:
        - [x] `tests_error_sp.py` [fails out](https://gist.github.com/ljwolf/31c10d2f9fe7bd1f79a3) with `AssertionError` on a matrix. The difference between the two are only due to one elements' last digit.
        - [x] `test_error_sp_het.py` passes
        - [x] `test_error_sp_het_regimes.py` fails on some float/int stuff.  After fixing those, we fail out `lat2W` issues, also floor division. Once floor division is used where it should be, tests pass. 
        - [x] `test_error_sp_het_sparse.py` works on first try.
        - [x] `test_error_sp_hom.py` works on first try
        - [x] `test_error_sp_hom_regimes.py` looks like same initial errors as `test_error_sp_het_regimes.py`. Fixed by swapping out for floor div on the regime test code. 
        - [x] `test_error_sp_hom_sparse.py` works on first try
        - [ ] `test_error_sp_regimes.py` also has float/floor errors. Once fixed, we fail out on [two assertion errors](https://gist.github.com/ljwolf/8d28eb6a81a707b5cf6e#file-spreg-test_error_sp_regimes-py), both exceedingly close to each other, but slightly larger than the others I'd consider closed.
        - [x] `test_error_sp_sparse.py` [fails out](https://gist.github.com/ljwolf/8d28eb6a81a707b5cf6e#file-spreg-test_error_sp_regimes-py) on an array comparison, but visual inspection reveals the arrays are the same, save one entry's ten-thousandth place decimal. So... pretty safe to say this passes in spirit
    - ml:
         - [ ] `test_ml_error.py` fails on an [`AttributeError: can't set attribute`](https://gist.github.com/ljwolf/8d28eb6a81a707b5cf6e#file-spreg-test_ml_error-py) on line [254](https://github.com/ljwolf/pysal/blob/py3conv/pysal/spreg/ml_error.py#L254) of `ml_error.` No obvious fix, but I'm pretty sure it has to do with [newstyle property decorators being write-only](http://stackoverflow.com/questions/4183432/cant-set-attribute-with-new-style-properties-in-python) in the `RegressionPropsVM` class of [`spreg/utils.py`](https://github.com/pysal/pysal/blob/master/pysal/spreg/utils.py#L91). This likely affects ALL of the regression objects that inherit from `RegressionPropsVM`. 
         - [ ] `test_ml_error_regimes.py` has same regime problems as above. Once fixed, it has attribute errors like ml error
         - [ ] `test_ml_lag.py` has the same error as `ml_error`, just occurring in `ml_lag`. 
         - [ ] `test_ml_lag_regimes.py` has same error as `ml_lag`, just occuring in `ml_lag_regimes`
    - ols:
         - [ ] `test_ols.py` has `ml_error`-like attribute errors
         - [ ] `test_ols_regimes.py` also
         - [x] `test_ols_sparse.py` works on first try
    - [ ] `test_probit.py` has same attribute errors
    - twosls:
        - [ ] `test_twosls.py` attribute errors all over the place
        - [ ] `test_twosls_regimes.py` has both attribute errors and float-floor errors. Float-floor are remedied.
        - [ ] `test_twosls_sp.py` fails on attribute errors
        - [ ] `test_twosls_sp_regimes.py` fails like plain `twosls_regimes.py`. 
        - [ ] `test_twosls_sp_sparse.py` fails on attribute errors. 
- [ ] `weights`: 
    - [X] fixed the simple float conversion issues in [tests](https://gist.github.com/ljwolf/4110c820f96ace352429#file-weights). 
    - [ ] `rtree` is broken. 
    - [x] `lat2W` was using float div rather than floor div, fixing that makes `lat2W` work correctly. We currently don't test lat2W in weights, but it gets tested by proxy because it's used in `spreg`. Should probably also sanity check the hexagonal lattice generator. 