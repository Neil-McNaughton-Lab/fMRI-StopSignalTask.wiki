# Feedback Display
## 1.5 – Feedback, 5]:
Once the 1 second wait time is over, the participant receives feedback based 
on whether or not they responded to the SST correctly. That is, pressing the 
correct direction key for go trials and not pressing anything for stop trials.


### Builder implementation:
The sections that control the stop sound settings are found under
  - 'go_feedback' -> "checkKeypress_go" -> ‘”Begin Routine”’
  - 'go_feedback' -> "go_feedback_img"

for go trials and

  - 'stop_feedback' -> "checkKeypress_stop" -> ‘”Begin Routine”’
  - 'stop_feedback' -> "stop_feedback_img"

for stop trials.

#### 'go_feedback' -> "checkKeypress_go" -> ‘”Begin Routine”’:
The chunk of code that determines what feedback the participant receives is 
found under: `## Determine feedback:`.

#### 'stop_feedback' -> "checkKeypress_go" -> ‘”Begin Routine”’:
Similarly, the chunk of code that determines what feedback the participant 
receives during stop trials is found under: `## Determine feedback:`. However,
this section also houses where the SSD time is adjusted, as mentioned in 
section 1.1.

#### 'go_feedback' -> "go_feedback_img":
The properties menu for the "go_feedback_img" image object houses the duration,
size, and position settings.

#### 'stop_feedback' -> "stop_feedback_img":
The properties menu for the "stop_feedback_img" image object houses the duration,
size, and position settings.