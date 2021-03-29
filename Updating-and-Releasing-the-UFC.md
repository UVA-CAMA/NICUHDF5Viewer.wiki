This is for advanced users only! If you are just using our software, don't worry about this page. If you are in charge of releasing new versions of this software, this is for you!

* Ryan Bobko makes new versions of the fmtcnv software and puts them in CAMA\PreVent\UVA\fmtcnv. 
* Copy the newest fmtcnv version to CAMA\Amanda\fmtcnv_allversions for safekeeping and rename the folder to fmtcnv_vX.X.X.
* Paste this new folder here as well: CAMA\Amanda\JavaProjects\UniversalFileConverterGUIv05
* I package up all my releases in Java Eclipse
* Open UFCMain.java and change the following:
    * Update the UFC version number on line 101 here: `bwconv.write("Using Universal File Converter v1.4.0"); bwconv.newLine();`
    * Update the UFC version number on line 102 here: `bwconv.write("(UFC_v1.4.0)");  bwconv.newLine();`
    * Update the version number of fmtcnv on line 103 here: `bwconv.write("Using fmtcnv_v4.3.2");  bwconv.newLine();`
    * If the version of the Stp toolkit ever changes, update it on line 104 here: `bwconv.write("Using StpToolkit_8.4");  bwconv.newLine();`
    * If the version of the Stp toolkit ever changes, update it on line 268 as well: `String command1 = currentfile + "\\StpToolkit_8.4\\StpToolkit.exe \"" + myfilename + "\" " + monitoringsystem + deidentifyparam + " -o \"" + fullxmlfilepath + "\" -v" + savewaveformstoggle; `
    * Update the version number of fmtcnv on line 323 here: `String command2 = currentfile + "\\fmtcnv_v4.3.2\\formatconverter --to " + outputfiletype + " \"" + myfilename + "\" " + justonexml + " " + breakornobreak + savewaveformstogglefmtcnv + " --localtime --pattern \"" + destfoldernew + "\\%i_%s.%t\"";`
* Save the above changes
* Export the new jar file by doing the following:
    * Go to File>Export
    * Select Java>Runnable JAR file
    * The Launch configuration should be "UFCRunner - UniversalFileConverterGUIv05" (mine shows up as UFCRunner (2) - UniversalFileConverterGUIv05)
    * Set the export destination to be CAMA\Amanda\UFC_vX.X.X\UFC_vX.X.X.jar
    * Choose "Package required libraries into generated JAR
    * Do not select "Save as ANT script"
    * Hit "Finish"
* Now go to your directory CAMA\Amanda\UFC_vX.X.X and paste the fmtcnv_vX.X.X folder in there (yes - keep the folder as fmtcnv_vX.X.X)
* Copy the following from a previous version of UFC and paste into your UFC_vX.X.X folder
    * StpToolkit_8.4
    * tmp (an empty folder that is necessary for fmtcnv to run) 
    * How to Use UFC_v1.0.x.png
    * ConversionLogFiles (be sure to empty this folder out before packaging it up for release!!!)
* Update the .bat file from a previous version of UFC to work with the new UFC
    * Edit the .bat file using notepad or notepad ++ 
    * Change the single line of code in this .bat file to use your new UFC version number
    * Rename the file to contain the new UFC version number
    * The reason this .bat file exists is that some computer security systems don't let the users directly run the .jar file, so we created this batch file for them to run instead. Plus, when you use the .bat file, you can see the output scrolling by as you go, which is nice!
* Zip up your UFC_vX.X.X folder and keep the zipped folder within CAMA/Amanda as well. This zipped folder is what you will send out.
* Make sure to commit the newest changes to the GitHub repository.