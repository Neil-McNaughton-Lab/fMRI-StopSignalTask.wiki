# Subject Information GUI
## 2.1 Subject Information GUI
Presently, PsychoPy’s default General User Interface (GUI) for inputting 
participant information isn't very good and only allows text inputs. To get 
around this limitation I coded a GUI in Tkinter and call 
this GUI as a function prior to the SST. I chose Tkinter because it is included 
as a base package in Python which means that no additional packages need to be 
loaded when using the SST task on other computers.

Figure 4 shows a picture of the GUI. It contains settings that allow the 
participant to indicate their participant number, their handedness, and their 
ethnicity. The are other options such as gender which are Presently
uncommented in the Python script. The last setting present in the GUI is a 
tick box which allows the user to indicate whether or not they would like to 
load the sound settings interface, see section 2.2.

------------------
![](https://raw.githubusercontent.com/Neil-McNaughton-Lab/fMRI-StopSignalTask/main/doc/figures/GUI.png)
<p align="center" style="font-size:5px">
    Figure 4<br />  
    An screenshot of the participant details GUI.
</p>

------------------

### Implementation:
##### PsychoPy:
The section of code used to import the GUI into the SST is located under:
  - 'SETTINGS' -> "ext_scripts" -> ‘”Before Experiment”’

#### Python script:
The function where the Tkinter GUI is coded is found in 
`participant_details_GUI_v2p2.py` under the 
`external_functions` folder of this repository.