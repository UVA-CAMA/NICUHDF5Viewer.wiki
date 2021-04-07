"The Big Run" is ongoing! The sites have been tasked with using BAP v2.0 and MergeTags v2.0 on all of their data. 

Here is the status as known to the LDCC:

| Site          |CWRU        | NU         |WUSTL       |UAB         |UM          |
|---------------|------------|------------|------------|------------|------------|
|Received Email | 3/31/21    | 3/31/21    | 4/2/21     | 4/1/21     | 4/2/21     |
|Files Converted| N/A        | ~60% done  | Complete   | Complete   |            |
|BAP            | Running    |            | Running    | Running    |            |
|Results Merged | 30 sent    |            | 21 sent    | 40 sent    |            |
|10 HDF5 Files  | 4/2/21     |            | 3/5/21 (not @30 DOA) | 4/3/21     |            |
|Logs Checked   | 29 checked |            | 20 checked | 40 checked |            |
|Complete       |            |            |            |            |            |

## CWRU
* Running BAP
* Julie ran one infant with 89 twelve hr files (~44 days of data).
    * Took ~25sec per file and total of 37min to run
    * CPU time ranged from 15-33%
    * memory increased from 27% before program to ~31% during with 640-1400MB
* Checked first 29 log files - no errors
* Merge tags glitch on file #30

## NU
* About 40% of the cohort uses medi files, which will need to be reconverted
* The rest of the files are stp files, which will not need to be reconverted

## WUSTL
* Running BAP
* One file ran into an error in QRS detection. Ryan is sending me the offending hdf5 file so I can patch the problem. This error caused the QRS detection algorithm as well as the dependent Apnea, and ABD algorithms to also fail.

## UAB
* Each hdf5 file seems to take about 1 minute to run BAP
* Running 3 instances of BAP at once
* Checked first 40 log files - no errors!

## UM
* Need to export from Philips data warehouse a good number of the recently enrolled patients and some are still<40 w
* medi files will need to be reconverted
* Will start processing asap
* Will do both processes in parallel

## LDCC
* Transferred file location:
    * Apnea files for Karen to review are located here: CAMA\PreVent\ApneaValidationKaren
    * ResultsMerged and LogMerged files are here: CAMA\PreVent\MergedResults_BAP1_4
