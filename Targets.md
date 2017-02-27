# Targets

Now using [Loopy](Loopy), we can target a reasonable set of architectures
without too much effort.

## C / OpenMP

For non-AVX CPUs without an OpenCL implementation or hosts without anything
but a C compiler.

We should explore especially the OpenMP SIMD clauses, where they work well or
not across compilers, 

GCC 6.3 for example generates AVX512 instructions for SIMD declared functions
which is great, but it does so even for `-march=native` on architectures not
having that instruction set.

What compilers are we using?

- GCC 6 is free and does good job for CPUs
- PGI (subsidiary of NVIDIA) appears to be the biggest pusher for OpenACC, do we have access?

On Jureca we have:
- GCC 5.3.0 
- Intel 2016.4.258
- PGI 16.9	      

On Julia we have:
- gcc/6.1.0  
- Intel

On Juron we have:  
- pgi/16.10 
- gcc/6.3.0


### ISPC

Intel's ISPC allows fine grained control over SIMD vectorized parallelism
and multicore parallelism. It targets mainly Intel architectures, and should
especially useful for Xeon Phi.

### OpenCL

OpenCL is a good choice where drivers are available. 

- MacOS always has OpenCL 1.1 avail, OK
- Intel CL for Core/Xeon CPUs, Linux & Windows, quite good
- NVIDIA CL w/ CUDA Driver, OK
- AMD APP SDK, provides CL for older CPUs, also OK

Notable exceptions (why u no cl?)

- POWER8
- Xeon Phi

