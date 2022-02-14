# Licensing

Some dependencies of the ORAC library require users to obtain a license. Before installing the software, please review the terms and conditions at the following sites:
- [Numerical Recipes for C](http://numerical.recipes/);
- [SZip](https://support.hdfgroup.org/doc_resource/SZIP/);
- [Fu-Liou](https://www-cave.larc.nasa.gov/cgi-bin/lflcode/accesslfl.cgi);
- [RTTOV](https://www.nwpsaf.eu/site/software/rttov/download/#Software).

You must have obtained these licenses before using any pre-compiled binaries related to this project. If this is a problem, please contact us on DEVORAC at jiscmail.ac.uk to discuss alternatives.

# Installation

There are three methods to install the ORAC processor. We currently only support Linux. Due to licensing issues, we cannot distribute the library through a public channel but it is available on the [JASMIN cluster](https://www.jasmin.ac.uk); just apply for access to the [Aerosol CCI group workspace](https://accounts.jasmin.ac.uk/services/group_workspaces/aerosol_cci/). If you are not eligible for access, please contact us on DEVORAC at jiscmail.ac.uk and we can direct you to the files.

## conda
[Conda](https://docs.conda.io/projects/conda/en/latest/user-guide/index.html) is a package manager to create virtual environments and install/update (largely Python) software. It can be installed in the folder `$PREFIX` with,
```
PREFIX=/the/place/you/want/this/to/go
TMPDIR=$(mktemp -d)
pushd $TMPDIR
wget "https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh"
chmod 0700 Miniconda3-latest-Linux-x86_64.sh
./Miniconda3-latest-Linux-x86_64.sh -b -p "$PREFIX"
source "${PREFIX}/etc/profile.d/conda.sh"
popd
rm -rf $TMPDIR
conda activate
```
The script should edit your `.bashrc` to automatically load conda when you start an interactive shell. We recommend also installing `mamba` as it is substantially faster at installing packages. This is done with `conda install -y mamba` and, thereafter, you use `mamba install` or `update` rather than `conda install` or `update`.

### Default channels
Conda distributes software through "channels", which can be a folder or web address. We can save effort pointing to that folder every time by setting up a symlink,
```
ln -s /gws/nopw/j04/aerosol_cci/conda_channel2/conda-bld $CONDA_PREFIX/conda-bld
```
where you must have access to the Aerosol CCI group workspace to access that folder. If not, replace that path with wherever you decompressed the ORAC channel. Thereafter, you can use `-c local` to tell conda to took in the ORAC channel for packages. (This is a bad idea if you ever intend to build your own packages with conda.) The instructions to follow assume you did this.

We can further save effort by creating the file `.condarc` in your home folder to define the default channels that should be searched. We recommend the file contain,
```
channels:
  - conda-forge
  - anaconda
  - avalentino
  - defaults
  - local
```
14 Feb 2022: At the moment, mamba cannot use the avalentino channel as it has unexpected formatting in its metadata. As such, the third line of the above should be removed if you wish to use mamba.

## Minimal use: Pre-compiled binaries

If you wish to use the code as-is (e.g. without compiling or changing anything), the ORAC software library and it's dependencies can be installed using conda. We recommend installing ORAC into a fresh environment as many of the dependencies clash with common packages from popular conda channels and (until they fix feature management) our installation is likely to break any existing environment. 

To install ORAC call,
```
conda create -y -n orac_release --override-channels -c local -c conda-forge -c anaconda orac pyorac python=3.8
```
You may replace `orac_release` with any other name you desire and `local` with the path to the ORAC channel.

#### Auxiliary files

ORAC requires a variety of satellite, meteorological, and geographical data to run. A brief summary of them can be found [here](https://github.com/ORAC-CC/orac/blob/master/tools/pyorac/local_defaults.py.example). A more detailed summary SHOULD BE DRAFTED.

The code requires a number of Static Application Data (SAD) files,
  - instrument channel characteristics (one file per instrument channel),
  - aerosol or cloud radiative properties for each supported cloud class in each instrument channel (Look Up Tables).
These are stored in the [Aerosol](https://accounts.jasmin.ac.uk/services/group_workspaces/aerosol_cci/) and [Cloud CCI](https://accounts.jasmin.ac.uk/services/group_workspaces/cloud_ecv/) group workspaces or can be requested from us.

#### Python scripts

The recommended method to run the ORAC suite is with the provided Python script, `orac.py`, which is installed alongside the libraries and described [here](Running-ORAC). To avoid typing lengthy paths with every call, these scripts use a file called `local_defaults.py` to list the default locations of all auxiliary files. The version of that file distributed with the binaries assumes that a user:
- Is running ORAC on JASMIN;
- Has access to the [Aerosol CCI](https://accounts.jasmin.ac.uk/services/group_workspaces/aerosol_cci/), [Cloud CCI](https://accounts.jasmin.ac.uk/services/group_workspaces/cloud_ecv/), and [NCEO Generic](https://accounts.jasmin.ac.uk/services/group_workspaces/nceo_generic/) group workspaces.

If either of these are not true, or you wish to control other optional information, please [edit the file](Running-ORAC#local-defaults) `$CONDA_PREFIX/envs/orac_release/lib/python3.8/site-packages/pyorac/tools/pyorac/local_defaults.py`. (That file would need to be re-edited whenever the ORAC suite is updated. If you have a better solution, please raise an Issue.)

A particularly important line of your local defaults is,
```
orac_lib  = os.environ["CONDA_PREFIX"] + '/share/orac/lib.inc'
```
which points the Python scripts to an ORAC settings file. This is something I need to get around to FIXING IN THE CONDA DISTRIBUTION.

## Typical use: Compile ORAC from source

ORAC can also be compiled from source using the conda dependencies by adapting the instructions above. Make a clone of the ORAC repository and prepare the configuration with,
```
git clone https://github.com/ORAC-CC/orac.git
cd orac
patch -p1 -i feedstocks/orac/make.patch
mkdir common/obj
mkdir pre_processing/obj
mkdir src/obj
mkdir post_processing/obj
mkdir derived_products/broadband_fluxes/obj
mkdir derived_products/broadband_fluxes/obj/bugsrad
mkdir derived_products/broadband_fluxes/obj/fu_liou
export ORACDIR=$PWD
```
Note that we exported the path to the ORAC software for use later in these instructions.

We create the build environment with,
```
conda activate
conda env create -y -n orac_git --override-channels -c local -c conda-forge -c anaconda --file ${ORACDIR}/feedstocks/dependencies.openmpi.yml
cat <<EOF >> "${CONDA_PREFIX}/envs/orac_git/etc/conda/activate.d/activate-orac.sh"
export ORAC_LIB=${ORACDIR}/config/lib.inc
export ORAC_ARCH=${ORACDIR}/config/arch.gfortran.inc
EOF
```
We then copy over the activation/deactivation scripts,
```
conda activate ${NAME}
cp ${ORACDIR}/feedstocks/orac/activate.sh ${CONDA_PREFIX}/etc/conda/activate.d/activate-orac.sh
cp ${ORACDIR}/feedstocks/orac/deactivate.sh ${CONDA_PREFIX}/etc/conda/deactivate.d/deactivate-orac.sh
conda deactivate
```

You then need to [[create a local defaults file|Running-ORAC#local-defaults]] in [tools/pyorac](https://github.com/ORAC-CC/orac/tree/master/tools). A generic example can be found in that directory while the specific example distributed with the binaries can be found in [feedstocks/orac](https://github.com/ORAC-CC/orac/tree/master/feedstocks/orac).

### Conda defaults (optional)
You may want to specify some default channels for conda to search so you don't need to specify them in all future calls. However, this comes at the cost that if you want to make a "normal" Python environment, independent or ORAC, you would have to override the local channel. 

The defaults are set by creating `.condarc` in your home directory with the contents,
```
channels:
- local
- conda-forge
- anaconda
- defaults
```
This lists which sources conda should use, in order of preference. For "local" to work, you need to make a symlink in your conda installation to the ORAC conda channel, which can be done with,
```
conda activate
ln -s ${CHANNEL} ${CONDA_PREFIX}/conda-bld
```

### Compiling
To compile the code,
```
cd $ORACDIR
conda activate $NAME
make
```

## Hard: Compile all dependencies from source

This is the previous method of installing ORAC and is not recommended for most users as many of these dependencies can be difficult to compile. If you intend to run on JASMIN, you may find [[this page|JASMIN]] useful as it outlines the existing libraries and resources.

#### Prerequisites
A Fortran 2003 compiler is required. The ORAC code is developed and tested on GNU/Linux platforms using gfortran (versions 4.4.7, 5.2.0, and 7.3.0), the Intel ifort compiler (versions 8.1, 12.1, and 15.0), and PGI (version 18.10). We expect other compilers will work with minimal effort and the code is also known to compile and run on MacOS using gfortran.

The bison and flex tools are required, both of which are standard development tools available on GNU/Linux. Version 3 of bison is preferred. Version 2 will work, but you must comment line 17 and uncomment line 22 [here](https://github.com/ORAC-CC/orac/blob/master/common/struct_parser.y).

#### Libraries
Numerous libraries are required by the ORAC code. For each, there is a directory in [feedstocks](https://github.com/ORAC-CC/orac/tree/master/feedstocks). The location of the source code is specified in the `meta.yaml` file under the `source:` tag with sub-headers,
- `git_url` pointing to a git repository;
- `url` pointing to a downloadable tarball;
- `path` pointing to files in the [feedstocks directory](https://github.com/ORAC-CC/orac/tree/master/feedstocks) which should be manually copied across (to the destination specified by `folder` or the top directory);
- `patch` specifying patch files that should be called with `patch -p1 -i $PATCHFILE` from the top directory.

The `build.sh` file outlines how we expect the library to be compiled, but should not be taken as definitive instructions for installation. The exact flags and patches required appear to be highly dependent on your machine architecture. If you are having difficulty, please email the ORAC Developer list (DEVORAC at jiscmail.ac.uk) for advice.

Some specific notes:
- Your Linux distribution may include some of these libraries already. If you are compiling them yourself (e.g. to include additional features), make doubly certain that your linker points to your compiled library and not the system default. *This is our most common cause of compilation difficulties.*
- **EMOS library** The ECMWF EMOS library is currently required but has proven to be difficult to install (recommendations for an alternative happily accepted). It can be found at <https://software.ecmwf.int/wiki/display/EMOS/Releases>.
  * This library conflicts with the HDF library as both contain a routine called `init`, which is repaired with a patch. 
  * You must include `-DENABLE_GRIBEX_ABORT=OFF` as we still use the old syntax.
  * The default configuration for ifort is incorrect. The `LARGE_FILE` flag should be set to `-D_LARGEFILE64_SOURCE`, `-Vaxlib` has been depreciated, the `DEBUG` flag should be set to `-O2`, and you may wish to use the `icc` compiler rather than `gcc`. (See the attached script.)
  * The default configuration for gfortran is partially incorrect. The `FFLAGS` variable should be set to `-ffixed-line-length-0`. (See the attached script.)
  * Verbose output from the library, for debugging, can be turned on by setting an environment variable `JDCNDBG=1`.
  * This links against the FFTW library, which is usually available in your distribution, but can be downloaded at <http://www.fftw.org>. Please build both the single and double precision libraries.
- **NetCDF** The NetCDF library is required to read/write input/output files. The code has been successfully compiled with NetCDF versions 3 and 4 although NetCDF 4 is recommended. The core NetCDF C library and API is required along with the NetCDF Fortran API, which is shipped separately. They can be downloaded from the Unidata website: <http://www.unidata.ucar.edu/downloads/netcdf/index.jsp>
  * The library should be compiled from source with Fortran support enabled. If ORAC is to be run on a GNU/Linux machine, using the gfortran compiler, a pre-compiled version the NetCDF library can usually be installed directly using the distributions package manager. Both the NetCDF library and the associated development package, a.k.a "dev" package, should be installed.
- **RTTOV** RTTOV is used to calculate the clear-sky transmittances and radiances
and can be downloaded from <http://nwpsaf.eu/site/software/rttov/downloads>. The current version of ORAC requires versions 12; we recommend installing version 12.2.
  * You will need to edit Makefile.local to point to your netCDF4 or HDF5 library directory. We recommend using HDF5 rather than netCDF4. The `rttov_compile.sh` script can be used to simplify compilation, we recommend compiling with OpenMP support (if appropriate to your architecture) as this enables a significant improvement in execution time.
  * You will also require the emissivity and BRDF atlases along with the RT coefficient files for any sensors you wish to process. At the time of writing, these could be found (at the same website) in:
    * uw_ir_emis_atlas_hdf5.tar
    * uw_ir_emis_atlas_covariances_hdf5.tar
  * The RT coefficient files for ORAC-supported sensors are included as part of the RTTOV distribution. Any future coefficient updates will be available from <https://nwpsaf.eu/site/software/rttov/download/coefficients/coefficient-download/>
- No issues have yet been encountered installing the following libraries with their default settings:
  * HDF4 and 5 which use the SZIP, ZLIB, and JPEG libraries. These can be found at <http://www.hdfgroup.org>;
  * HDF-EOS, which can be found at the same site (`CFLAGS=-Df2cFortran` may be required);
  * The ECMWF ecCodes API at <https://confluence.ecmwf.int//display/ECC/ecCodes+Home>;
  * BEAM (EPR-API), used to read ENVISAT files, at <https://github.com/bcdev/epr-api>. We have produced a patch to read ATSR-2 data with the same software.
- **Optional Dependencies** The following libraries are optional, but recommended, in the current ORAC code:
  * A SEVIRI Level 1.5 reader, at <https://github.com/gmcgarragh/seviri_util>.
  * A Himawari HSD reader, at <https://github.com/simonrp84/Himawari_HSD_Reader>.
  * The Fu-Liou broadband radiative transfer code at <https://www-cave.larc.nasa.gov/cgi-bin/lflcode/accesslfl.cgi>.
  * The Numerical Recipes code base which can be indirectly located through <http://numerical.recipes>

#### Building the code
All parts of ORAC are compiled using Makefiles. This is controlled by two files:

* The archfile, which sets the Fortran and C compilers to be used and the settings for those compilers. It is specified by the environment variable `ORAC_ARCH`.
* The libfile, which lists the paths to all the libraries required by the compilers. It is specified by the environment variable `ORAC_LIB`.

Examples can be found in the [config folder](https://github.com/ORAC-CC/orac/tree/master/config).

The `OBJS` variable controls where the compiled object and module files are stored. We recommend setting  and, when checking out a fresh copy from the repository, execute the following,
```
mkdir common/obj
mkdir pre_processing/obj
mkdir src/obj
mkdir post_processing/obj
mkdir derived_products/broadband_fluxes/obj
mkdir derived_products/broadband_fluxes/obj/bugsrad
mkdir derived_products/broadband_fluxes/obj/fu_liou
```
You can also set `OBJS` to a full path and all object and module files will be stored in a single folder.

Calling `make` from the trunk folder should compile all of ORAC. A single part may be compiled by calling `make` from within it's folder, though all parts of ORAC are dependent on the contents of the [common folder](https://github.com/ORAC-CC/orac/tree/master/common). To remove the compilation, call `make clean`. The command `make depend` is available to automatically generate file dependencies, which is useful if you add modules to the code.

Note that ORAC responds very well to compiler optimisations, so if you are planing to do extensive processing with the code, you should consider using the appropriate flags (e.g. `-O2` or `-O3` will work wonders on most compilers). ORAC is parallelized using the OpenMP API for parallel execution on multiple cores. The flags are `-qopenmp` on ifort and `-fopenmp` on gfortran.

The `-cpp` compiler flag is used to enable pre-processing via the C pre-processor. This flag may vary depending on your compiler and version.

#### Optional modes

A number of optional features are included within the ORAC code. These are implemented using C-pre-processor statements and can be activated by adding `-DX` to the `INC` variable defined in your archfile, where `X` is the desired macro.
- **DEBUG** Debug mode, which prints additional warning messages and text outputs.`
- **BKP** Breakpoint mode, where details of most mathematical calculations are printed to stdout. *While not depreciated, this feature is poorly maintained.* It is possible to compile only a single routine with BKP on, but you must re-compile the executable as well or the breakpoint file will not be opened. Note that breakpoint output from different routines within ORAC can be switched in and out by changing the breakpoint level set in [OracConstants_m](https://github.com/ORAC-CC/orac/tree/master/src/ORACConstants.F90) or setting the breakpoint level in the driver file. Only run in the breakpoints configuration for a small number of pixels as the code runs slowly and produces substantial output.
- **WRAPPER** The default installation of ORAC creates three executables. Wrapper mode compiles these programs as subroutines that can be called from a single executable.
- **USE_TIMING** Prints details of how long each step of the main processor took to execute.`  
- **USE_SLATEC** Uses the SLATEC package for matrix inversion rather than LAPACK.
- **COMPATIBILITY_MODE** Is a debugging mode for the Cox-Munk sea surface parameterisation, using sin and cos to calculate all angles directly.
- **INCLUDE_RTTOV_OPENMP** Use multithreading in RTTOV, which must have been compiled with multithreading support.
- The optional dependencies each have an appropriate macro: INCLUDE_ATSR_SUPPORT, INCLUDE_NR, INCLUDE_FU_LIOU_SUPPORT, INCLUDE_HIMARAWI_SUPPORT, INCLUDE_SEVIRI_SUPPORT.

#### Running the code

By default ORAC is compiled to use dynamic linking for HDF, HDF5, NetCDF
and EPR-API and therefore the `LD_LIBRARY_PATH` must contain paths to these libraries.
The following python one-liner may be of use,
```
LD_LIBRARY_PATH=$(cd $ORACDIR/trunk/tools; python -c "import os; import orac_utils as ou; print(ou.build_orac_library_path(ou.read_orac_libraries(os.environ['\''ORAC_LIB'\''])))")
```


## History

- 23-May-2011, Andy Smith
- 13-Dec-2011, Matthias Jerg
- 12-Jan-2012, Gareth Thomas
- 14-Jun-2012, Caroline Poulsen
- 08-Nov-2013, Adam Povey
- 25-Jul-2016, Adam Povey
- 26-Jul-2016, Greg McGarragh
- 16-Oct-2016, Caroline Poulsen
- 24-Mar-2017, Simon Proud
- 19-Feb-2019, Adam Povey