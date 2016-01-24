##### Multi material bodies
Elastic is able to deal with domains composed of multiple linear isotropic elastic materials. To handle such case, simply setup the parameter file ```file.elas``` as follows:

    Lame        # assign elastic properties to bodies
    2
    2 1. 1.     # material properties assigned to elements labelled '2'
    3 1 .001    # material properties assigned to elements labelled '3'

to specify the desired properties. Likewise, prescribe any Dirichlet and/or Neumann boundary conditions that apply to your problem:

    Dirichlet
    1
    1 vertex v 0. 0.      # homogeneous Dirichlet cond. at mesh vertices labelled '1'

    Load
    1
    10 vertex v 0.1 0.1   # directional traction force at mesh vertices labelled '10'

###### numerical results
Consider a unit disk composed of materials '2' and '3', subjected to homogeneous Dirichlet conditions on its outer boundary '1' and to a traction load along its internal interface '10'. To solve this problem, simply type:

    elastic disk.mesh

The following figure shows the discretization of the domain as well as the displacement field solving the linear elasticity equation.

<img src="https://cloud.githubusercontent.com/assets/11386916/12536708/1d566d72-c2ad-11e5-8bd4-a615d0da9494.png" width="400">

(**Note**: the displacement field is not symmetric with respect to the interface since the material elastic properties differ from one domain to another).

##### Solving in one subdomain
A similar approach can be used to resolve the linear elasticity in a subset of the multiple subdomains composing a material body. This may be interesting in certain cases. For instance, given a velocity field (or any vector field) in a subdomain, you can extend this field continuously and regularly to the whole domain by solving the linear elasticity equation in the remaining part. To this end, in the parameter file simply supply the information about the domain in which you like to solve the problem.

###### numerical results
Given a velocity field defined in subdomain '3' (figure, left) we like to extend it to the subdomain '2'. The initial velocity field is given in file ```disk.sol```, the output file containing the extended displacement field will be named ```disk.new.sol```. In the terminal, type the following command:

    elastic disk.mesh -s disk.sol -o disk.new.sol

For this test case, parameter file disk.las contains the following lines: 

    Dirichlet
    2
    1 vertex f
    10 vertex f 

    Lame
    1
    2 1. 0.01

Figure below show the result, given the velocity field (left), elastic produces the resulting displacement field (right), which is continuous and regular over the whole domain.

<img src="https://cloud.githubusercontent.com/assets/11386916/12537832/ced61054-c2c9-11e5-9e1d-a708d7932595.png" width="400">

(**Note**: solution is different from the previous test case because boundary conditions along the inner boundary are obviously different).