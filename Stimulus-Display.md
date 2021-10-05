# Stimulus Display
## 1.3 – Subject stimulus, 3]:
Following the focus stimulus, the circle changes to green and the participant is 
presented with a left or right pointing arrow. The participant has 1 second to
respond with a key press, where valid key presses are chosen from the 
participant's handedness (see Chapter 2, section 1). 

There are three notable sections in 'go_stim' and four in 'stop_stim'. These 
are broken into:
  - I.   green focus circle
  - II.  arrow image
  - III. key press
  - IV.  stop_sound (exclusive to stop_stim)


I: The green focus circle is simply a replica of the white focus circle from 2] 
and serves as a visual que for the participant that they need to make a 
response. 


II: The arrow image is an on screen print of the correct response, `=>` or 
`<=`. As was briefly mentioned in the ReadMe of this repository these arrows 
are not pre-determined but generated at the very start of the experiment for 
all blocks and trials. However, the ratio of `<=` to `=>` in each block depends 
on the `L2R_ratio` column of the `conditions.xlsx` file. If no `L2R_ratio` 
column is present then the `BlockType` column is used with `practice` blocks to 
*0.5* (or a *50:50* split) and stop blocks to a random ratio.


III: From the moment the arrow stimuli appear PsychoPy will wait for a valid 
keypress which will correspond to either *left* or *right*. Which keys are 
valid depends on the subject's handedness. Once a key is pressed the 
__Routine__ moves to the next __Routine__ (4], see section 1.4); removing the 
stimuli and green circle in the process. Additionally, when a key press is 
made the reaction time is recorded. This reaction time, *t_r*, is used (see 
section 1.4) to create an Inter-Stimulus Interval (ISI) between the arrow 
stimuli and the feedback equal to *1* s *- t_r*.


IV: If the trail presented to the subject is a stop trial then a stop sound
will play after the participant's SSD time has elapsed.

### I Builder implementation:
I. The sections used to adjust the green focus circle are located under:
  - 'SETTINGS' -> "user_settings" -> ‘”Before Experiment”’
  - 'go_stim' -> "green_go_polygon"

for go trials and 

  - 'SETTINGS' -> "user_settings" -> ‘”Before Experiment”’
  - 'stop_stim' -> "green_stop_polygon"

for stop trials.

#### 'SETTINGS' -> "user_settings" -> ‘”Before Experiment”’:
These are the same settings outlined in section 1.2 above.

#### 'go_stim' -> "green_go_polygon":
The properties menu for the "green_go_polygon" polygon object houses additional 
settings such as colour, screen position, and onset duration.

#### 'stop_stim' -> "green_stop_polygon":
The properties menu for the "green_stop_polygon" polygon object houses 
additional settings such as colour, screen position, and onset duration.
---


### II Builder implementation:
II. The sections used to adjust the stimulus arrows are located under:
  - 'Instructions' -> "run_on_start" -> ‘”Before Experiment”’
  - 'Pre_Trial' -> "pre_trial_prep" -> ‘”Begin Routine”’
  - 'go_stim' -> "arrow_stim_go"

for go trials and 

  - 'Instructions' -> "run_on_start" -> ‘”Before Experiment”’
  - 'Pre_Trial' -> "pre_trial_prep" -> ‘”Begin Routine”’
  - 'stop_stim' -> "arrow_stim_stop"

for stop trials.

#### 'Instructions' -> "run_on_start" -> ‘”Before Experiment”’:
The code used to generate the left and right arrows can be found under 
`## Generate Stim Arrows` which uses the function `gen_LR_array()`. Once 
generated, the arrows are stored in the Python variable `direction`.

#### 'Pre_Trial' -> "pre_trial_prep" -> ‘”Begin Routine”’:
Under `# Call trial arrow` the current trial's arrow is called from the arrows
stored in `direction` using the `current_trial` counter (which keeps track of 
the total number of elapsed trials).

Additionally, this code block is where whether or not the next trial is a 
Go trial or a Stop trial is determined (under: `# Check go/stop trial`).

#### 'go_stim' -> "arrow_stim_go":
The properties menu for the "arrow_stim_go" text object houses additional 
settings such as font. Text size is included in 'SETTINGS' -> "user_settings" 
-> ‘”Before Experiment”’ (see section 1.2 above).

#### 'stop_stim' -> "arrow_stim_stop":
The properties menu for the "arrow_stim_stop" text object houses additional 
settings such as font. Text size is included in 'SETTINGS' -> "user_settings" 
-> ‘”Before Experiment”’ (see section 1.2 above).
---


### III Builder implementation:
III. The section used to adjust the recording of participant's key presses are
  - 'go_stim' -> "gokey_resp"

for go trials and 

  - 'stop_stim' -> "stopkey_resp"

for stop trials.

#### 'go_stim' -> "gokey_resp":
The properties menu for the "gokey_resp" key-press object houses 
additional settings such as duration, allowed keys, and whether or not to 
force the end of the Routine on a key press. 

#### 'stop_stim' -> "stopkey_resp":
The properties menu for the "stopkey_resp" key-press object houses 
additional settings such as duration, allowed keys, and whether or not to 
force the end of the Routine on a key press.
---


### IV Builder implementation:
IV. The sections that control the stop sound settings are found under:
  - 'SETTINGS' -> "user_settings" -> ‘”Before Experiment”’
  - 'stop_stim' -> "stop_sound"

#### 'SETTINGS' -> "user_settings" -> ‘”Before Experiment”’:
The default values for the frequency and volume of the stop signal sound are 
found under `# Default sound values`. These can be overridden if the external 
sound function `TestSound()` is called (see Chapter 2 Section 2).

The delay before the stop sound is played following the arrow stimuli's onset
is called from the participant's SSD staircases. These are 
initially generated in 'Rest_Period' -> "block_prep" -> ‘”Begin Routine”’ under 
`## Average the subject's last 16 RT's and calculate starting SSDs` and 
actively managed in 'stop_feedback' -> "checkKeypress_stop" -> 
‘”Begin Routine”’ (see 5] - section 1.5).

#### 'stop_stim' -> "stop_sound":
The properties menu for the "stop_sound" sound object houses the duration 
setting and the shows the variable names corresponding to the settings 
outlined above.