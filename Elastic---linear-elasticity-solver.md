Welcome to the LinearElasticity wiki!

Elastic allows you to solve linear elasticity problems in two and three dimensions of space using the finite element method (FEM).


### Contributors
Always do everything in your own branch. 
* Master is the main development branch that should always compile and pass all tests successfully. It is considered to be stable.

#### Fixing a bug
Create a new branch from master:

`git checkout master               # Now you are on the branch 'master'

git checkout -b new_branch/bugfix  # Create a new branch from master and add user on it`

Branch name shall respect the following structure:
<login name>/(feature|fix)-component-<detail>
