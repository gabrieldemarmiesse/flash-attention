# Adastra user documentation

Warning

TO READ BEFORE CONTINUING: Know that the documentation is always a work in progress and it may be slightly behind, or slight in advance of the current state of the machine. Do **not** forget to check the Known issues. No LLM is involved in the creation of this documentation (except for the virtual assistant).

Note

The CINES High Performance Computing (HPC) support team remains open and available for support. Users should follow normal support procedures when reporting issues or requesting help. Consider the guidelines for Contacting CINES.

Ask for help by opening a ticket using one of the two following options:

- Emailing us at svp@cines.fr;
- Using this GUI.

Note

The documentation is meant to be complete. If you find it too long, rely on the virtual assistant and ask it to summarize it for you. Also, you can use the search bar on your left.

The manual can be seen as a relaxed specification of the product, it should describe in great detail what the user sees, and as such, it is the main product of CINES. The style must be precise, complete and accurately detailed. The definition must repeat the essentials yet all definitions must agree. This tend to make manual dull reading but precision is more important than liveliness. “The ideas are those of about ten men, but the casting of those decisions into prose specifications must be done by only one or two, if the consistency of prose and product is to be maintained” (from The Mythical Man-Month by Fred Brooks).

This document is intended as a reference for the CINES’ computing community: les Chercheurs CalCulant au Cines (C4). However, we are still far from the level of completion mentioned above. We welcome comments on missing information, technical and typographical errors, etc..

Some explicit requirements to follow this documentation is a basic understanding of the Unix-like shell, of the Bash implementation and of the environment variable concept; you may find learning material here.

A big problem with much documentation is that you often need to know the content before, so you can make sense of it when read. It’s a very good aide-mémoire, but if you don’t know what you’re doing or what you are looking for, it’s pretty much useless.

Because it would be better to teach a man to fish instead of feeding him fish everyday we do not want to reduce our user to read a *monkey see monkey do* documentation (imitating something is not enough to really understand). This document tries to respect your time, to avoid repeating itself, to not be too verbose while still bringing real value and insights.

You may benefit from reading the documentation linearly, but assuming you know what to look for, you should make use of the search bar functionality or the left-hand side.

This document was last updated: Friday, 10 April 2026 14:47:18 +0000.

## User policies

- `User policy governing the use of computer resources of CINES`;
- `User policy governing the use of the RENATER network`;
- `Modalités d'accès aux ressources nationales`.

## Table of contents

- Adastra quick start
  - Get started in video
  - How to ask for help
  - Registering an account
  - Connecting to Adastra
  - Transferring sources to Adastra
  - The module environment
  - Compiling code
  - Running a compute job
  - Submitting a job

- Adastra’s architecture
  - System overview
  - Adastra’s hardware
  - Adastra partitions summary
  - Adastra accelerated (MI250X) nodes
    - Theoretical Flop performance
    - Memory and throughput
    - Architecture and interconnect
  - Adastra accelerated (MI300A) nodes
    - Theoretical Flop performance
    - Memory and throughput
    - Architecture
  - Adastra scalar nodes (GENOA)
    - Theoretical Flop performance
    - Memory and throughput
    - Architecture
  - The preprocessing and postprocessing nodes (HPDA)
  - System interconnect
  - Operating system
  - File systems
  - How many hours to ask for

- Accessing Adastra
  - Account opening
  - Connecting
    - X11 forwarding
    - Proxy
  - Login unique
    - Listing the environment variables and their value
    - Listing associated projects
    - Switching project
  - Layout of common files and directories
    - `.bashrc` file
    - `.ssh` directory
    - `.Xauthority` file
- Programming environment
  - Module, why and how
    - General usage
    - Looking for a specific module or an already installed software
  - CrayPE basics
  - Changing CrayPE version
  - Cray compiler wrapper
  - Default libraries
  - `PrgEnv` and compilers
  - `PrgEnv` mixing and subtleties
  - Mixing `PrgEnv` and toolchain
  - Targeting an architecture
  - Intra-process parallelization technologies
    - For **C/C++** codes
    - For **Fortran** codes
  - Some wrapper, preprocessor definitions, compiler and linker flags
    - Flags conversion for Fortran program
    - Vectorizing for GCC and Clang based compilers
    - Intel LLVM’s defaults
    - Debugging with `crayftn`
    - Debugging with `gfortran`
    - Making the Cray wrappers spew their implicit flags
    - `crayftn` optimization level details
    - AOCC flags
    - Understanding your compiler
    - Advanced tips and flags and environment variable for debugging
