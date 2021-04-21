"The Big Run" is ongoing! The sites have been tasked with using BAP v2.0 and MergeTags v2.0 on all of their data. 

Here is the status as known to the LDCC:

| Site          |CWRU         | NU          |WUSTL        |UAB          |UM           |
|---------------|-------------|-------------|-------------|-------------|-------------|
|Received Email | 3/31/21     | 3/31/21     | 4/2/21      | 4/1/21      | 4/2/21      |
|Files Converted| N/A         | ~60% done   | Complete    | Complete    |             |
|BAP            | Complete    |             | Complete    | Running     | Running     |
|Results Merged | Complete (100 sent) |     | Complete (59 sent) | 220 sent    |             |
|10 HDF5 Files  | 4/2/21      | 4/7/21      | 3/5/21 (not @30 DOA) | 4/3/21 |         |
|Logs Checked   | 100 checked |             | 55 checked  | 220 checked |             |
|Complete       | Complete!   |             |             |             |             |

## CWRU
* Finished running BAP
* Julie ran one infant with 89 twelve hr files (~44 days of data).
    * Took ~25sec per file and total of 37min to run
    * CPU time ranged from 15-33%
    * memory increased from 27% before program to ~31% during with 640-1400MB
* Merge logs glitch on files 30, 52, 87, 88

## NU
* About 40% of the cohort uses medi files, which will need to be reconverted
* The rest of the files are stp files, which will not need to be reconverted
* Will do processing serially?

## WUSTL
* Running BAP on last participant on 4/9
* Merging files and uploading is next
* Four files ran into an error in QRS detection. Ryan sent me the offending hdf5 file so I can patch the problem. This error caused the QRS detection algorithm as well as the dependent Apnea, and ABD algorithms to also fail. Doug looked into it. Problem may have occurred in the raw file. Getting xml file from Ryan Colvin to send to Ryan Bobko for review.

## UAB
* Each hdf5 file seems to take about 1 minute to run BAP
* Running 3 instances of BAP at once
* Ran into a problem with last 45 infants - BAP is not overwriting old results files. Asked Ambal to delete and rerun.
* 3 other infants have problem files - asked Ambal to re-run those 3

## UM
* Need to export from Philips data warehouse a good number of the recently enrolled patients and some are still<40 w
* medi files will need to be reconverted
* Will start processing asap
* Will do both processes in parallel

## LDCC
* Transferred file location:
    * Apnea files for Karen to review are located here: CAMA\PreVent\ApneaValidationKaren
    * ResultsMerged and LogMerged files are here: CAMA\PreVent\MergedResults_BAP1_4
