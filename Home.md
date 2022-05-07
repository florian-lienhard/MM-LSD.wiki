# **Welcome to the MM-LSD wiki!**

## **To run MM-LSD:**
In MM-LSD folder, run:<br/>

_python MM-LSD.py yourtarget_<br/>

All code is written in Python, no need to compile. Clone repository and check whether everything works: _python MM-LSD.py Sun_.<br/>
This code was tested on HARPS-N spectra using Ubuntu 18 and macOS Monterey (version 12.3.1).<br/>
You need RASSINE installed on your system (also check requirements.txt).

## Recipe:
* Create ./stars/yourtarget folder and save input.py file in there.
* Check input.py for folder structure and inputs.
* Save S2D (echelle order spectra), S1D (merged to 1D), CCF files to ./data/yourtarget (you can change this in the input.py file).<br/>
* Get VALD3 file containing spectral line data for your target (go to http://vald.astro.uu.se/, create profile, extract stellar with your stellar parameters). Call this file yourtarget.txt and save it in ./VALD_files. If no star-specific VALD3 is provided, the given VALD3 file for the Sun is used.
* Only once: set spectrum_name to cwd+'/spectra_library/stars/spec_toreduce.csv' in Rassine_config.py. Set feedback to False. Set par_stretching to 'auto_0.5' (other options might be more suitable for your spectra).
* Optional: Save telluric transmission files in ./tellurics_fits (check ./helper_functions/classes.py: get_tapas_transmittance function for format).

* Run _python3 MM-LSD.py yourtarget_ in MM-LSD folder.

* Check output in ./stars/yourtarget/results*.

## Other pipelines

Either:<br/>
Update preprocessing.py to read your files.

Or:<br/>
Have a look at the pkl and csv files in ./data/Sun/processed. These are the only files that will be read after the preprocessing step. Skip the preprocessing step in MM-LSD.py.

If your spectra extend beyond the HARPS-N wavelength range (383 to 690 nm), add an appropriate telluric transmission file to ./telluric_fits.

