#### a model problem
We consider a regular domain ```Ω ⊂ Rd``` (d = 2,3), filled with a linear isotropic elastic material. This body is clamped on a part ```ΓD ⊂ ∂Ω``` of its boundary, and is submitted to body forces **f**, as well as to traction loads **g**, applied on a part ```ΓN ⊂ ∂Ω``` disjoint from ```ΓD```. The remaining, traction-free region ```Γ:=∂Ω\(ΓD ∪ ΓN )``` is called the free boundary of ```Ω```.

The deformation of the body ```Ω``` is the unique solution ```u``` to the linear elasticity system:

    −div(Ae(u)) = f on Ω,                   f are body forces applied on the shape
              u = 0 on ΓD,                  ΓD⊂∂Ω is a clamping region
         Ae(u)n = g on ΓN,   (1)   where    g are surface loads applied on a subset ΓN⊂∂Ω
         Ae(u)n = 0 on Γ,                   Γ ⊂ ∂Ω is traction-free

where ```e(u) := (∇u^t+∇u)/2``` is the linearized strain tensor, and **n** is the unit normal vector to ```∂Ω```, pointing outward ```Ω```. The mechanical model uses also the stress tensor **A** which is related to ```e(u)``` by Hooke’s law
    
    Ae(u) = 2μe(u) + λ tr(e(u)) I

where ```λ``` and ```μ``` are the Lamé coefficients of the material.

Equation (1) can be also written in terms of the modulus of elasticity (Young modulus) ```E``` and the Poisson ratio (contraction ratio) ```ν```. These constants are related to ```λ``` and ```μ``` via

    E = μ (3λ + 2μ) / (λ+μ)        ν = λ / 2(λ+μ)
    λ = Eν / ((1+ν)(1-2ν))         μ = E / (1+ν)

If ```ΓD = ∅``` (resp. ```ΓN = ∅```), the boundary value problem (2) is called a pure traction (resp. pure displacement) problem.

##### a pure displacement problem
Suppose we like to solve problem (1) in a 2d domain discretized by a mesh ```Th```. 

We consider a square plate fixed at its bottom side and we prescribe a displacement field ```u``` at each vertex on its top side. 
![testcase1](https://cloud.githubusercontent.com/assets/11386916/12532163/0c38b0b8-c20d-11e5-8557-fe4c75bc6203.png)

###### results