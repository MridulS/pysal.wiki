# PySAL Python 2.7 -> PySAL Python 3.4+

In order to have Python 2.7 and Python 3.4+ compliant code, we need to convert the PySAL code upwards from a "modern" Python 2.7 codebase. Since some constructs in PySAL (like `FileIO`) started before Python 2.7 was out, we need to have a solid, effective PySAL written in solid 2.7 idioms before we can convert it using automated conversion tools like `2to3` that target Python 2.7 as the base version.  

If this is done, we can still focus on a 2.7+ codebase and use automated conversion to gain Python 3 compatibility.  

### Converting the Code

The easy way to get the current working version of the 2to3 conversion branch is to clone [Levi's io branch](https://github.com/ljwolf/pysal/tree/io). To run Pysal in Python3, make sure you have `python-modernize` and `2to3` installed, then run the `mk3` script. For developers, note that this script will make a new `2to3` branch with the converted code, forcibly deleting any `2to3` branch. To recover the state of the `io` branch, use `mk2`. 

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

from the same place you ran the `python-modernize` command. This will overwrite all changed files without making a backup, so that you can add and commit the code easily using git. From here, if you start a `python3` interpreter in the git root, you should be able to `import pysal` without it failing. _This does not mean the library works in total_, as `FileIO` is broken. 

###Nosetests

To run the nosetests and see what is broken, you should specify that you are using `nosetests-3.4` if your computer has Python 2.7 as its default. Use `pip3 install nose` to get the tools for `nosetests-3.4`. 

One issue is that `nose-exclude` [does not work in Python 3](https://bitbucket.org/kgrandis/nose-exclude/issue/10/test-failures-with-python-3). We currently use `nose-exclude` to avoid testing `contrib`. To prevent `nose` from testing contrib, simply delete the module or move it out of the pysal core, so that it no longer can be called with `pysal.contrib`. _This is a temporary solution_. I think that `nose` can do file exclusion by regexp, which may fix this without using `nose-exclude`. 

###Fixing for compatibility

As we're aiming to keep _one_ codebase that works when converted from Python 2.7 to Python 3.4+, a good workflow is to work between the `modernize` and `python3` branches. If you add _anything_ to the 3.4 branch without putting it into the `modernize` branch, it will get lost. The `python3` branch should _only_ contain the output from the automatic conversion.

So, to fix what's broken, change the `python3` code in parallel with the `modernize` code or your `master` code. Test the changes either in the interpreter by running one of the `test_*.py` files directly, or by running `nosetests` over each codebase. If what you're changing is valid in both Python 2.7 and Python 3.4, then `2to3` will not modify it.

Most of the code in PySAL is valid, and is not changed by `2to3`, so fixing things in `modernize` should fix issues in the automatically-generated `python3` branch. 

Don't forget to update the `python3` branch if changes to `modernize` are made. 

##What's Broken?
###FileIO

Right now, every FileIO test is passing on [Levi's branch](https://github.com/ljwolf/pysal/tree/io) except the `csvWrapper` test. The issues with packing and unpacking `struct` calls were fixed with explicit decode calls. This means we also now accidentally support UTF. Dunno how far to throw that. 

###not FileIO

waiting on fileIO