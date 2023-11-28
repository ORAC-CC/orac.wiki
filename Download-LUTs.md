To download LUTS go to https://gws-access.jasmin.ac.uk/public/oracluts/

The file naming convention is

\textit{platform}\_\textit{instrument}\_\textit{mb}\_\textit{substance}\_\textbf{a}\textit{atmosphericmodel}\_\textbf{p}\textit{microphysicalmodel}\_\textbf{v}\textit{version}\textbf{.nc}\\
where
\begin{description}
	\item\textit{platform}: satellite platform
	\item\textit{instrument}: satellite instrument
	\item\textit{mb}: `m' for monochromatic calculation or `b' for band calculation weighted by the spectral response function
	\item\textit{substance}: composition of the particulate e.g.
	\begin{itemize}
		\item liquid-water
		\item water-ice
		\item aerosol
		\item biomass
		\item volcanic-ash
		\item sulphuric-acid
	\end{itemize}
	\item\textit{atmosphericmodel}: code denoting the atmospheric forward model where\footnote{NB: The atmospheric forward model codes `aerosol', `cloud' and `multilevel' do not constrain the choice of microphysical models.  For example  you could run the `cloud' atmospheric forward model using the `biomass'   microphysical model}
	\begin{itemize}
		\item 00: cloud atmospheric forward model, no Rayleigh scattering
		\item 01: cloud atmospheric forward model, includes Rayleigh scattering
		\item 1X: aerosol atmospheric forward model, where X denotes the gaseous model where
		\begin{itemize}
		  \item [1] = `Tropical Atmosphere'
		  \item [2] = `Midlatitude Summer'
		  \item [3] = `Midlatitude Winter'
		  \item [4] = `Subarctic Summer'
		  \item [5] = `Subarctic Winter'
		  \item [6] = `1976 US Standard'
	  \end{itemize}
  \end{itemize}
  \item\textit{microphysicalmodel}: Three digit code to represent particle microphysics.  Backwards compatible with old LUT naming e.g. a70 for aerosol dust model
  \item\textit{version}: LUT version
\end{description}

The LUTs without the "imager" tag are monochromatic where the optical properties are taken at the center of the channel. These use Bryan's "spectral" properties provided as a function wavelength at a resolution safe for linear interpolation to the exact wavelength of interest. The imager LUTs are where Bryan convolves the "spectral" properties to the instrument channel response functions. These properties are provided as a function of instrument channel. Since the properties are from 2014 for some instruments (SLSTR) there are no imager properties so we must use the monochromatic LUTs.

For MODIS there is little difference in the results between using the monochromatic LUTs and the imager LUTs

There is one tar.gz file per instrument/phase combo which extracts into a directory specific to that instrument/phase. The reason why they can't be all put into the same directory as they where before is that the current naming system that the retrieval code uses does not allow differences like between Baran ICE and Baum ICE, with Rayleigh scattering or without, or monochromatic or "imager" as in the case with Baum.

I tried to make the .tar.gz files names clear. They also contain the SVN version number for the LUT code used and the creation date. Along with the LUTs, the files also include all the input files used to run the LUT code so, in theory, by checking out the LUT version used there is enough information for somebody to completely duplicate the LUTs on their own which is intended for people interested in making changes.