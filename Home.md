Welcome to the HyperSupremeStructure-HSC-LSS wiki!

# What do we want to do?

* Prove to ourselves that our different tools work as expected
* Identify problems in data structure or room for improvement
* Prove viability of Fourier-space pipeline and showcase power of systematics deprojection.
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

* Basic flag cuts as recommended by HSC paper (TBC):

       detect_is_primary=True and

       icmodel_flags_badcentroid=False and

       icentroid_sdss_flags=False and

       iflags_pixel_edge=False and

       iflags_pixel_interpolated_center=False and

       iflags_pixel_saturated_center=False and

       iflags_pixel_cr_center=False and

       iflags_pixel_bad=False and

       iflags_pixel_suspect_center=False and

       iflags_pixel_clipped_any=False 

in the WIDE fields.

* Star-galaxy:
 
       iclassification_extendedness = 1

* Depth cut:

       all bands = 24.5

       method = fluxerr

## Redshift code and binning

## l / theta binning

## Some plots 
