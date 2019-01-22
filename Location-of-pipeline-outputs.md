# Location of pipeline outputs

The outputs of the new `ceci` pipeline (see PR https://github.com/LSSTDESC/HyperSupremeStructure-HSC-LSS/pull/40 until it's been merged) can be found in the following files:
* `/global/cscratch1/sd/damonge/HSC_ceci/` contains all the raw data as well as sub-folders with the output for each field.
* `/global/cscratch1/sd/damonge/HSC_ceci/WIDE_<field_name>_<mask_name>_out` contains all the pipeline outputs for field `<field>` analyzed with mask `<mask>`, where `<field>` can be one of our 6 fields (GAMA09H, GAMA15H, HECTOMAP, VVDS, WIDE12H or XMMLSS) and `<mask>` is either "sirius" or "arcturus". Inside this file you can find all intermediate maps (including depth maps, contaminant maps, number counts maps and masks) and catalogs (cleaned catalog and associated photo-z pdfs).
* Inside this directory you can also find folders with names such as: `cov<cov_t>_noi<noi_t>_msk<mask_name>_<w_or_wo>ssc_msksyst<syst_mask>_dpj<dpj_level>0_dpb_bands<marg_band>`
Here:
  * `<cov_t>` is either `ana` or `sim` for analytical or simulated Gaussian covariances.
  * `<noi_t>` is either `ana` or `sim` for analytical or simulated noise biases.
  * `<mask_name>` is `sirius` or `arcturus`, as above.
  * `<w_or_wo>` is `w` or `wo`, depending on whether or not you've estimated the SSC contribution to the covariance.
  * `<syst_mask>` is 1 or 0, depending on whether or not you have masked the regions most contaminated by systematics.
  * `<dpj_level> is 0 or 1, depending on the number of contaminant templates you've deprojected. `dpj0` corresponds to deprojecting 1 depth map, 1 dust map, 1 star map and airmass, sky noise and seeing in all bands (for a total of 18 maps). `dpj1` corresponds to the same set as `dpj1` and ccdtemp, ellipt, exptime, nvisit and skylevel in all bands (for a total of 43 maps). `dpj1` is currently more unstable, so I'd suggest using `dpj0` for the time being.
  * `<marg_band> is 1 or 0, depending on whether or not you've marginalized the observing condition maps over all bands.
Not all the options above are currently explored, but most of the relevant ones are
* Inside this folder you'll find the following files (as well as other less relevant ones):
  * `power_spectra_wdpj.sacc` - Power spectra including contaminant deprojection. These files also include a covariance matrix and all bandpower window functions.
  * `power_spectra_wdpj.sacc` - Power spectra without contaminant deprojection. These files also include a covariance matrix and all bandpower window functions.
  * `noi_bias.sacc` - Power spectrum noise bias. These files do not contain covariance or windows.
  * `dpj_bias.sacc` - Power spectrum deprojection bias. These files do not contain covariance or windows. Note that this bias has already been subtracted from the power spectrum stored in `power_spectra_wdpj.sacc`, so this file is mostly there in case we want to plot it.

For the time being I would suggest using the files in directories 
`/global/cscratch1/sd/damonge/HSC_ceci/WIDE_<field_name>_sirius_out/covana_noiana_msksirius_wssc_msksyst0_dpj0_dpb_bands1`
or
`/global/cscratch1/sd/damonge/HSC_ceci/WIDE_<field_name>_sirius_out/covsim_noiana_msksirius_wssc_msksyst0_dpj0_dpb_bands1`
for either analytical or simulated covariances.

For the time being I'd suggest focusing