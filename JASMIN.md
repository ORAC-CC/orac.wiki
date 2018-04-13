If you are running the code on CEMS or SCARF you can benefit from
linking to all the libraries that have been installed.

You will need to have access to cloud\_ecv and aerosol\_ecv and
nceo\_generic group work spaces.

To get permission to access these work spaces go
to:<http://www.jasmin.ac.uk/workflow/apply-group-workspace/>

**JASMIN** The new rttov coefficient and emis files are here:
/group\_workspaces/cems2/nceo\_generic/cloud\_ecv/data\_in/rttov121/coeffs
/group\_workspaces/cems2/nceo\_generic/cloud\_ecv/data\_in/rttov121/emis\_data

All ORAC libraries are now on NCEO\_GENERIC:
/group\_workspaces/cems2/nceo\_generic/cloud\_ecv/libraries These also
include updates to HDF and NETCDF (which I think might read/write the
data faster now\!).

For future reference, the shell script I use to install these libraries
(works on CEMS and SCARF) is here:
/group\_workspaces/cems2/nceo\_generic/cloud\_ecv/libraries/store/install\_libs.sh

The /store/ directory contains the arch and lib files that are needed to
run the current version of ORAC.

**SCARF** new rttov coefficient and emis files:
/work/ralspace/rsg\_group/mchristensen/rttov121/coeffs
/work/ralspace/rsg\_group/mchristensen/rttov121/emis\_data

Libraries /work/ralspace/rsg\_group/mchristensen/libraries

Feel free to point your lib/arch files to the new locations. Make sure
to update your lib files with the appropriate flags for the new rttov.
Again, these can be found in
/group\_workspaces/cems2/nceo\_generic/cloud\_ecv/libraries/store/lib.ifort.cems

You will need to change the struct\_parser.y file to run with different
version You will also need to create obj directories