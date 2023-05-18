### **`CRUNCEP`**

 * Lets breakdown the `download.CRUNCEP` function as a PoC(Proof of Concept) to checking file formats. 
  
`download.CRUNCEP` function begins with making a `land_water_mask`. Begin with a download from the `mask_url` into a `maskfile` as specified below.

```
mask_url <- paste0(
   "https://thredds.daac.ornl.gov/thredds/ncss/ornldaac/1220/",
   "Mstmip_driver_global_hd_landwatermask_v1.nc4",   "?var=land_water_mask&disableLLSubset=on&disableProjSubset=on&horizStride=1&",
"accept=netcdf"
)
maskfile <- file.path(".", "cruncep_landwater_mask.nc")
utils::download.file(mask_url, maskfile)

TERMINAL -------------------------------------------------------------------------------------------------------------
trying URL 'https://thredds.daac.ornl.gov/thredds/ncss/ornldaac/1220/mstmip_driver_global_hd_landwatermask_v1.nc4?var=land_water_mask&disableLLSubset=on&disableProjSubset=on&horizStride=1&accept=netcdf'
Content type 'application/x-netcdf' length 268944 bytes (262 KB)
==================================================
downloaded 262 KB
```

Adding a test to check if the file was downloaded to the desired location or not.

```
test_that("File exists at desired location", {
  # Set the desired file path
  file_path <- "./cruncep_landwater_mask.nc"
  
  # Check if file exists at desired location
  expect_true(file.exists(file_path))
})
```

Next the function moves to using the land_water_mask variable (and its dimensions lat and lon) from the downloaded file to make the mask. Thus adding test to check if the downloaded file has the variable land_water_mask and it has dimensions lat and lon : 

```
test_that("Downloaded ncfile contains land_water_mask variable with dimensions lon and lat", {
  # Open the netCDF file
  ncfile <- nc_open("./cruncep_landwater_mask.nc")
  
  # check if `land_water_mask` is a variable in the downloaded file
  expect_true("land_water_mask" %in% names(ncfile$var))
  
  # Check the dimensions of `land_water_mask` variable
  expect_equal(ncfile$var$land_water_mask$dim[[1]]$name, "lon")
  expect_equal(ncfile$var$land_water_mask$dim[[2]]$name, "lat")
  
  # Close the netCDF file
  nc_close(ncfile)
})
```

Further the following data access methods are used to download data which will be tested accordingly : 
1) OpenDAP
2) ncss (relatively slower but more reliable)
	
The `download.CRUNCEP` function possesses a parameter `maxErrors` which can be the max number of times we can make a retry inorder to get the relevant data. This should be given emphasis when making a hit over this API to check if it is up and running.

***

### **`Fluxnet2015`**


***
### **`NOAA GEFS`**

***

### **`ERA5`**

***

### **`Ameriflux LBL`**

Lets breakdown the `download.AmerifluxLBL` function as a PoC(Proof of Concept) to checking file formats.

* Input Parameter Values: 
  ```
  > sitename <-"US-Akn"
  > outfolder <- "./amerifluxData"
  > start_date <-"2011-01-01"
  > end_date <- "2011-12-31"
  ```
* Steps:
  * The `download.AmerifluxLBL` uses the `ameriflux` package to download data.
     `amerifluxr::amf_download_base` function is used to download AmeriFlux BASE data product.

     Argument to `amerifluxr::amf_download_base` function:
      
     | Argument Name | Description |
     |---|---|
     | `user_id` | AmeriFlux account username (character) |
     | `user_email` | AmeriFlux account user email (character) |
     | `site_id` | A scalar or vector of character specifying the AmeriFlux Site ID (CC-Sss) |
     | `data_product` | Defaulted to "BASE-BADM" |
     | `data_policy` | "CCBY4.0" or "LEGACY" |
     | `agree_policy` | TRUE/FALSE (Acknowledgement of agreement to the AmeriFlux Data use policy) |
     | `intended_use` | Defaulted to "model" |
     | `intended_use_text` | Defaulted to "PEcAn download" |
     | `out_dir` | Output directory for downloaded data |
     | `verbose` | TRUE/FALSE (Show feedback on download progress) |

* Results:
  ```
                                          file       host mimetype        formatname
  1 ./amerifluxData/AMF_US-Akn_BASE_HH_6-5.csv pecan_host text/csv AMERIFLUX_BASE_HH
           startdate          enddate            dbfile.name
  1 2011-01-01 00:00 2022-04-26 23:30 AMF_US-Akn_BASE_HH_6-5

  ```
***



