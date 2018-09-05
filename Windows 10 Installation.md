It is probably appropriate to start this section with a warning: Windows is not the easiest environment in which to work with the Gadgetron. As indicated in [[List of Dependencies]], the Gadgetron relies on multiple external libraries. Many of those libraries are not available as easy install packages and must be compiled separately. If you are uncomfortable setting up development tools on Windows, or if you are just looking for a fast and easy way to get started with the Gadgetron, we recommend installing on Ubuntu Linux - possibly using a virtual machine inside Windows (see [[Linux Installation]]).

Windows users necessary to be familiar with CMake and Git operations. Tutorial here only show the steps for release build.

The following is a list of steps we have used to install the Gadgetron on a clean Windows 10 (64-bit) machine. 

**Take care on the version numbers**

### Install Visual Studio 2015

### Install CUDA 9.0/CULA (optional, but required for GPU support).

Download [Cuda 9.0 drivers/toolkit](https://developer.nvidia.com/cuda-90-download-archive?target_os=Windows&target_arch=x86_64&target_version=10&target_type=exenetwork).
Install CUDA 9.0 (i.e. cuda_9.0.176_win10_network.exe or cuda_9.0.176_win10.exe)
Install [cula_dense_free_R16a-windows.exe](http://www.culatools.com/downloads/dense).
Assuming CULA was installed in `C:\Program Files\CULA\R16`, add `C:\Program Files\CULA\R16\bin64` to your `PATH` environment variable.

### Install CMake
Download [CMake Windows GUI](https://cmake.org/files/v3.12/cmake-3.12.1-win64-x64.msi).
Install CMake according to installer instructions.

### Install Perl
We recommend to use [Strawberry Perl](http://strawberryperl.com/).
Install Perl according to installer instructions.
Please ensure that `perl.exe` is under system path.

### Install Python
Regrettably, the off-the-shelf Python header files cannot be compiled in debug mode on Windows. This enforces the Gadgetron framework to be compiled in release mode only if you enable the Python components.

[Anaconda](https://www.anaconda.com/download/) is a Python distribution with most Gadgetron required dependencies.

### Create a folder for external libraries, say `C:\Libraries`.
Source codes and compiled files should stored in same directory for convenience.
i.e. All git clone command should work under `C:\Libraries`

### CMake basics
1. Open CMake GUI
2. Press `Browse Source...` to select folders contain `CMakelists.txt` of the associated project
3. Press `Browse Build...` to select directory your build files wants to work on. For convenience you may set as `<source-folder>/build`. 
4. Press `Configure` and select generator to `Visual Studio 14 2015 Win64`
5. Change the essential settings
6. Press `Configure` again to apply changes
7. Press `Generate` to generate project
8. Press `Open Project` and start compile

- Note: It is recommended to install the project to `<source-folder>/install`, but not a mandatory step. To build INSTALL, you need to right click on `INSTALL` project of solution explorer in MSVC, then press `BUILD`.

### Install FFTW3
1. `git clone https://github.com/FFTW/fftw3.git`
2. Configure CMake with following:
    ```
    - BUILD_SHARED_LIBS = TRUE
    - BUILD_TESTS = FALSE (optional)
    ```
3. Generate
4. Comment out following sentences:

    In `<FFTW3_ROOT>/rdft/conf.c`
    ```
    X(solvtab_exec)(X(solvtab_rdft_r2cf), p);
    X(solvtab_exec)(X(solvtab_rdft_r2cb), p);
    X(solvtab_exec)(X(solvtab_rdft_r2r), p);
    ```
    In `<FFTW3_ROOT>/dft/conf.c`
    ```
    X(solvtab_exec)(X(solvtab_dft_standard), p);
    ```
5. Build
6. Configure CMake again with
    `- ENABLE_FLOAT (check)`
7. Generate and Build again

### Install ACE
1. Download ACE for windows [here](http://download.dre.vanderbilt.edu/previous_versions/ACE-6.5.1.zip)
2. Unpack ACE
3. Add `config.h` in `<ACE_ROOT>/ace/` with the following content:
    ```C++
    //We are on Windows
    #include "ace/config-win32.h" 

    //This ensured that INLINE settings 
    //do not vary between Debug and Release modes
    #define ACE_NO_INLINE 
    ```
4. Open the `<ACE_ROOT>/ACE_vc14.sln` in the source code archive
5. Set build type to `Release` and `x64`
6. Build

### Install MKL
Compilation for LAPACK in Windows is difficult due to lack of Fortran compiler that compatible with MSVC and CMake. It is much easier to use MKL for CPU BLAS computations. MKL has been tested to work on AMD Ryzen CPUs.
1. Download MKL for Windows [here](https://software.intel.com/en-us/mkl)
2. Install MKL with Intel(R) 64 architecture 

### Install OpenBLAS
1. `git clone https://github.com/xianyi/OpenBLAS.git`
2. Configure CMake with default values
3. Generate and Build

### Install the latest Boost release

We recommend using the precompiled binaries from [Boost C++](https://sourceforge.net/projects/boost/files/boost-binaries/)

Just install everything, you might need other components later.

### Install HDF5
You will need the HDF5 library and HDFView application to view data files used by the Gadgetron
1. `git clone https://github.com/live-clones/hdf5.git`
2. Configure CMake with following:
    ```
    - BUILD_SHARED_LIBS = TRUE
    - HDF5_BUILD_CPP_LIB = TRUE
    - HDF5_BUILD_HL_LIB = TRUE
    ```
3. Generate and Build

### Install sphinx_bootstrap_theme

Sphinx is the HTML documentation generation for ISMRMRD, which is mandatory in ISMRMRD build

1. Make sure that you have installed Anaconda
1. Press `Start` and type `cmd`
2. Type `pip install sphinx_bootstrap_theme` in the console

### Install the ISMRM Raw Data format (ISMRMRD)

Detailed instructions are available at (<http://ismrmrd.github.io>).    

From a git bash shell:

    cd C:\Libraries
    git clone https://github.com/ismrmrd/ismrmrd
    cd ismrmrd/
    mkdir build
    cd build/
    cmake-gui.exe

Last command will open CMake's graphical user interface. Hit the configure button and deal with the dependencies that CMake is unable to find. Hit configure again and repeat the process until CMake has enough information to configure. Once the configuration is complete, you can hit generate to generate a Visual Studio project, which you can open and use to build ISMRMRD.

A few CMAKE variables are needed (assuming you have install previous projects in `C:/Libraries/<source-folder>/install`):

    - HDF5_DIR = C:/Libraries/hdf5/install/cmake/hdf5
    - HDF5_C_LIBRARY = C:/Libraries/hdf5/install/lib/hdf5.lib
    - HDF5_C_INCLUDE_DIR = C:/Libraries/hdf5/install/lib//include
    - BOOST_INCLUDE_DIR = C:/Libraries/boost/boost_1_65_1 (folder name may vary according to your boost version)
    - FFTW3F_LIBRARY = C:/Libraries/fftw3/install/fftw3f.lib
    - FFTW3_INCLUDE_DIR = C:/Libraries/fftw3/include

Note: use the '/' instead of '\'

Configure, Generate and Build

### Download and compile the Google Test if you want to use the unit test framework. <https://code.google.com/p/googletest/downloads/detail?name=gtest-1.7.0.zip>

Unzip the gtest-1.7.0.zip to C:/Libraries/gtest-1.7.0
    
    cd C:/Libraries/gtest-1.7.0
    mkdir vc10
    cd vc10
    cmake-gui.exe

set the 'Where is the source code' as 'C:/Libraries/gtest-1.7.0'
set the 'Where to build the binaries' as 'C:/Libraries/gtest-1.7.0/vc10'

Hit configure
Check cmake option 'BUILD_SHARED_LIBS', 'gtest_force_shared_crt', 'gtest_disable_pthreads'
Hit configure
Hit Generate

Then in the C:/Libraries/gtest-1.7.0/vc10, open the visual studio solution 'gtest.sln', compile both Debug and Release version.

### Install the Armadillo C++ linear algebra library 

1. `git clone git@gitlab.com:conradsnicta/armadillo-code.git`
2. Configure CMake with following:
    ```
    - openblas_LIBRARY = C:/Libraries/OpenBLAS/install/lib/openblas.lib
    - DETECT_HDF5 = FALSE
    - HDF5_DIR = C:/Libraries/hdf5/install/cmake/hdf5
    - HDF5_hdf5_LIBRARY_RELEASE = C:/Libraries/hdf5/install/lib/hdf5.lib
    ```
3. Generate and Build

unzip the armadillo-4.000.2.tar.gz to C:/Libraries/armadillo-4.000.2

    cd C:/Libraries/armadillo-4.000.2
    mkdir vc10
    cd vc10
    cmake-gui.exe

Set the 'Where is the source code' as 'C:/Libraries/armadillo-4.000.2'
Set the 'Where to build the binaries' as 'C:/Libraries/armadillo-4.000.2/vc10'
In the C:/Libraries/armadillo-4.000.2/include/armadillo_bits, find the config.hpp file and uncomment

```c++
    //#define ARMA_USE_LAPACK
    //#define ARMA_USE_BLAS
    //#define ARMA_USE_WRAPPER
    //#define ARMA_BLAS_LONG_LONG
```

Set CMAKE_INSTALL_PREFIX=C:/Libraries/armadillo-4.000.2/install
Hit configure
If the Intel MKL is installed, set:

    mkl_LIBRARY=C:/Program Files (x86)/Intel/Composer XE 2013 SP1/mkl/lib/intel64/mkl_core.lib
    mkl_core_LIBRARY=C:/Program Files (x86)/Intel/Composer XE 2013 SP1/mkl/lib/intel64/mkl_core.lib
    mkl_intel_lp64_LIBRARY=C:/Program Files (x86)/Intel/Composer XE 2013 SP1/mkl/lib/intel64/mkl_intel_ilp64.lib
    mkl_intel_thread_LIBRARY=C:/Program Files (x86)/Intel/Composer XE 2013 SP1/mkl/lib/intel64/mkl_intel_thread.lib
    mkl_lapack_LIBRARY=C:/Program Files (x86)/Intel/Composer XE 2013 SP1/mkl/lib/intel64/mkl_lapack95_ilp64.lib


Since the 64bit windows is assumed to be used here, to handle the array size bigger than 4GB, the ilp64 interface of MKL should be used. For more information, please check <http://software.intel.com/sites/products/documentation/hpc/mkl/lin/MKL_UG_structure/Support_for_ILP64_Programming.htm>

Hit configure
Hit Generate

Then in the C:/Libraries/armadillo-4.000.2/vc10, open the visual studio solution 'armadillo.sln', compile and install the Release version.

In the C:/Libraries/armadillo-4.000.2/install/include/armadillo_bits/config.hpp, uncomment #define ARMA_BLAS_LONG_LONG again. It is due to that the default config.hpp.cmake coming with the armadillo package disables the 64bit interface for BLAS and LAPACK.

### Qt (Optional)
Qt is a framework for Gadgetron GUI developments. If you wish to build GUI applications, this dependency is essential.
1. Download [Qt](https://www.qt.io/download), recommended to use Qt5
2. Follow the instruction from the wizard

### Gadgetron
1. `git clone https://github.com/gadgetron/gadgetron.git`
2. Configure CMake with following:
- Boost
    ```
    - BOOST_INCLUDE_DIR = C:/Libraries/boost/boost_1_65_1 (folder name may vary according to your boost version)
    ```
- Armadillo
```
    - ARMADILLO_INCLUDE_DIR = C:/Libraries/armadillo/install/include
    - ARMADILLO_LIBRARY = C:/Libraries/armadillo/install/lib/armadillo.lib
    ```
- HDF5
```
    - HDF5_CXX_INCLUDE_DIR = C:/Libraries/hdf5/install/include
    - HDF5_C_INCLUDE_DIR = C:/Libraries/hdf5/install/include
    - HDF5_DIR = C:/Libraries/hdf5/install/cmake/hdf5
    - HDF5_hdf5_LIBRARY_RELEASE = C:/Libraries/hdf5/install/lib/hdf5.lib
    - HDF5_hdf5_cpp_LIBRARY_RELEASE = C:/Libraries/hdf5/install/lib/hdf5_cpp.lib
    - HDF5_hdf5_hl_LIBRARY_RELEASE = C:/Libraries/hdf5/install/lib/hdf5_hl.lib
    - HDF5_hdf5_hl_cppLIBRARY_RELEASE = C:/Libraries/hdf5/install/lib/hdf5_hl_cpp.lib
```
- FFTW3
```
    - FFTW3F_LIBRARY = C:/Libraries/fftw3/install/fftw3f.lib
    - FFTW3_INCLUDE_DIR = C:/Libraries/fftw3/install/include
    - FFTW3_LIBRARY = C:/Libraries/fftw3/install/fftw3.lib
    ```
- ACE
```
    - ACE_DEBUG_LIBRARY=C:/Libraries/ACE_wrappers/lib/ACEd.lib
    - ACE_INCLUDE_DIR=C:/Libraries/ACE_wrappers
    - ACE_LIBRARY=C:/Libraries/ACE_wrappers/lib/ACE.lib
```

- ISMRMRD
```
    - ISMRMRD_DIR = C:/Libraries/ISMRMRD/install/lib/cmake/ISMRMRD
```

- CBLAS
```
    - CBLAS_INCLUDE_DIR = C:/Libraries/OpenBLAS/install/include
    - CBLAS_LIBRARY = C:/Libraries/OpenBLAS/install/lib/openblas.lib
```

- MKL
```
    - BLAS_mkl_intel_lp64_dll_LIBRARY = C:/Libraries/IntelSWTools/compilers_and_libraries_2018.3.210/windows/mkl/lib/intel64_win/mkl_intel_ilp64_dll.lib
    - BLAS_mkl_lapack_LIBRARY = C:/Libraries/IntelSWTools/compilers_and_libraries_2018.3.210/windows/mkl/lib/intel64_win/mkl_lapack95_lp64.lib.lib
    - MKLROOT_PATH = C:/Libraries/IntelSWTools/compilers_and_libraries_2018.3.210/windows
```

- Qt (only Qt5 method is given here)
```
    - BUILD_GUI = TRUE
    - QtVersion = 5
    - Qt5_DIR = C:/Libraries/Qt/5.10.1/msvc2015_64/lib/cmake/Qt5 (path subject to qt version)
```

- Python and MATLAB (not in this tutorial)


3. Configure, Generate

You should now have a visual studio project that you can open and build (try Release/x64 mode and try the install target). If you are lacking sufficient write permission to install in the default location, run Visual Studio as Administrator or change `CMAKE_INSTALL_PREFIX` to a folder to which you have write permissions. Notice that /gadgetron is automatically appended to the path you specify.

### System Paths
Before attempting to run any reconstructions, please set the environment variable GADGETRON_HOME to point to the installation folder of your Gadgetron installation and make sure that the paths of all dependencies are in your PATH environment variable.

If your working directory is not `C:/Libraries/`, the compilation process should be changed accordingly.

One easier method is to copy all the necessary DLLs to the directory containing `gadgetron.exe`, which should be in `<CMAKE_INSTALL_PREFIX>/bin` by default:
    - ACE
    - Aramdillo
    - Boost
    - Nvidia/Cuda
    - FFTW3
    - Gadgetron
    - HDF5
    - MKL (note that OpenMP dll is shipped with associated MKL package)
    - OpenBLAS

You now have a working installation of the Gadgetron in Windows. Follow the instructions below to run a simple reconstruction example [[Gadgetron Hello World]]