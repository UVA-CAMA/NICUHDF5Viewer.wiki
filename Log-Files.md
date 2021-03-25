Using NICUHDF5Viewer v4.0 or later or BAP vX.X or later will generate a log.mat file alongside each result file. The log file contains 
* A list of all the algorithms that were called to run on a particular file
* The version number of those algorithms
* Whether that algorithm was successful
* An error stacktrace (if the algorithm was unsuccessful)
* The name of the source (hdf5) file

[[/images/LogFileStructure/LogFile.PNG|LogFile.png]]

The log file is cleared out and regenerated with each run of a batch of algorithms on a particular file. This allows us to debug a particular run of the batch algorithm processor (or viewer) and not get lost digging through old errors that have since been repaired. 