All the Algorithms in BAP v2.0 and HDF5 Viewer v4.0
Algorithm Display Name                |Result Name                         |Version|Prerequisites|Description
--------------------------------------|------------------------------------|-------|-------------|-----------
QRS Detection: ECG I                  |result_qrs(1).qrs                   |2| | Physionet QRS detection algorithm: https://physionet.org/physiotools/physionet-cardiovascular-signal-toolbox/ using ECG Lead I
QRS Detection: ECG II                 |result_qrs(2).qrs                   |2| | Physionet QRS detection algorithm: https://physionet.org/physiotools/physionet-cardiovascular-signal-toolbox/ using ECG Lead II
QRS Detection: ECG III                |result_qrs(3).qrs                   |2| | Physionet QRS detection algorithm: https://physionet.org/physiotools/physionet-cardiovascular-signal-toolbox/ using ECG Lead III
Brady Detection <100                  |/Results/Brady<100                  |2| | Identifies all times when HR <100 (no duration threshold, no joining rules)
Apnea Detection                       |/Results/Apnea                      |3| | The resp (chest impedance) waveform is used to calculate the probability of apnea using the William and Mary Algorithm. The algorithm outputs the continuous probability of apnea as well as discrete apnea events. All available ECG signals are used to filter the chest impedance signal to remove artifact from the hearbeat.
Periodic Breathing                    |/Results/PeriodicBreathing          |2| Apnea Detection v3 | The periodic breathing algorithm grabs the results from the apnea algorithm and runs Mary Mohr's periodic breathing algorithm on it to calculate the probability of being in periodic breathing. Probabilities>0.6 (from Mohr's thesis) are tagged as periodic breathing events.
Brady Detection Pete                  |/Results/Brady<100-Pete             |2| | Pete Nagraj's bradycardia detection algorithm: Bradys are <100 for ECG HR for at least 4 seconds. Joining rule for bradys is 4 seconds
Desat Detection Pete                  |/Results/Desat<80-Pete              |2| | Pete Nagraj's desat detection algorithm: <80% for at least 10 seconds. If two of those events happen within 10 seconds of eachother, join them together as one event
Brady Desat                           |/Results/BradyDesat                 |2| Brady Detection <100 v2, Desat Detection <80 v2 | Brady Desat Algorithm with a 30 second threshold. Any brady within 30 seconds of any desat (in either direction) will count. The tag begins at the start of the earliest event and ends at last endpoint of any of the tags in the merged event.
Brady Desat Pete                      |/Results/BradyDesatPete             |2| Brady Detection Pete v2, Desat Detection Pete v2 | Identical to the above brady desat algorithm, but the Brady Pete and Desat Pete tags are used as inputs.
ABD                                   |/Results/ABD                        |1| Apnea Detection v3, Brady Detection <100 v2, Desat Detection <80 v2 | ABD Algorithm using Hoshik Lee's thresholds as described in ["A new algorithm for detecting central apnea in neonates," Hoshik Lee et al 2012 Physiol. Meas.](https://iopscience.iop.org/article/10.1088/0967-3334/33/1/1)
Data Available: Pulse                 |/Results/DataAvailable:Pulse        |3| | Determine when pulse signal (heart rate from the pulse oximeter) exists. Tag periods of continuous data.
Data Available: HR                    |/Results/DataAvailable:HR           |3| | Determine when HR signal (heart rate from ecg) exists. Tag periods of continuous data.
Data Available: SPO2_pct              |/Results/DataAvailable:SPO2_pct     |3| | Determine when spo2% signal exists. Tag periods of continuous data.
Data Available: Resp                  |/Results/DataAvailable:Resp         |3| | Determine when chest impedance waveform exists. Tag periods of continuous data.
Data Available: ECG I                 |/Results/DataAvailable:ECGI         |3| | Determine when ECG lead I signal exists. Tag periods of continuous data.
Data Available: ECG II                |/Results/DataAvailable:ECGII        |3| | Determine when ECG lead II signal exists. Tag periods of continuous data. 
Data Available: ECG III               |/Results/DataAvailable:ECGIII       |3| | Determine when ECG lead III signal exists. Tag periods of continuous data.
Desat Detection <75                   |/Results/Desat<75                   |1| | 
Desat Detection <76                   |/Results/Desat<76                   |1| | 
Desat Detection <77                   |/Results/Desat<77                   |1| | 
Desat Detection <78                   |/Results/Desat<78                   |1| | 
Desat Detection <79                   |/Results/Desat<79                   |1| | 
Desat Detection <80                   |/Results/Desat<80                   |2| | 
Desat Detection <81                   |/Results/Desat<81                   |1| | 
Desat Detection <82                   |/Results/Desat<82                   |1| | 
Desat Detection <83                   |/Results/Desat<83                   |1| | 
Desat Detection <84                   |/Results/Desat<84                   |1| | 
Desat Detection <85                   |/Results/Desat<85                   |1| | 
Desat Detection <86                   |/Results/Desat<86                   |1| | 
Desat Detection <87                   |/Results/Desat<87                   |1| | 
Desat Detection <88                   |/Results/Desat<88                   |1| | 
Desat Detection <89                   |/Results/Desat<89                   |1| | 
Desat Detection <90                   |/Results/Desat<90                   |1| | 
Desat Detection <91                   |/Results/Desat<91                   |1| | 
Desat Detection <92                   |/Results/Desat<92                   |1| | 
Desat Detection <93                   |/Results/Desat<93                   |1| | 
Desat Detection <94                   |/Results/Desat<94                   |1| | 
Desat Detection <95                   |/Results/Desat<95                   |1| | 
Hourly HR Mean                        |/Results/HourlyHRMean               |1| | 
Hourly Pulse Mean                     |/Results/HourlyPulseMean            |1| | 
Hourly SPO2_pct Mean                  |/Results/HourlySPO2_pctMean         |1| | 
Hourly HR Std                         |/Results/HourlyHRStd                |1| | 
Hourly Pulse Std                      |/Results/HourlyPulseStd             |1| | 
Hourly SPO2_pct Std                   |/Results/HourlySPO2_pctStd          |1| | 
Hourly HR Skewness                    |/Results/HourlyHRSkewness           |1| | 
Hourly Pulse Skewness                 |/Results/HourlyPulseSkewness        |1| | 
Hourly SPO2_pct Skewness              |/Results/HourlySPO2_pctSkewness     |1| | 
Hourly HR Kurtosis                    |/Results/HourlyHRKurtosis           |1| | 
Hourly Pulse Kurtosis                 |/Results/HourlyPulseKurtosis        |1| | 
Hourly SPO2_pct Kurtosis              |/Results/HourlySPO2_pctKurtosis     |1| | 
Max Cross Correlation HR SPO2_pct     |/Results/MaxCrossCorrHR_SPO2_pct    |1| | 
Max Cross Correlation Pulse SPO2_pct  |/Results/MaxCrossCorrPulse_SPO2_pct |1| | 



