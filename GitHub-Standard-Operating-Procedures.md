## Initial Setup
PySAL went to the Pull Request model at the 2013 SciPy Conference. Read more [here](https://help.github.com/articles/using-pull-requests)

- Create your own account on GitHub
- Fork [pysal/pysal](https://github.com/pysal/pysal/fork) into your personal GitHub account
- On a laptop/desktop client, clone master from you GitHub account  
  ```git clone https://github.com/sjsrey/pysal.git```
  change ``sjsrey`` to ``username``

### Additional Resources for Setup
  
 - [http://git-scm.com/book/en/Getting-Started-First-Time-Git-Setup](http://git-scm.com/book/en/Getting-Started-First-Time-Git-Setup)
 - [https://github.com/corranwebster/SciPy2013](https://github.com/corranwebster/SciPy2013)

## Development

Say you want to work on one of the [bugs](https://github.com/pysal/pysal/issues?labels=bug&milestone=&page=1&state=open) or [enhancements](https://github.com/pysal/pysal/issues?labels=enhancement&milestone=&page=1&state=open) in PySAL.

 1. Create a branch on your client
    ```git branch bugfix```
    where ```bugfix``` is the name you want to use for the branch.
 2. Switch to this branch
    ```git checkout bugfix```
 3. Make your changes
 4. When you are happy with your changes run the tests on your client
    ```nosetests pysal/```  where pysal is the toplevel directory of your code base in the branch. You need to be in the toplevel directory, so if you cloned into ```/home/user/code/pysal``` you need to run nosetest from within ```/home/user/code/pysal```
 5. If the tests pass you can push the branch to the PySAL repository on *your* personal GitHub account
 3. Check which files have been changed
    ```git status```
 4. Add the files that you want to go into a pull request with
    ```git add file1 file2```
 5. Commit your files
    ```git commit```
 5. Push your changes to your PySAL repos on GitHub
    ```git push origin bugfix```