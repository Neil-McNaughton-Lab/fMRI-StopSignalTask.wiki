# Inter Stimulus Interval
## 1.4 – ISI delay, 4]:
Once the stimuli have been shown to the subject there is a short ISI whose time 
is chosen to ensure the time from the onset of the arrow stimuli to the onset
of the feedback stimuli is always 1 s. In PsychoPy this is achieved by 
calculating the remaining time by subtracting the participants reaction time 
from 1 s and delaying the onset of the feedback by this duration.

### Builder implementation:
The sections that control the stop sound settings are found under
  - 'go_feedback' -> "checkKeypress_go" -> ‘”Begin Routine”’
for go trials and
  - 'stop_feedback' -> "checkKeypress_stop" -> ‘”Begin Routine”’
for stop trials.

#### 'go_feedback' -> "checkKeypress_go" -> ‘”Begin Routine”’:
The ISI time is computed as described above in the section of code labelled
`#Compute ISI wait time after subject response`.

#### 'stop_feedback' -> "checkKeypress_stop" -> ‘”Begin Routine”’:
As for the go trials, the ISI time is computed as described above in the 
section of code labelled `#Compute ISI wait time after subject response`.