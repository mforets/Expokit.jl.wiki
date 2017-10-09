## `padm`

 
```julia
julia> padm_check(sprandn(5000, 5000, 0.0001))
elapsed time: 9.211781884 seconds # using padm
elapsed time: 56.380503341 seconds # using expmv(full(..))
# the first two numbers are the elapsed time
# the third one is the norm of the difference between the results 
(9.211781884, 56.380503341, 2.6447483976205144e-15) 
```