Some techniques to discuss and employ. Different techniques may be applicable
for different use cases, 

1. Single simulation
2. Parallel parameter sweep
3. Log probability evaluation (for parameter inference)

## Specialize

TVB allows free combination of time-stepping integration scheme and neural mass
model, as well as history and coupling function, with the runtime cost of
temporaries and extra function calls. It would be useful to either by-hand or
by compiler templates to remove this cost, having specialized code per
combination.

## Neural mass model derivatives / diffusion coefficients

In TVB, this is done with arrays of shape `(..., n_svar, n_node, n_mode)`.
Unfortunately, this isn't very friendly to SIMD instructions. Better would be
`(..., n_svar, n_mode, n_node)` so that data to which the same expression will
be computed are linear in memory. Even better is `(..., n_node / chunk_size,
n_svar, n_mode, chunk_size)` where `chunk_size` is the SIMD vector width (min 8
for AVX2, min 32 for CUDA), because it minimizes access to global memory.

For example, the Jansen-Rit model has 6 state variables. Ignoring noise, we
compute a complex R^6 -> R^6 function per node in the network. Taking advantage
of SIMD for AVX2, this will be a R^48 -> R^48.

For most cases, models can be implemented in chunked fashion using homogeneous
parameters: most simulations do not vary parameters per node and those that do
vary even multiple parameters per node usually use a handful of points in
parameter space corresponding to different dynamical regimes.  At runtime,
nodes with same dynamical regime can be grouped into a chunk, while parameters
are free to vary across chunks.

## History

Implementation of time delays can be optimized in a number of ways, 

1. don't use ring buffer, assume flat and realloc as required (avoid all those integer modulos)
1. use sparse evaluation of delays
1. resample state at lower frequency internally
1. interpolate when querying to further lower sampling frequency
1. step nodes as far as possible in time given delays
1. if distributed, replicate nodes across hosts to raise effect min delay
1. use `chunk_size` samples to lower overhead of lookup
1. blocked approach as in matrix multiplication

In use case of parallel param sweep or inference, aligned access is much
easier.  In case of single simulation, less is possible, so the history kernel
might achieve higher throughput by doubling up on threads per core, to improve
memory use, though in practice (e.g. `sim515k.py`) the cost is memory bound
(hypothesis) in the same way as a sparse matrix vector multiplication by
effectively random memory access.

## Targets

Now using [Loopy](Loopy), we can target a reasonable set of architectures
without too much effort.

### C / OpenMP

For non-AVX CPUs without an OpenCL implementation or hosts without anything
but a C compiler.

We should explore especially the OpenMP SIMD clauses, where they work well or
not across compilers, 

GCC 6.3 for example generates AVX512 instructions for SIMD declared functions
which is great, but it does so even for `-march=native` on architectures not
having that instruction set.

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


## Issues to keep in mind

### False sharing

cf [Intel page](https://software.intel.com/en-us/articles/avoiding-and-identifying-false-sharing-among-threads)

Occurs when two or more threads (e.g. OpenMP threads for `#pragma omp parallel for`) modify data on the same cache line.  In cases where that might happen, it be preferable to allocate structures aligned on cache line size (?), ensuring that if two threads work on adjacent blocks, they are guaranteed to have distinct cache lines.
