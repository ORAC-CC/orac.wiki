To download LUTS go to https://gws-access.jasmin.ac.uk/public/oracluts/

The file naming convention is
== Filename Convention ==

The filename convention used for our data is structured as follows:
<source>
platform_instrument_mb_substance_atmosphericmodel_microphysicalmodel_version.nc
</source>


### Components of the Filename

1. **platform**: Satellite platform.
2. **instrument**: Satellite instrument.
3. **mb**: 
   - `m` for monochromatic calculation.
   - `b` for band calculation weighted by the spectral response function.
4. **substance**: Composition of the particulate. Options include:
   - liquid-water
   - water-ice
   - aerosol
   - biomass
   - volcanic-ash
   - sulphuric-acid
5. **atmosphericmodel**: Code denoting the atmospheric forward model. 
   - `00`: Cloud atmospheric forward model, no Rayleigh scattering.
   - `01`: Cloud atmospheric forward model, includes Rayleigh scattering.
   - `1X`: Aerosol atmospheric forward model. 'X' denotes the gaseous model:
     - `1` = Tropical Atmosphere
     - `2` = Midlatitude Summer
     - `3` = Midlatitude Winter
     - `4` = Subarctic Summer
     - `5` = Subarctic Winter
     - `6` = 1976 US Standard

   Note: The atmospheric forward model codes `aerosol`, `cloud`, and `multilevel` do not constrain the choice of microphysical models. For example, you could run the `cloud` atmospheric forward model using the `biomass` microphysical model.

6. **microphysicalmodel**: A three-digit code representing particle microphysics, backwards compatible with old LUT naming (e.g., a70 for aerosol dust model).
7. **version**: LUT version.




=== Components of the Filename ===

# '''platform''': Satellite platform.
# '''instrument''': Satellite instrument.
# '''mb''': 
#* ''m'' for monochromatic calculation.
#* ''b'' for band calculation weighted by the spectral response function.
# '''substance''': Composition of the particulate. Options include:
#* liquid-water
#* water-ice
#* aerosol
#* biomass
#* volcanic-ash
#* sulphuric-acid
# '''atmosphericmodel''': Code denoting the atmospheric forward model. 
#* ''00'': Cloud atmospheric forward model, no Rayleigh scattering.
#* ''01'': Cloud atmospheric forward model, includes Rayleigh scattering.
#* ''1X'': Aerosol atmospheric forward model. 'X' denotes the gaseous model:
#** ''1'' = Tropical Atmosphere
#** ''2'' = Midlatitude Summer
#** ''3'' = Midlatitude Winter
#** ''4'' = Subarctic Summer
#** ''5'' = Subarctic Winter
#** ''6'' = 1976 US Standard
#: Note: The atmospheric forward model codes ''aerosol'', ''cloud'', and ''multilevel'' do not constrain the choice of microphysical models. For example, you could run the ''cloud'' atmospheric forward model using the ''biomass'' microphysical model.
# '''microphysicalmodel''': A three-digit code representing particle microphysics, backwards compatible with old LUT naming (e.g., a70 for aerosol dust model).
# '''version''': LUT version.


The LUTs without the "imager" tag are monochromatic where the optical properties are taken at the center of the channel. These use Bryan's "spectral" properties provided as a function wavelength at a resolution safe for linear interpolation to the exact wavelength of interest. The imager LUTs are where Bryan convolves the "spectral" properties to the instrument channel response functions. These properties are provided as a function of instrument channel. Since the properties are from 2014 for some instruments (SLSTR) there are no imager properties so we must use the monochromatic LUTs.

For MODIS there is little difference in the results between using the monochromatic LUTs and the imager LUTs

There is one tar.gz file per instrument/phase combo which extracts into a directory specific to that instrument/phase. The reason why they can't be all put into the same directory as they where before is that the current naming system that the retrieval code uses does not allow differences like between Baran ICE and Baum ICE, with Rayleigh scattering or without, or monochromatic or "imager" as in the case with Baum.

I tried to make the .tar.gz files names clear. They also contain the SVN version number for the LUT code used and the creation date. Along with the LUTs, the files also include all the input files used to run the LUT code so, in theory, by checking out the LUT version used there is enough information for somebody to completely duplicate the LUTs on their own which is intended for people interested in making changes.