------------------------------------
# Old Algorithm Table
## Here is a description of all the algorithms in BAP v1.1 and HDF5 Viewer v3.0

Algorithm Display Name                |Result Name                       |Version|Prerequisites|Description
--------------------------------------|----------------------------------|-------|-------------|-----------
QRS Detection: ECG I                  | result_qrs(1).qrs                | 1 | none                                                                         | Physionet QRS detection algorithm: https://physionet.org/physiotools/physionet-cardiovascular-signal-toolbox/ using ECG Lead I
QRS Detection: ECG II                 | result_qrs(2).qrs                | 1 | none                                                                         | Physionet QRS detection algorithm: https://physionet.org/physiotools/physionet-cardiovascular-signal-toolbox/ using ECG Lead II
QRS Detection: ECG III                | result_qrs(3).qrs                | 1 | none                                                                         | Physionet QRS detection algorithm: https://physionet.org/physiotools/physionet-cardiovascular-signal-toolbox/ using ECG Lead III
CU Artifact                           | /Results/CUartifact              | 1 | none                                                                         | Columbia University artifact detection algorithm created by Joe Isler. "HR is compared with PR and data are considered valid only if the difference between HR and lagged PR is > 1 standard deviation from 1h smoothed HR." - Joe Isler. (Boxcar smoothing for 1 hour). Periods of artifact are tagged.
WUSTL Artifact                        | /Results/WUSTLartifact           | 1 | none                                                                         | Epochs with a change greater than 3% between serial data points were judged to be contaminated with motion artifact and are tagged
Brady Detection                       | /Results/Brady<100               | 1 | none                                                                         | Identifies all times when HR <100 (no duration threshold, no joining rules)
Desat Detection                       | /Results/Desat<80                | 1 | none                                                                         | Identifies all times when SPO2% <80 (no duration threshold, no joining rules)
Apnea Detection with ECG Lead I       | /Results/Apnea-I                 | 1 | QRS Detection: ECG I                                                         | The resp waveform is used to calculate the probability of apnea using the William and Mary Algorithm. If the ECG I signal is available, it uses the signal to filter out heartbeats from the chest impedance waveform.
Apnea Detection with ECG Lead II      | /Results/Apnea-II                | 1 | QRS Detection: ECG II                                                        |The resp waveform is used to calculate the probability of apnea using the William and Mary Algorithm. If the ECG II signal is available, it uses the signal to filter out heartbeats from the chest impedance waveform.
Apnea Detection with ECG Lead III     | /Results/Apnea-III               | 1 | QRS Detection: ECG III                                                       |The resp waveform is used to calculate the probability of apnea using the William and Mary Algorithm. If the ECG III signal is available, it uses the signal to filter out heartbeats from the chest impedance waveform.
Apnea Detection with No ECG Lead      | /Results/Apnea-NoECG             | 1 | none                                                                         | The resp waveform is used to calculate the probability of apnea.
Periodic Breathing with ECG Lead I    | /Results/PeriodicBreathing-I     | 1 | Apnea Detection with ECG Lead I                                              | The periodic breathing algorithm grabs the results from the apnea detection with ECG Lead I and runs Mary Mohr's periodic breathing algorithm on it to calculate the probability of being in periodic breathing. Probabilities>0.6 (from Mohr's thesis) are tagged as periodic breathing events.
Periodic Breathing with ECG Lead II   | /Results/PeriodicBreathing-II    | 1 | Apnea Detection with ECG Lead II                                             | The periodic breathing algorithm grabs the results from the apnea detection with ECG Lead II and runs Mary Mohr's periodic breathing algorithm on it to calculate the probability of being in periodic breathing. Probabilities>0.6 (from Mohr's thesis) are tagged as periodic breathing events.
Periodic Breathing with ECG Lead III  | /Results/PeriodicBreathing-III   | 1 | Apnea Detection with ECG Lead III                                            | The periodic breathing algorithm grabs the results from the apnea detection with ECG Lead III and runs Mary Mohr's periodic breathing algorithm on it to calculate the probability of being in periodic breathing. Probabilities>0.6 (from Mohr's thesis) are tagged as periodic breathing events.
Periodic Breathing with No ECG Lead   | /Results/PeriodicBreathing-NoECG | 1 | Apnea Detection with No ECG Lead                                             | The periodic breathing algorithm grabs the results from the apnea detection with No ECG Lead and runs Mary Mohr's periodic breathing algorithm on it to calculate the probability of being in periodic breathing. Probabilities>0.6 (from Mohr's thesis) are tagged as periodic breathing events.
Brady Detection Pete                  | /Results/Brady<100-Pete          | 1 | none                                                                         | Pete Nagraj's bradycardia detection algorithm: Bradys are <100 for ECG HR for at least 4 seconds. Joining rule for bradys is 4 seconds
Desat Detection Pete                  | /Results/Desat<80-Pete           | 1 | none                                                                         | Pete Nagraj's desat detection algorithm: <80% for at least 10 seconds. If two of those events happen within 10 seconds of eachother, join them together as one event
Brady Desat                           | /Results/BradyDesat              | 1 | Brady Detection, Desat Detection                                             | Brady Desat Algorithm with a 30 second threshold. Any brady within 30 seconds of any desat (in either direction) will count. The tag begins at the start of the earliest event and ends at last endpoint of any of the tags in the merged event.
Brady Desat Pete                      | /Results/BradyDesatPete          | 1 | Brady Detection Pete, Desat Detection Pete                                   | Identical to the above brady desat algorithm, but the Brady Pete and Desat Pete tags are used as inputs.
ABD Pete No ECG                       | /Results/ABDPete-NoECG           | 2 | Apnea Detection with No ECG Lead, Brady Detection Pete, Desat Detection Pete | ABD Algorithm with a 30 second threshold. Used Pete's B and D tags along with Apnea-NoECG. The tag begins at the start of the earliest event and ends at last endpoint of any of the tags in the merged event. No order of Apnea, Brady, and Desat is enforced. Just any Apnea, Brady and Desat which all occur within a 30 second window around any of the A,B, and/or D events.
Save HR in Results                    | /Results/HR                      | 1 | none                                                                         | Stores the HR vital sign in the results file. No tags are generated.
Data Available: Pulse                 | /Results/DataAvailable:Pulse     | 1 | none                                                                         | Determine when a pulse signal exists. Tag periods of continuous data.
Data Available: HR                    | /Results/DataAvailable:HR        | 1 | none                                                                         | Determine when a hr signal exists. Tag periods of continuous data.
Data Available: SPO2_pct              | /Results/DataAvailable:SPO2_pct  | 1 | none                                                                         | Determine when a SpO2% signal exists. Tag periods of continuous data.
Data Available: Resp                  | /Results/DataAvailable:Resp      | 1 | none                                                                         | Determine when a resp signal exists. Tag periods of continuous data.
Data Available: ECG I                 | /Results/DataAvailable:ECGI      | 1 | none                                                                         | Determine when an ECGI signal exists. Tag periods of continuous data.
Data Available: ECG II                | /Results/DataAvailable:ECGII     | 1 | none                                                                         | Determine when an ECGII signal exists. Tag periods of continuous data.
Data Available: ECG III               | /Results/DataAvailable:ECGIII    | 1 | none                                                                         | Determine when an ECGIII signal exists. Tag periods of continuous data.
