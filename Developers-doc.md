#### Coupling elastic with other codes
Elastic is designed to be efficiently coupled to other simulation programs. For example, a meshing tool like [mmg3d](https://github.com/MmgTools/mmg.git) might regularize or adapt a mesh based on a displacement field computed by elastic.Or a finite element fluid solver might supply a nodal velocity field as boundary conditions,for elastic to extend this velocity field regularly into the domain.

Elastic can be used as a function in library, which can be called by another code. In this case, the other code is the master routine and calls elastic as needed. The function call has options that allow to be invoked with minimal overhead should you need to perform multiple runs within the same master program.

This section explains how to interface elastic in C/C++

##### Building elastic as a library
Elastic can be build as a dynamic (shared) library, which can be called from an application or a scripting language. It will be dynamically loaded at run time.