- Job submission
  - The SLURM batch scheduler and job launcher
  - Batch scripts
    - Shared mode
  - Common SLURM submission options
  - Resource consumption and charging (accounting)
    - Shared mode vs exclusive mode
    - Shared mode charging formula
  - Quality Of Service (QoS) queues
  - `srun`
  - Interactive jobs
  - Small job
    - Allocating a single GPU
    - Packing
  - Chained job
  - Job array
  - Other common SLURM commands
  - Sequential SLURM steps in a SLURM allocation
  - Embarrassingly parallel SLURM steps in a SLURM allocation
  - Embarrassingly parallel tasks in a SLURM step
  - Job state
  - Job reason codes
  - Monitoring and modifying batch jobs
    - `scancel`: Cancel or signal a job
    - `squeue`: View the job queue
    - `sacct`: Get job accounting information
    - `scontrol show job`: Get Detailed Job Information
    - Obtaining the energy consumption of a job
    - GPU frequency capping
  - Coredump files

- Data storage and transfers
  - Data and storage
    - Accessing the storage areas
    - Additional storage characteristics
    - Data storage good practices
    - Datasets
  - Data policies
    - Quotas
    - Purge
    - Data retention
    - Retrieving from backups
    - Archives on STORE
  - Data transfer
    - Between Adastra filesystems
    - Between CINES and your laboratory
    - Between computing site (CCFR)
    - Tools to transfer Data
    - Chaining `wdcp` data transfer and job

- Data visualization and analytics
  - Accessing the HPDA hardware
    - SLURM reservation
    - Remote desktop
  - HPDA related software

- Adastra’s software stack
  - CINES software stack
    - Introduction
    - Basic tools and libraries
    - Extensible software stacks
    - Using the CINES software stack
    - Advanced module mixing
  - CINES Spack module catalog
    - Currently in production or deprecated products
    - Currently archived products
  - Spack-user : Using pre-configured Spack installation on Adastra
    - Getting started
    - Available Preconfigured Compilers
    - Troubleshooting
    - Limitations
    - Recommendations
    - Further reading
  - Tools
    - CINES Spack modules
    - Building software
    - Conda
    - Debugging
    - Julia
    - Jupyter
    - Linker, assembly, ABI
    - Monitoring
    - ParaView & VTK
    - Profiling
    - Python
    - R (project)
    - Trivia
  - Libraries & toolchains
    - CINES Spack modules
    - Example script for CINES Spack modules libraries
    - Apex
    - BLAS, LAPACK & ScaLAPACK
    - Boltz
    - C++ standard parallelization (STDPAR)
    - Deepspeed
    - Flash attention (v1/v2)
    - HDF5
    - LLVM & GCC toolchain
    - Low level primitives
    - MIOpen
    - MPI
    - OpenCL
    - OpenMP
    - PyTorch
    - RCCL
    - ROCm
    - Sycl
    - The `transformers` & `datasets` libraries
    - vLLM
  - Containers
    - Available containers
    - Using a container
  - Simulation software scripts and tips
    - CINES software stack
    - Other simulation softwares

- Porting & optimization
  - Porting to GPU
    - GPUs, pros and cons
    - Available programming technologies
    - Minimal viable speedup
    - Porting process
  - Performance tuning and monitoring
    - Proper binding, why and how
    - Proper pinning, why and how
    - Scalar (CPU) vs vectorial (GPGPU)
    - GPU specific

- External documentation and training resources
  - Software engineering
    - Algorithm and generic programming
    - Code quality
    - The C and C++ languages
    - Floating point computation
    - Concurrency for parallel software
    - Compiler infrastructure
    - Generating (pseudo) random numbers
    - CPU programming
    - GPU programming
    - Notions of debugging
    - A note on benchmarks
    - The Bash Unix shell
    - On the issues encountered in software engineering
    - Network programming, distributed and shared memory abstractions
    - Choosing a license
  - Hardware for HPC
    - Fast forward program
    - Large GPU die issues
    - MI300A
  - Other
    - Similar HPC systems’ documentation
    - Standards
    - Quantic

- FAQ & known issues
  - FAQ
  - Known issues

- Machine status
  - Adastra’s logbook
  - MI250 partition status
  - MI300 partition status
  - GENOA partition status
  - HPDA partition status

- CINES virtual assistant

- Adastra Update - Changelogs
  - New Features and Important Changes
    - HPE Supported Versions
    - Non-functional LAMMPS Versions
    - OpenCL Modules
    - ROCm Version Compatibility with CPE/25.09
    - MPICH Versions < 8.1.28
    - Graphics Libraries on Login Nodes
    - Deployment of CINES Software Stack (develop) 5.0.0
    - Additional Information
    - HPE Documentation
    - Migration Support

- Contacting CINES
