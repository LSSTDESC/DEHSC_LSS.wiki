Welcome to the HyperSupremeStructure-HSC-LSS wiki!

# What do we want to do?

* Prove to ourselves that our different tools work as expected
* Identify problems in data structure or room for improvement
* Prove viability of Fourier-space pipeline and showcase power of systematics deprojection.
* Cross-check with a configuration space analysis.
* Currently only LSS analysis of HSC data
* Can we go after magnification?
* Maybe galaxy bias measurement?


# Some resources

HSC-DR1 paper: https://arxiv.org/pdf/1702.08449.pdf

HSC-DR1 photozs: https://arxiv.org/pdf/1704.05988.pdf

NaMaster paper: https://arxiv.org/pdf/1809.09603.pdf

HSC-Year1 shear catalog: https://arxiv.org/pdf/1705.06745.pdf

HSC-Year1 shear cosmology: https://arxiv.org/pdf/1809.09148.pdf

HSC project living slides:
https://docs.google.com/presentation/d/1R35XXV0Ho0qXv7y666qTVPzLOlwrg3_6SXo1yzafZyc/edit#slide=id.p3

LSS general notes, including minutes from telecons:
https://docs.google.com/document/d/1fRSv5x1JnIHwv0p1bVBddTREOR0NCUbmaBBNR53gOcs/edit#

# 'Fiducial' selection

## Galaxy selection

* Basic flag cuts. This is a combination of the cuts used for the shear sample and of the strict photometry cuts. To omit the latter, and use only the shear sample cuts, remove all cuts on bands other than `i` below. We have also explored this case as a departure from the fiducial one.:

       forced.detect_is_primary=True and
       forced.icmodel_flags_badcentroid=False and
       forced.gcentroid_sdss_flags=False and
       forced.rcentroid_sdss_flags=False and
       forced.icentroid_sdss_flags=False and
       forced.zcentroid_sdss_flags=False and
       forced.ycentroid_sdss_flags=False and
       forced.gflags_pixel_edge=False and
       forced.rflags_pixel_edge=False and
       forced.iflags_pixel_edge=False and
       forced.zflags_pixel_edge=False and
       forced.yflags_pixel_edge=False and
       forced.gflags_pixel_interpolated_center=False and
       forced.rflags_pixel_interpolated_center=False and
       forced.iflags_pixel_interpolated_center=False and
       forced.zflags_pixel_interpolated_center=False and
       forced.yflags_pixel_interpolated_center=False and
       forced.gflags_pixel_saturated_center=False and
       forced.rflags_pixel_saturated_center=False and
       forced.iflags_pixel_saturated_center=False and
       forced.zflags_pixel_saturated_center=False and
       forced.yflags_pixel_saturated_center=False and
       forced.gflags_pixel_cr_center=False and
       forced.rflags_pixel_cr_center=False and
       forced.iflags_pixel_cr_center=False and
       forced.zflags_pixel_cr_center=False and
       forced.yflags_pixel_cr_center=False and
       forced.gflags_pixel_bad=False and
       forced.rflags_pixel_bad=False and
       forced.iflags_pixel_bad=False and
       forced.zflags_pixel_bad=False and
       forced.yflags_pixel_bad=False and
       forced.iflags_pixel_suspect_center=False and
       forced.iflags_pixel_clipped_any=False and
       forced.gcmodel_flux_flags=False and
       forced.rcmodel_flux_flags=False and
       forced.icmodel_flux_flags=False and
       forced.zcmodel_flux_flags=False and
       forced.ycmodel_flux_flags=False and
       forced.gflux_psf_flags=False and
       forced.rflux_psf_flags=False and
       forced.iflux_psf_flags=False and
       forced.zflux_psf_flags=False and
       forced.yflux_psf_flags=False and
       meas.ideblend_skipped=False

in the WIDE fields.

* Star-galaxy:
 
       iclassification_extendedness = 1

* Depth cut:

       dust-corrected i = 24.5
       method = fluxerr

* Angular mask. Our fiducial choice is the default bright-object mask, provided in the DR1 public database. This is the so-called "Sirius" mask, which cuts out regions around bright stars and galaxies. The corresponding cuts are:

       iflags_pixel_bright_object_center=False and
       iflags_pixel_bright_object_any=False

We have also explored the alternative "Arcturus" mask (https://arxiv.org/abs/1705.00622), which only cuts out stars, and uses a different masking radius. To use it, we had to download the code provided with the paper and run it on the downloaded catalogs to provide them with an additional `mask_Arcturus` flag. We use this mask as a departure from the fiducial choice.

## Redshift code and binning
### Code details
The HSC team provides the PDFs from different algorithms for the different fields. We download these PDFs for all WIDE and DEEP fields (11 in total) for a few algorithms, using `get_pdfs.sh`. These files are in `/global/cscratch1/sd/awan/hsc_pdfs/`

Since these PDFs are for different patches in each field, we need to id-match the objects in the processed catalog so that we only use the PDFs that correspond to the objects in our cleaned catalog. This is done by `bash_match_all_pdfs.sh` which runs `match_pdfs.py`. These matched PDFs are in `/global/cscratch1/sd/awan/hsc_matched_pdfs/`

With the PDFs at hand, we calculate the S/N expected as a function of the number of bins; the details are discussed in [#16](https://github.com/LSSTDESC/HyperSupremeStructure-HSC-LSS/issues/16). The analysis is done by `bash_get_sn.sh`, which calls `get_sn_photoz_bins.py`. The output plots are in `/global/cscratch1/sd/awan/lsst_output/hsc_output`; some of them are shown in `hsc_sn_calculation.ipynb` 

### Decisions
Given the SN vs. Nbin variation for the larger WIDE fields (XMMLSS, VVDS), we find that the SN plateaus for ~Nbin>7, with the fractional increase in SN decreasing with Nbin>=4. Therefore, for our analysis, we will use Nbin 4 and 6, with 0.15, 0.50, 0.75, 1.0, 1.5 as the bin edges for Nbin=4 and 0.15, 0.44, 0.59, 0.76, 0.92, 1.16,  1.5 for Nbin=6. These bin edges were found using z_best from ephor_ab as the point estimator with dn/dz calculated using z_MC histograms. 

## l / theta binning

For our power spectrum measurements, we use top-hat bandpowers with the following edges (stored in `ell_binning/ell_bins_200.txt`)

       100.0    200.0
       200.0    300.0
       300.0    400.0
       400.0    600.0
       600.0    800.0
       800.0   1000.0
      1000.0   1400.0
      1400.0   1800.0
      1800.0   2200.0
      2200.0   3000.0
      3000.0   3800.0
      3800.0   4600.0
      4600.0   6200.0
      6200.0   7800.0
      7800.0   9400.0

These have been chosen as a compromise between resolution and inter-band uncorrelatedness.

## Some plots 
