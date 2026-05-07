# Adastra quick start

## Get started in video

A series of introductory videos (in French) is available on Canal U, the audiovisual platform for higher education and research. These videos walk you through the essential steps to get started on Adastra:

1. Overview of the machine
2. Accessing Adastra
3. The Adastra software environment
4. Job manager
5. HPC application containers on Adastra

## How to ask for help

You can always ask you questions at svp@cines.fr. We recommend that you follow the “asking for help” tips listed in this document.

## Registering an account

We recommend that you follow this document. In case you want to submit a new research project instead of simply joining an already existing one, things can get more involved and we recommend that you contact your Comité Thématique (CT) representative.

## Connecting to Adastra

We will refer to `<login>` as the username used to log on Adastra.

- If you are running Windows, launch an SSH client (like PuTTy) and connect to the Adastra address: `adastra.cines.fr`. In Putty’s settings: `Connection/SSH/X11` check the `Enable X11 forwarding` box.
- If you are on Linux, open a terminal, and connect to Adastra like so:

```
$ ssh -X <login>@adastra.cines.fr
```

Your terminal’s working directory now points to your home directory and you can now enter commands which will execute on a **login** node. On Adastra you will find login nodes on which you are to compile and submit tasks to the hundreds of **compute** nodes. The way a user can be attached to multiple project (DARI allocation) is handled using the concept of login unique.

More details in:

- Connecting;
- Login unique;
- Layout of common files and directories.

## Transferring sources to Adastra

If possible, use something like Gitlab or Github.

If the IP address of your Git repository is **not** authorized by Adastra’s firewall, you may ask svp@cines.fr to fix that for you. Else:

- Under Windows: use an SFTP solution such as FileZilla.
- Under Unix like, you can use FileZilla or the following command:

```
me@lab:~$ scp -r local_dir <login>@adastra.cines.fr:~/my_adastra_path
```

More details in:

- Accessing the storage areas;
- Quotas;
- Tools to transfer Data.

## The module environment

Adastra uses modules to expose softwares. If you want to use prebuilt simulation software please refer to these documents Using the CINES software stack, Simulation software scripts and tips and CINES Spack module catalog.

If you want to compile your own code, you might benefit from reading theses documents: CrayPE basics, Libraries & toolchains

A typical environment for the GENOA (CPU) partition looks like that:

```
$ module purge
$ # A CrayPE environment version
$ module load cpe/24.07
$ # An architecture
$ module load craype-x86-genoa
$ # A compiler to target the architecture
$ module load PrgEnv-cray
```

## Compiling code

For **CPU** compilations:

> - C/C++ codes can rely on `PrgEnv-gnu`, `PrgEnv-aocc` or `PrgEnv-cray`;
> - Fortran codes can rely on `PrgEnv-gnu`, `PrgEnv-cray` or `PrgEnv-intel`.

Note

If you target the Genoa CPUs, **you must ensure** that the GCC version is more recent or equal to `gcc/13.2.0`.

For **GPU** compilations:

- C/C++ codes can rely `PrgEnv-amd`, `PrgEnv-cray` or potentially `PrgEnv-gnu` with `rocm`;
- Fortran codes can rely `PrgEnv-cray` (required for OpenMP target/OpenACC + Fortran).

More details in this document.

Assuming the environment above (for the GENOA partition), you would compile a hello world program like so:

```
#include <mpi.h>

#include <iostream>

int main(int argc, char ** argv) {
    ::MPI_Init(&argc, &argv);

    std::cout << "Hello world\n";

    ::MPI_Finalize();

    return 0;
}
```

```
$ CC -O3 -Wall hello_world.cpp -o hello_world
```

Note

The MPI library is implicitly linked.

Example compilation using CMake are given here in CMake examples.

More details in:

- Programming environment.

## Running a compute job

Assuming the build above, you could submit a job onto the GENOA partition, using SLURM:

```
$ srun --account=<account_to_charge> \
      --job-name="hello_world" \
      --constraint=GENOA \
      --nodes=1 \
      --exclusive \
      --time=1:00:00 \
      --ntasks-per-node=24 \
      --cpus-per-task=8 \
      --threads-per-core=1 \
      -- ./hello_world
srun: job 548214 queued and waiting for resources
srun: job 548214 has been allocated resources
Hello world
Hello world
Hello world
Hello world
...
```

Note

Here we use `srun` as shortcut for allocating and submitting work. This is but an example, not the recommend way. In practice you should use proper batch scripts.

Warning

The *scratch* storage area is cleaned up of old file on a regular basis.

More details in:

- Job submission.

## Submitting a job

When running real world cases, we prefer using the concept of scheduled job. It consist in specifying, in a script, a list of statements to execute at a later time, when the compute resources are available. The above mentioned `srun` command would be expressed in a file named `job.sh` like so:

```
#!/bin/bash
#SBATCH --account=<account_to_charge>
#SBATCH --job-name="hello_world"
#SBATCH --constraint=GENOA
#SBATCH --nodes=1
#SBATCH --exclusive
#SBATCH --time=1:00:00

# # With    HyperThreading (SMT), 192 cores and 384 hardware threads.
# srun --ntasks-per-node=24 --cpus-per-task=16 --threads-per-core=2 -- ./hello_world
# Without HyperThreading (SMT), 192 cores and 192 hardware threads.
srun --ntasks-per-node=24 --cpus-per-task=8  --threads-per-core=1 -- ./hello_world
```

You can schedule the task for later execution like so:

```
$ sbatch job.sh
```

If and only if you need **less** than a whole node worth of compute resources, you can use the following script showing an example job of 20 tasks each associated to 1 core. We call that shared mode as you share a node with other users.

```
#!/bin/bash
#SBATCH --account=<account_to_charge>
#SBATCH --job-name="hello_world"
#SBATCH --constraint=GENOA
#SBATCH --nodes=1
# #SBATCH --exclusive # Shared !
#SBATCH --ntasks-per-node=20
#SBATCH --cpus-per-task=2
#SBATCH --threads-per-core=2
#SBATCH --time=1:00:00

# # With    HyperThreading (SMT), 20 cores and 40 hardware threads.
# srun --ntasks-per-node=20 --cpus-per-task=2 --threads-per-core=2 -- ./hello_world
# Without HyperThreading (SMT), 20 cores and 20 hardware threads.
srun --ntasks-per-node=20 --cpus-per-task=1 --threads-per-core=1 -- ./hello_world
```
