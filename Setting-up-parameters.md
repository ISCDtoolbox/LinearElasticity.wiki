This section contains information on how to setup an elastic parameter file ```file.elas```.
##### Parameter file
Boundary conditions, traction forces, body forces and linear elastic material properties can be easily specified in a file associated with the problem to solve. The syntax is very simple: it is based on keywords and numerical values. The set of admissible keywords is the following: ```Dirichlet, Load, Lame, Young, Gravity```. All keywords, except for ```Gravity```, must be directly followed by an integer value indicating how many such conditions, parameters or properties will be supplied. Then, follows the description of the label, the type of entity and the numerical value of the boundary condition or the traction force.

    [Dirichlet|Load]
    nbc
    {reference_i [vertex|edge|triangle] [f|v|n] {values}} i=1, nbc 

    [Gravity]
    gx gy gz

    [Lame|Young]
    nbm
    {label_i [lambda mu|E nu]} i=1, nbm

if the character ```f``` is specified for ```Dirichlet``` or ```Load``` conditions, numerical values are to be found in a file ```data.sol``` that must be specified on the command line: ```-s data.sol```. 


