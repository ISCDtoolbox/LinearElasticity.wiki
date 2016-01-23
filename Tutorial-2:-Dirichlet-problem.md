#### a model problem
We consider a regular domain ```Ω ⊂ Rd``` (d = 2,3), filled with a linear isotropic elastic material with Hooke’s law **A**:

    ∀ξ ∈ S(Rd), Aξ = 2μξ + λtr(ξ),    (1)

where ```S(Rd)``` is the set of real d×d symmetric matrices, and ```λ``` and ```μ``` are the Lamé coefficients of the material.

Equation (1) can be also written in terms of the modulus of elasticity (Young modulus) ```E``` and the Poisson ratio (contraction ratio) ```ν```. These constants are related to ```λ``` and ```μ``` via

    E = μ (3λ + 2μ) / (λ+μ)        ν = λ / 2(λ+μ)
    λ = Eν / ((1+ν)(1-2ν))         μ = E / (1+ν)

This body is clamped on a part ```ΓD ⊂ ∂Ω``` of its boundary, and is submitted to body forces **f**, as well as to traction loads **g**, applied on a part ```ΓN ⊂ ∂Ω``` disjoint from ```ΓD```. The remaining, traction-free region ```Γ:=∂Ω\(ΓD ∪ ΓN )``` is called the free boundary of ```Ω```.

The deformation of the body ```Ω``` is the unique solution ```u ∈ H1(Ω)``` to the linear elasticity system:

    −div(A e(u)) = f on Ω,                   f are body forces applied on the shape
               u = 0 on ΓD,                  ΓD⊂∂Ω is a clamping region
         A e(u)n = g on ΓN,      where       g are surface loads applied on a subset ΓN⊂∂Ω     (2)
         A e(u)n = 0 on Γ,                   Γ ⊂ ∂Ω is traction-free

here, ```e(u) := (∇u^t+∇u)/2``` is the linearized strain tensor, and **n** is the unit normal vector to ```∂Ω```, pointing outward ```Ω```.

If ```ΓD = ∅``` (resp. ```ΓN = ∅```), the boundary value problem (2) is called a pure traction (resp. pure displacement) problem.

##### a pure displacement problem

