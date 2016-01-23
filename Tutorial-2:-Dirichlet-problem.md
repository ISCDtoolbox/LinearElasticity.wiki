#### a model problem
We consider a regular domain ```Ω ⊂ Rd``` (d = 2,3), filled with a linear isotropic elastic material with Hooke’s law **A**:

    ∀ξ ∈ S(Rd), Aξ = 2μξ + λtr(ξ),

where ```S(Rd)``` is the set of real d×d symmetric matrices, and _λ_ and _μ_ are the Lamé coefficients of the material.

This body is clamped on a part ```ΓD ⊂ ∂Ω``` of its boundary, and is submitted to body forces **f**, as well as to traction loads **g**, applied on a part ```ΓN ⊂ ∂Ω``` disjoint from ```ΓD```. The remaining, traction-free region ```Γ:=∂Ω\(ΓD ∪ ΓN )``` is called the free boundary of ```Ω```.

The deformation of the body ```Ω``` is the unique solution ```u ∈ H1(Ω)``` to the linear elasticity system:

    −div(Ae(u)) = f on Ω,                   f are body forces applied on the shape
              u = 0 on ΓD,                  ΓD⊂∂Ω is a clamping region
         Ae(u)n = g on ΓN,      where       g are surface loads applied on a subset ΓN⊂∂Ω
         Ae(u)n = 0 on Γ,                   Γ ⊂ ∂Ω is traction-free

here, ```e(u):= (∇u^t+∇u)/2``` is the linearized strain tensor, and **n** is the unit normal vector to ```∂Ω```, pointing outward ```Ω```.