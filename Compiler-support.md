| vendor | Fortran compiler | C compiler | Module output directory | Module include directory | OpenMP | Free for OSS |
| --- | --- | --- | --- | --- | --- | --- |
| [Gnu](https://gcc.gnu.org/wiki/GFortran) | `gfortran` | `gcc` | `-J` | `-I` | `-fopenmp` | ✔️  |
| [IntelLLVM](https://www.intel.com/content/www/us/en/developer/tools/oneapi/fortran-compiler.html) oneAPI | `ifx` | `icx` | `-module` | `-I` | `-qopenmp` | ✔️  |
| [NVIDIA](https://docs.nvidia.com/hpc-sdk/index.html) | `nvfortran` | `nvc` | `-module` | `-I` | `-mp` | ✔️  |
| LLVM flang | `flang` | `clang` | `-module` | `-I` | `-mp` | ✔️  |
| [LFortran](https://lfortran.org/) | `lfortran` | \-\-\- | ?   | ?   | ?   | ✔️  |
| [Lahey/Fujitsu](https://www.lahey.com/) | `lfc` | ?   | `-M` | `-I` | `-openmp` | ?   |
| [NAG](https://www.nag.com/content/nag-fortran-compiler) | `nagfor` | ?   | `-mdir` | `-I` | `-openmp` | ❌   |
| Cray | `crayftn` | `craycc` | `-J` | `-I` | `-homp` | ❌   |
| [IBM OpenXL](https://www.ibm.com/support/pages/ibm-open-xl-fortran-aix-and-xl-fortran-aix-documentation-library) | `xlf` | ?   | `-qmoddir` | `-I` | `-qsmp` | ✔️  |
| Oracle/Sun | ?   | ?   | `-moddir=` | `-M` | `-xopenmp` | ?   |
| [Silverfrost](https://www.silverfrost.com/) FTN95 | `ftn95` | ?   | ?   | `/MOD_PATH` | ?   | ?   |
| Elbrus | ?   | `lcc` | `-J` | `-I` | `-fopenmp` | ?   |
| [OpenWatcom](https://github.com/open-watcom/open-watcom-v2) (F77) | `wfl386` | | | | | ✔️ |

## Discontinued compilers

Note: Intel legacy (icc, icl, ifort) are discontinued ~ 2023 per Intel. 
They are replaced by IntelLLVM (icx, ifx).

| vendor | Fortran compiler | C compiler | Module output directory | Module include directory | OpenMP | Free for OSS |
| --- | --- | --- | --- | --- | --- | --- |
| Intel legacy | `ifort` | `icc` | `-module` | `-I` | `-qopenmp` | ✔️  |
| Intel legacy (Windows) | `ifort` | `icl` | `/module:path` | `/I` | `/Qopenmp` | ✔️  |
| [PGI](https://www.pgroup.com/support/release_archive.php) | `pgfortran` | `pgcc` | `-module` | `-I` | `-mp` | ✔️  |
| Hewlett Packard | ?   | ?   | ?   | ?   | ?   | ❌ |
| Watcom | ?   | ?   | ?   | ?   | ?   | ❌ |
| PathScale | ?   | ?   | `-module` | `-I` | `-mp` | ❌ |
| G95 | ?   | ?   | `-fmod=` | `-I` | `-fopenmp` | ✔️ |
| Open64 | ?   | ?   | `-module` | `-I` | `-mp` | ❌ |
| Unisys | ?   | ?   | ?   | ?   | ?   | ❌ |