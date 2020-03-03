The formulae for the earth's magnetic field are provided by links at https://www.ngdc.noaa.gov/IAGA/vmod/igrf.html, in the form of fortran code supplied at https://www.ngdc.noaa.gov/IAGA/vmod/igrf12.f.  (These links are valid for version 13 of the calculations, as of March 3, 2020.)

The steps for incorporating this into oce are as follows.
1. Download `igrf12.f` with
```R
download.file("https://www.ngdc.noaa.gov/IAGA/vmod/igrf12.f", "igrf12.f")
```
