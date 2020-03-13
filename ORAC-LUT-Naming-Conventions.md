# ORAC LUT Naming Conventions

ORAC's main processor is only provided with a folder name to locate look-up tables, such that there are strong constraints on the names of those tables. The following outlines the naming convention used pre-2020.
* SENSOR_Ch X.sad
  * Channel characterisation file for a channel X of SENSOR.
* SENSOR_LUT.FILE
  * Inputs to the look-up table code for SENSOR.
  * LUT specifies the particle type used, which is one of the following:
    * *AXX*) An aerosol table from the CCI. These use mixtures of four particle types (dust, sea salt, and weakly or strongly absorbing fine mode) in the following mixtures,

      | Label | Aerosol type name | % coarse mode by number | % of coarse mode that is dust | % of fine mode that is strongly absorbing |
      | --- | --- | --- | --- | --- |
      | A70 | Dust | 1.0 | 100 | 12.5 |
      | A71 | Polluted dust | 0.2 | 100 | 50.0 |
      | A72 | Light polluted dust | 0.2 | 75 | 25.0 |
      | A73 | Light dust | 0.2 | 75 | 12.5 |
      | A74 | Light clean dust | 0.2 | 50 | 0.0 |
      | A75 | Northern hemisphere background | 0.5 | 25 | 0.0 |
      | A76 | Clean maritime| 1.0 | 100 | 0.0 |
      | A77 | Dirty maritime | 0.5 | 50 | 12.5 |
      | A78 | Polluted maritime | 0.2 | 100 | 12.5 |
      | A79 | Smoke | 0.0 | - | 37.5 |

    * *EYJ*) Volcanic ash, for which various formulations are available but only denoted in the folder name:
      * _A82: Eyjafjallajökull ash as parametrised by Ben Reed.
      * Volz_1973_pumice: A widely used parametrisation by Voltz.
    * *ICE*) Ice cloud, for which various formulations are available but only denoted in the folder name:
      * _baran) Anthony Baran's optical properties.
      * _baum) Bryan Baum's optical properties.
    * *WAT*) Liquid cloud droplets.
  * FILE is one of the following extensions:
    * *driver*) Settings for the LUT generation code.
    * *inst*) Definitions of the instrument channels.
    * *lut*) Defines the grid over which the LUT is evaluated.
    * *mie*) Specification of particle scattering properties.
    * *pres*) Climatological profiles of pressure and temperature.
* SENSOR_LUT_LABEL_ChX.sad
  * A look-up table for channel X of SENSOR.
  * LUT specifies the particle type used, as defined above.
  * LABEL specifies the contents of the file, being one of the following:
    * *Bext*) Extinction coefficient over [Tau, Re]
    * *BextRat*) The ratio of AOD at this wavelength to that at 550nm, which is printed over [Tau, Re] but only saved over [Re] as it's constant over Tau.
    * *EM*) Diffuse emissivity over [Tau, SatZen, Re].
    * *g*) Not read by ORAC, but contains asymmetry parameter over p[Tau, Re].
    * *RBD*) Bi-directional reflectance (R_0v) over [Tau, SatZen, SolZen, RelAzi, Re] followed by diffuse reflectance (R_0d) over [Tau, Solzen, Re].
    * *RD*) Directional reflectance of diffuse light (R_dv) over [Tau, SatZen, Re] followed by diffuse reflectance (R_dd) over [Tau, Re].
    * *TB*) Direct beam transmission (T_00, T_vv) over [Tau, Solzen, Re].
    * *TBD*) Bi-directional transmittance (not used by ORAC) over [Tau, SatZen, SolZen, RelAzi, Re] followed by the diffuse transmission (T_0d, T_vd; T_dv when Ctrl%get_T_dv_from_T_0d) over [Tau, Solzen, Re].
    * *TD*) Diffuse transmission (T_dv when not Ctrl%get_T_dv_from_T_0d) over [Tau, SatZen, Re] followed by diffuse reflectivity over [Tau, Re].
    * *w*) Not read by ORAC, but contains single scatter albedo over [Tau, Re].

It is possible to resolve the spectral lineshape of a channel when generating these tables (rather than just the central wavenumber). This is only denoted in the folder name by appending “_srf”.

It is also possible to exclude the Rayleigh portion of scattering, which is only denoted in the folder name by appending “_no_ray”. This comes after “_sfr” when both are done.