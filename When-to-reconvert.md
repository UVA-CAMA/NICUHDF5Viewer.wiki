So, you have an HDF5 file and you want to know if it has been converted with a new-enough version of the UFC. Here is how you figure that out!

Start by figuring out what version of UFC it was converted with. To do that, check out [[What UFC Version Is This HDF5 File From]]. Then, depending on your source file type, use the following list to determine whether or not to re-convert. Note, if you don't know your source file type, go to Matlab and type `h5readatt('PathToYourFile','/','Source Reader')`.

STP XML: 
* No change in UFC v1.4.0
* Best if using 1.2.0 (build 0119e4b3) or later (max and mins have been added to the hdf5 file)
* Must reconvert if converted using 1.1.0 (build ee05b9a6) or earlier

Data Warehouse Connect: 
* No change in UFC v1.4.0
* Must use UFC 1.2.0 (build 0119e4b3) or later

TDMS: 
* Must use UFC v1.4.0

WFDB: 
* No change in UFC v1.4.0
* Must use UFC 1.2.0 (build 0119e4b3) or later