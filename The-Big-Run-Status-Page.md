"The Big Run" is ongoing! The sites have been tasked with using BAP v2.0 and MergeTags v2.0 on all of their data. 

Here is the status as known to the LDCC:

| Site          |CWRU         | NU          |WUSTL        |UAB          |UM           |Total      |
|---------------|-------------|-------------|-------------|-------------|-------------|-----------|
|Received Email | 3/31/21     | 3/31/21     | 4/2/21      | 4/1/21      | 4/2/21      |           |
|Files Converted| N/A         | Complete    | Complete    | Complete    | Running     |           |
|BAP            | Complete    | Complete    | Complete    | Complete    | Running     |           |
|Results Merged | Complete    | 136 sent    | Complete    | Complete    | 158 sent    | 718 sent  |
|10 HDF5 Files  | 4/2/21      | 4/7/21      | 3/5/21 (not @30 DOA) | 4/3/21 | 4/23/21 |           |
|Logs Checked   | 100 checked | 136 checked | 59 checked  | 265 checked | 158 checked |718 checked|
|Final Status   | Complete but needs filter | Complete!   | Complete!   | Complete!   |             |  |
|Total Expected | 100         | 137         | 59          | 265         | 176         | 737 |
|Issue reported |             | Excluded from study:2008 |             |             |An inadvertent ~8 week gap in the DWC recorded data: 4103, 4112, 4134, 4139, 4152, 4154, 4155; UFC conversion failure: 4167, 4169, 4172, 4175; Result might not sent: 4042, 4053, 4054, 4060, 4156, 4174; Result extreme small: 4118, 4119, 4175
| |
## CWRU
* SPEED TEST: Julie ran one infant with 89 twelve hr files (~44 days of data).
    * Took ~25sec per file and total of 37min to run
    * CPU time ranged from 15-33%
    * memory increased from 27% before program to ~31% during with 640-1400MB
* Need to re-run with filtering

## NU
* About 40% of the cohort uses medi files, which will need to be reconverted
* The rest of the files are stp files, which will not need to be reconverted
* Needed command line version of BAP - created it and posted it here: https://github.com/amedwards/NICUHDF5Viewer/wiki/BAP-Command-Line
* Issue in medi files: https://github.com/UVA-CAMA/NICUHDF5Viewer/issues/28 - medi files were not converted with newest version of file converter (they were converted with 1.1.7). NU must have grabbed the wrong files - they are looking into it.
* Issue in stp files: https://github.com/UVA-CAMA/NICUHDF5Viewer/issues/25 - same as issue in WUSTL files with redundant timestamps. Issue is rare, so will not fix.

## WUSTL
* Explanation of the (non)issue with hdf5 files from stp: https://github.com/UVA-CAMA/NICUHDF5Viewer/issues/25
* Done!

## UAB
* Done!

## UM
* Need to export from Philips data warehouse a good number of the recently enrolled patients and some are still<40 w
* medi files will need to be reconverted
* Converting and running BAP in parallel
* Apnea algorithm glitch determined to not be a problem, BAP run may continue. See error details here https://github.com/amedwards/NICUHDF5Viewer/issues/20
* SpO2 signal occasionally missing: patch in next release: https://github.com/UVA-CAMA/NICUHDF5Viewer/issues/27

## LDCC
* Transferred file location:
    * Apnea files for Karen to review are located here: CAMA\PreVent\ApneaValidationKaren
    * ResultsMerged and LogMerged files are here: CAMA\PreVent\MergedResults_BAP2_0