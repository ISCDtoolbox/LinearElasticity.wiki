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
Such specifications applied on the unit disk example:

<img source="https://cloud.githubusercontent.com/assets/11386916/12536663/f92a6ac6-c2ab-11e5-9470-420ca29935c6.png" width="400">

