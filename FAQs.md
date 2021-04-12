### Are the apnea tags in the BAP 2 seconds? And then for “ABD” the algorithm requires A to be 10 seconds?

The apnea tags use the following rules from Hoshik’s paper, which don’t necessarily limit the shortest possible apnea to 10 seconds. These rules are used for both the apnea algorithm as well as the ABD algorithm in the BAP.

"(1) Define the ‘weighted apnea duration’ (WAD) as the area under the probability of apnea curve P(t), beginning when that probability increases through 0.1, and ending when it decreases through 0.1. (2) Ignore all events with WAD less than 2 s. (3) Ignore all events having WAD less than 5 s unless the event is within 5 s of another event. (4) Combine events if they are separated by less than 3 s."

While the introduction to Hoshik’s paper mentions the 10 second threshold, I don’t believe (I could be wrong) that his computation sets a specific threshold at 10 seconds. He computes all possible apneas and then bins them by the duration of the apnea (ex. ABD-10, ABD-30). Since we don’t have a specific ABD-duration threshold for PreVent, I did the computation exactly the same way. We can group the apneas after the fact if necessary into duration bins (In other words, we can select for only 10 second apneas after the fact). I store the weighted apnea duration in the tags so we can easily filter by the same metric as Hoshik.

### When doing a file conversion, we get an xml file. What is this file for?

Great question about the xml files! I am assuming you are talking about the .xml files that are generated when converting stp files using the UFC. When stp files are converted to hdf5, there is actually a hidden intermediate step in there. The UFC first calls a script from bedmaster to get the data out of the proprietary secretive stp file format. Bedmaster’s unpacking command expands the compressed stp file into a really big xml file. Then the UFC reads that xml file and puts it in hdf5 format. The stp to xml conversion is the slowest part of the process (and one we can’t speed up because it isn’t our code). We keep the xml file around after the process in case we ever needed you to reconvert stp files with a newer version of the UFC. In this circumstance, we could theoretically tell you that you could convert directly from xml to hdf5 to save yourself some time. However this is unlikely. 

Note: Bedmaster does occasionally update their xml unpacker tool, and we hope it is unlikely that you would ever need to reconvert unless Bedmaster’s tool itself was discovered to be broken in some way that we currently have no idea about (in which case the old xml wouldn’t help you!). Again, this is unlikely.

### I'm having trouble getting the Batch Algorithm Processor to generate anything for the periodic breathing algorithms when I select those.  I'm not sure if it's that I don't have the right data to run the algorithms of if it's another issue.  

The periodic breathing algorithms only run if the QRS detection has already been run (this was actually a design choice and not a bug - as rare as it is to say that and genuinely mean it - it's true! haha).