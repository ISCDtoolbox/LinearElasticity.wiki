The linear elastic problem for static equilibrium of a homogeneous isotropic shape Ω ⊂ Rd under the assumption of small deformations and strains reads:   
_find the symmetric stress tensor ```σ = [σ_ij]``` and the displacement vector ```u = [u_i]```, such that_

    −∇·σ = f,              in Ω  (1a)
       σ = 2με(u)+λ(∇·u)I, in Ω  (1b)
       u = 0,              on ΓD (1c)
     σ·n = g,              on ΓN (1d)

Here, **f** is a given body force, and **g** a given traction load acting along a segment ```ΓN``` of the boundary, which has outward unit normal **n**. Along the rest of the boundary ```ΓD``` the body is clamped and can not be displaced. The elastic properties of the body are governed by the positive constants **λ** and **μ** called the Lamé coefficients.

#### a model problem
We consider a regular domain ```Ω ⊂ Rd```###  (d = 2,3), filled with a linear isotropic elastic material with Hooke’s law **A**:

    ∀ξ ∈ S(Rd), Aξ = 2μξ + λtr(ξ),

where ```S(Rd)``` is the set of real d×d symmetric matrices, and _λ_ and _μ_ are the Lamé coefficients of the material.

This body is clamped on a part ```ΓD ⊂ ∂Ω``` of its boundary, and is submitted to body forces **f**, as well as to traction loads **g**, applied on a part ```ΓN ⊂ ∂Ω``` disjoint from ```ΓD```. The remaining, traction-free region ```Γ := ∂Ω \ (ΓD ∪ ΓN )``` is called the free boundary of ```Ω```.

The deformation of the body ```Ω``` is the unique solution ```u ∈ H1(Ω)``` to the linear elasticity system:

    −div(Ae(u)) = f on Ω,                   f are body forces applied on the shape
              u = 0 on ΓD,                  ΓD⊂∂Ω is a clamping region
         Ae(u)n = g on ΓN,      where       g are surface loads applied on a subset ΓN⊂∂Ω
         Ae(u)n = 0 on Γ,                   Γ ⊂ ∂Ω is traction-free

here, ```e(u) := ∇uT + ∇u  /2``` is the linearized strain tensor, and **n** is the unit normal vector to ```∂Ω```, pointing outward ```Ω```.