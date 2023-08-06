## `PEcAn.data.atmosphere`

**Pull Requests**

| Title | Link |
|---|---|
| Added Integration Tests for `download.CRUNCEP` | [#3203](https://github.com/PecanProject/pecan/pull/3203) |
| Added Integration Tests for `download.ERA5` | [#3207](https://github.com/PecanProject/pecan/pull/3207) |
| Added Integration Tests for `download.AmerifluxLBL` | [#3208](https://github.com/PecanProject/pecan/pull/3208) |

### **`CRUNCEP`**

Lets breakdown the `download.CRUNCEP` function as a PoC(Proof of Concept) to checking file formats. 

  * **Input Parameter Values**
    ```
    outfolder  <- "./cruncepData"
    start_date <- "2000-01-01"
    end_date   <- "2000-12-31"
    lat.in     <- 40
    lon.in     <- -88
    ```

  * **Steps**
    * `download.CRUNCEP` function begins with making a `land_water_mask`. Begin with a download from the `mask_url` into a `maskfile` as specified below.
      > Add test to check if the downloaded file exists in the `outfolder`.

    * Next the function moves to using the `land_water_mask` variable (and its dimensions `lat` and `lon`) from the downloaded file to make the mask. 

      > Add test to check if the downloaded file has the variable `land_water_mask` and it has dimensions `lat` and `lon`.

    * Further the following data access methods are used to download data : 
      1) OpenDAP
      2) ncss (relatively slower but more reliable)
	
    **Note :** 
      
    The `download.CRUNCEP` function possesses a parameter `maxErrors` which can be the max number of times we can make a retry inorder to get the relevant data. This should be given emphasis when making a hit over this API to check if it is up and running.

  * **Results**

***

### **`Fluxnet2015`**

Lets breakdown the `download.Fluxnet2015` function as a PoC(Proof of Concept) to checking file formats.

  * **Input Parameter Values**
    ```
    sitename   <- 'Niwot Ridge Forest/LTER NWT1'
    lat        <-  40.0329
    lon        <- -105.546
    start_date <- "2000/01/01"
    end_date   <- "2014/12/31"
    outfolder  <- "./fluxnetData"
    ```
  * **Steps**
  * **Results**

***
### **`NOAA GEFS`**

Lets breakdown the `download.NOAA_GEFS` function as a PoC(Proof of Concept) to checking file formats.

  * **Input Parameter Values**
    ```
    outfolder <- "./noaa_gefsData" 
    lat.in    <- 45.805925 
    lon.in    <- -90.07961 
    site_id   <- 676
    ```
  * **Steps**
  * **Results**

***

### **`ERA5`**

Lets breakdown the `download.ERA5.old` function as a PoC(Proof of Concept) to checking file formats.

  * **Input Parameter Values**
    ```
    outfolder  <- "./era5Data"
    start_date <- "2010-01-01"
    end_date   <- "2010-02-01"
    lat.in     <- 45.5594
    lon.in     <- -84.6738
    ```

  * **Steps**
    * Download and install (system should have `python` and it's default paths configured): 
      1. `reticulate` : R package
      2. `cdsapi` : Python package

    * Complete the setup for accessing data from the CDS API by following : [How to use the CDS API](https://cds.climate.copernicus.eu/api-how-to#install-the-cds-api-key)

    * 

  * **Results**

***

### **`Ameriflux LBL`**

Lets breakdown the `download.AmerifluxLBL` function as a PoC(Proof of Concept) to checking file formats.

  * **Input Parameter Values** 
    ```
    sitename   <- "US-Akn"
    outfolder  <- "./amerifluxData"
    start_date <- "2011-01-01"
    end_date   <- "2011-12-31"
    ```
  * Steps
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
     
    * Checking for available files in the downloaded zip file.
      ```
      > avail_file <- utils::unzip(output_zip_file, list = TRUE)
                                Name   Length                Date
      1   AMF_US-Akn_BASE_HH_6-5.csv 65679407 2023-03-30 17:48:00
      2 AMF_US-Akn_BIF_20211015.xlsx     7959 2023-02-16 18:59:00
      ```
       > Add a test to check if available files have Half-hourly or Hourly data file.

  * **Results**
    ```
                                            file       host mimetype        formatname
    1 ./amerifluxData/AMF_US-Akn_BASE_HH_6-5.csv pecan_host text/csv AMERIFLUX_BASE_HH
             startdate          enddate            dbfile.name
    1 2011-01-01 00:00 2022-04-26 23:30 AMF_US-Akn_BASE_HH_6-5

    ```
***

## `PEcAn.data.land`
### `NEON`

Lets breakdown the `download_NEON_soilmoist` function as a PoC(Proof of Concept) to checking file formats.

  * **Input Parameter Values**
    ```
    
    ```
  * **Steps**
  * **Results**
