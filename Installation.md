# Licensing

Some dependencies of the ORAC library require users to obtain a license. Before installing the software, please review the terms and conditions at the following sites:
- [Numerical Recipes for C](http://numerical.recipes/);
- [SZip](https://support.hdfgroup.org/doc_resource/SZIP/);
- [Fu-Liou](https://www-cave.larc.nasa.gov/cgi-bin/lflcode/accesslfl.cgi);
- [RTTOV](https://www.nwpsaf.eu/site/software/rttov/download/#Software).

You must have obtained these licenses before using any pre-compiled binaries related to this project. If this is a problem, please contact us on ORAC at JISCMAIL.AC.UK to discuss alternatives.

# Installation

There are three methods to install the ORAC processor. We currently only support Linux.

## Easy: Install from binary

If you wish to use the code as-is, the ORAC software library and it's dependencies can be installed using the Anaconda package manager. Due to licensing issues, we cannot distribute the library through a public channel but it is available on the [JASMIN cluster](https://www.jasmin.ac.uk); just apply for access to the [Aerosol CCI group workspace](https://accounts.jasmin.ac.uk/services/group_workspaces/aerosol_cci/). If you are not eligible for access, please contact us on ORAC at JISCMAIL.AC.UK and we can direct you to the files.

#### Anaconda
If you do not have a copy of the Anaconda package manager, it can be installed in the folder `$PREFIX` with,
```
TMPDIR=$(mktemp -d)
pushd $TMPDIR
wget "https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh"
chmod 0700 Miniconda3-latest-Linux-x86_64.sh
./Miniconda3-latest-Linux-x86_64.sh -b -p "$PREFIX"
. "$PREFIX"/etc/profile.d/conda.sh
popd
rm -rf $TMPDIR
conda activate
```
You may wish to add the lines `. "${PREFIX}/etc/profile.d/conda.sh"` and `conda activate` to your `.bashrc` (or other appropriate system file). Further details can be found [here](https://www.anaconda.com/distribution/).

#### ORAC
We recommend installing ORAC into a fresh environment as many of the dependencies clash with common packages from popular Anaconda channels and (until their new version fixes feature management) our installation is likely to break any existing environment. 

To install ORAC, call,
```
conda create -y -n $NAME --override-channels -c $CHANNEL -c conda-forge -c anaconda orac
```
where `$NAME` is your desired name for the environment (e.g. orac) and `$CHANNEL` is the path to the ORAC channel. If you have access to the Aerosol CCI group workspace, `CHANNEL=/group_workspaces/jasmin2/aerosol_cci/conda_channel`. If not, `$CHANNEL` points to wherever you decompressed the ORAC channel.

Those familiar with Anaconda may wish to update their `.condarc` file or `conda config` to include the new channel. If doing so, ensure it is given higher priority than `conda-forge` and `anaconda` as those channels clash with the ORAC channel.

#### Auxiliary files

ORAC requires a variety of satellite, meteorological, and geographical data to run. A full description of them and how they are obtained WILL BE PUT HERE AT SOME POINT.

#### Python scripts

The recommended method to run the ORAC suite is with the provided Python script, `orac.py`, which is installed alongside the libraries. Their use is outlined SOMEWHERE I NEED TO WRITE. To avoid typing lengthy paths with every call, these scripts use a file called `local_defaults.py` to list the default locations of all auxiliary files. The version of that file distributed with the binaries assumes that a user:
- Is running ORAC on JASMIN;
- Has access to the [Aerosol CCI](https://accounts.jasmin.ac.uk/services/group_workspaces/aerosol_cci/), [Cloud CCI](https://accounts.jasmin.ac.uk/services/group_workspaces/cloud_ecv/), and [NCEO Generic](https://accounts.jasmin.ac.uk/services/group_workspaces/nceo_generic/) group workspaces.

If either of these are not true, or you wish to control other optional information (AS DESCRIBED HERE), please edit the file `${CONDA_PREFIX}/lib/python3.7/site-packages/pyorac/local_defaults.py`. (That file would need to be re-edited whenever the ORAC suite is updated. If you have a better solution, please raise an Issue.)

## Medium: Compile ORAC from source

ORAC can also be compiled from source using the Anaconda dependencies by adapting the [ORAC section](https://github.com/ORAC-CC/orac/wiki/Installation#orac) above. Make a clone of this repository and prepare the configuration with,
```
git clone git@github.com:ORAC-CC/orac.git
cd orac
patch -p1 -i ../feedstocks/orac/make.patch
mkdir common/obj
mkdir pre_processing/obj
mkdir src/obj
mkdir post_processing/obj
mkdir derived_products/broadband_fluxes/obj
mkdir derived_products/broadband_fluxes/obj/bugsrad
mkdir derived_products/broadband_fluxes/obj/fu_liou
export ORACDIR=$PWD
```
Note that we exported the path to the ORAC software. That will be used later in these instructions.

We then create the build environment, adding activation scripts, by,
```
conda create -y -n $NAME --override-channels -c $CHANNEL -c conda-forge -c anaconda orac gcc_linux-64 gxx_linux-64 gfortran_linux-64 bison flex
cat <<EOF >> "${CONDA_PREFIX}/envs/orac/etc/conda/activate.d/activate-orac.sh"
export ORAC_LIB=${ORACDIR}/config/lib.inc
export ORAC_ARCH=${ORACDIR}/config/arch.gfortran.inc
EOF
```

You then need to create a `local_defaults.py` file in [tools/pyorac](https://github.com/ORAC-CC/orac/tree/master/tools), as explained THING TO DO. A generic example can be found in that directory while the specific example distributed with the binaries can be found in [feedstocks/orac](https://github.com/ORAC-CC/orac/tree/master/feedstocks/orac).

#### Compiling
To compile the code,
```
cd $ORACDIR
conda activate orac
make
```

## Hard: Compile all dependencies from source

This is the previous method of installing ORAC and is not recommended for most users as many of these dependencies can be difficult to compile.

#### Prerequisites
A Fortran 2003 compiler is required. The ORAC code is developed and tested on GNU/Linux platforms using both gfortran (versions 4.4.7, 5.2.0, and 7.3.0) and the Intel ifort compiler (versions 8.1, 12.1, and 15.0). We expect other compilers will work with minimal effort and the code is also known to compile and run on MacOS using gfortran.

The bison and flex tools are required, both of which are standard development tools available on GNU/Linux. Version 3 of bison is preferred. Version 2 will work, but you must comment line 17 and uncomment line 22 [here](trunk/common/struct_parser.y).

#### Libraries
Numerous libraries are required by the ORAC code. For each, there is a directory in [feedstocks](https://github.com/ORAC-CC/orac/tree/master/feedstocks). The location of the source code is specified in the `meta.yaml` file under the `source:` tag with sub-headers,
- `git_url` pointing to a git repository;
- `url` pointing to a downloadable tarball;
- `path` pointing to files in the [feedstocks directory](https://github.com/ORAC-CC/orac/tree/master/feedstocks) which should be manually copied across (to the destination specified by `folder` or the top directory);
- `patch` specifing patch files that should be called with `patch -p1 -i $PATCHFILE` from the top directory.

The `build.sh` file outlines how we expect the library to be compiled, but should not be taken as definitive instructions for installation. The exact flags and patches required appear to be highly dependent on your machine architecture. If you are having difficulty, please email the ORAC Developer list (DEVORAC at jiscmail.ac.uk) for advice.

Some specific notes:
- Your Linux distribution may include some of these libraries already. If you are compiling them yourself (e.g. to include additional features), make doubly certain that your linker points to the compiled library and not your default. *This is our most common cause of compilation difficulties.*
- **EMOS library** The ECMWF EMOS library is currently required but has proven to be difficult to install (recommendations for an alternative happily accepted). It can be found at <https://software.ecmwf.int/wiki/display/EMOS/Releases>.
  * This library conflicts with the HDF library as both contain a routine called `init`, which is repaired with a patch. 
  * The default configuration for ifort is incorrect. The `LARGE_FILE` flag should be set to `-D_LARGEFILE64_SOURCE`, `-Vaxlib` has been depreciated, the `DEBUG` flag should be set to `-O2`, and you may wish to use the `icc` compiler rather than `gcc`. (See the attached script.)
  * The default configuration for gfortran is partially incorrect. The `FFLAGS` variable should be set to `-ffixed-line-length-0`. (See the attached script.)
  * Verbose output from the library, for debugging, can be turned on by setting an environment variable `JDCNDBG=1`.
- **NetCDF** The NetCDF library is required to read/write input/output files. The code has been successfully compiled with NetCDF versions 3 and 4 although NetCDF 4 is recommended. The core NetCDF C library and API is required along with the NetCDF Fortran API which is shipped separately. They can be downloaded from the unidata website: <http://www.unidata.ucar.edu/downloads/netcdf/index.jsp>
  * The library should be compiled from source with Fortran support enabled. (This requires Shared If ORAC is to be run on a GNU/Linux machine, using the gfortran compiler, a pre-compiled version the NetCDF library can usually be installed directly using the distributions package manager. Both the NetCDF library and the associated development package, a.k.a "dev" package, should be installed.
- **RTTOV** RTTOV is used to calculate the clear-sky transmittances and radiances
and can be downloaded from <http://nwpsaf.eu/site/software/rttov/downloads>. The current version of ORAC requires versions 12.0, 12.1, 12.2. We recommend installing version 12.2.
  * You will need to edit Makefile.local to point to your netCDF4 or HDF5 library directory. We recommend using HDF5 rather than netCDF4. The `rttov_compile.sh` script can be used to simplify compilation, we recommend compiling with OpenMP support (if appropriate to your architecture) as this enables a significant improvement in execution time.
  * You will also require the emissivity and BRDF atlases along with the RT coefficient files for any sensors you wish to process. At the time of writing, these could be found (at the same website) in:
    * uw_ir_emis_atlas_hdf5.tar
    * uw_ir_emis_atlas_covariances_hdf5.tar
  * The RT coefficient files for ORAC-supported sensors are included as part of the RTTOV distribution. Any future coefficient updates will be available from <https://nwpsaf.eu/site/software/rttov/download/coefficients/coefficient-download/>
- No issues have yet been encountered installing the following libraries with their default settings:
  * HDF4 and 5 which use the SZIP, ZLIB, and JPEG libraries. These can be found at <http://www.hdfgroup.org>;
  * HDF-EOS, which can be found at the same site (`CFLAG=-Df2cFortran` may be required);
  * The ECMWF GRIB API at <https://software.ecmwf.int/wiki/display/GRIB/Home>;
  * BEAM (EPR-API), used to read ENVISAT files, at <https://github.com/bcdev/epr-api>. We have produced a patch to enable reading ATSR-2 data with the same software.
- **Optional Dependencies** The following libraries are optional, but recommended, in the current ORAC code:
  * A SEVIRI Level 1.5 reader, at <https://github.com/gmcgarragh/seviri_util>.
  * A Himawari HSD reader, which must be requested.

#### Building the code
All parts of ORAC are compiled using Makefiles. This is controlled by two files:

* The archfile, which sets the Fortran and C compilers to be used and the settings for those compilers. It is specified by the environment variable `ORAC_ARCH`.
* The libfile, which lists the paths to all the libraries required by the compilers. It is specified by the environment variable `ORAC_LIB`.

Examples can be found in <https://github.com/ORAC-CC/orac/tree/master/config>.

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

Calling `make` from the trunk folder should compile all of ORAC. A single part may be compiled by calling `make` from within it's folder, though all parts of ORAC are dependent on the contents of the trunk/common folder. To remove the compilation, call `make clean`. The command `make depend` is available to automatically generate file dependencies.

Note that ORAC responds very well to compiler optimisations, so if you are planing to do extensive processing with the code, you should consider using the appropriate flags (e.g. `-O2` or `-O3` will work wonders on most compilers). ORAC is parallelized using the OpenMP API for parralel execution on multiple cores and recommend turning this on with the appropriate compiler flag. The flags are `-openmp` on ifort and `-fopenmp` on gfortran.

The `-cpp` compiler flag is used to enable preprocessing via the C preprocessor. This flag may vary depending on your compiler and version.

##### Optional modes

A number of optional features are included within the ORAC code. These are implemented using C-preprocessor statements and can be activated by adding `-DX` to the `INC` variable defined in your archfile, where `X` is the desired macro.
* **DEBUG** Debug mode, which prints additional warning messages and text outputs.`
* **BKP**) Breakpoint mode, where details of most mathematical calculations are printed to stdout. *While not depreciated, this feature is poorly maintained.* In order to re-build with breakpoints you must re-compile the main program as the routine whose breakpoint outputs you require, otherwise the breakpoint file will not be opened and cleared at the start of execution. Note that breakpoint output from different routines within ORAC can be switched in and out by changing the breakpoint level set in ECPConstants.F90 or setting the breakpoint level in the driver file. Only run in the breakpoints configuration for a small number of pixels as the code runs slowly and produces substantial output.
* **WRAPPER**) The default installation of ORAC creates three executables. Wrapper mode compiles these programs as subroutines that can be called from a single executable.
* **USE_TIMING**) Prints details of how long each step of the main processor took to execute.`  
* **INCLUDE_SEVIRI_SUPPORT**) Compile the SEVIRI module.
* **INCLUDE_HIMARAWI_SUPPORT**) Compile the Himawari module

#### Running the code

By default ORAC is compiled to use dynamic linking for HDF, HDF5, NetCDF
and EPR-API and therefore the `LD_LIBRARY_PATH` must contain paths to these libraries.
The following python one-liner may be of use (where `$ORAC_PATH` is the path to your
ORAC repository):
```
LD_LIBRARY_PATH=$(cd $ORAC_PATH/trunk/tools; python -c "import os; import orac_utils as ou; print(ou.build_orac_library_path(ou.read_orac_libraries(os.environ['\''ORAC_LIB'\''])))")
```

The code expects all Static Application Data (SAD) files to be in place
in the SAD directory (pointed to by the driver file). These are stored
at <http://proj.badc.rl.ac.uk/orac/sad_dir> and include:

  - instrument channel characteristics, one file per instrument channel
  - cloud radiative properties for each supported cloud class in each
    instrument channel (Look Up Tables).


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
- 15-Feb-2019, Adam Povey