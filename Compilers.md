What compilers are we using?

- GCC 6 is free and does good job for CPUs
- PGI (subsidiary of NVIDIA) appears to be the biggest pusher for OpenACC, do we have access?

On Jureca we have:
Compiler	        MPI	       CUDA	        Math libraries
GCC 5.3.0       	ParaStationMPI 5.1.5-1	 	OLF 2016a1   
Intel 2016.2.181	ParaStationMPI 5.1.5-1	 	MKL 11.3.2-181
Intel 2016.2.181	ParaStationMPI 5.1.5-1-mt2	MKL 11.3.2-181
Intel 2016.2.181	IntelMPI       5.1.3.181    	MKL 11.3.2-181
GCC 4.9.3       	MVAPICH2       2.2b-GDR     	7.5.18	OLF 2016a1
Intel 2015.3.187	MVAPICH2       2.2b-GDR     	7.5.18	MKL 11.3.2-181
PGI 16.3	        MVAPICH2       2.2b-GDR     	7.5.18	MKL 11.3.2-181

On Julia we have gcc/6.1.0 and Intel.
On Juron we have  pgi/16.10 and gcc/6.3.0