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

<img src="https://cloud.githubusercontent.com/assets/11386916/12536663/f92a6ac6-c2ab-11e5-9470-420ca29935c6.png" width="400">

(**Note**: the displacement is not symmetric with respect to the interface since the material elastic properties differ from one domain to another).

##### 

###### numerical results
