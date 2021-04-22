I created a command line version of the Batch Algorithm Processor. It, admittedly, doesn't have great name. It is called Run_All_Tagging_Algorithms_cmd. This is only for advanced users. I don't anticipate many people will use this, so documentation is minimal.

### v1 Release Notes

I have uploaded a command line version of run_all_tagging_algs that uses matlab runtime. It is uploaded to collab under PreVent/Run_All_Tagging_Algorithms_cmd/v1.0
 
You will need to run the executable to install the code and matlab runtime. Then, you will be able to go to the command line and type in the following: 
 
Command Line Input:   `C:\Program Files\University of Virginia\run_all_tagging_algs\application>run_all_tagging_algs path_to_file_to_convert "[]" "[binary array of algorithms to run]"`
 
Example Command Line Input:  `C:\Program Files\University of Virginia\run_all_tagging_algs\application>run_all_tagging_algs V:\Amanda\TestInputFiles\ConvertedUsing1_1_6\NU\20190413000000_PreVent_Prentice_2053_MC3_20190413.hdf5 "[]" "[1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1]"`
 
The results files will be saved in the same directory as the input file.
 
These are the algorithms (and their version numbers) which are available:
 
        'QRS Detection: ECG I',1
        'QRS Detection: ECG II',1
        'QRS Detection: ECG III',1
        'CU Artifact',1
        'WUSTL Artifact',1
        'Brady Detection',1
        'Desat Detection',1
        'Apnea Detection with ECG Lead I',1
        'Apnea Detection with ECG Lead II',1
        'Apnea Detection with ECG Lead III',1
        'Apnea Detection with No ECG Lead',1
        'Periodic Breathing with ECG Lead I',1
        'Periodic Breathing with ECG Lead II',1
        'Periodic Breathing with ECG Lead III',1
        'Periodic Breathing with No ECG Lead',1
        'Brady Detection Pete',1
        'Desat Detection Pete',1
        'Brady Desat',1
        'Brady Desat Pete',1
        'ABD Pete No ECG',2
        'Save HR in Results',1
        'Data Available: Pulse',1
        'Data Available: HR',1
        'Data Available: SPO2_pct',1
        'Data Available: Resp',1
        'Data Available: ECG I',1
        'Data Available: ECG II',1
        'Data Available: ECG III',1