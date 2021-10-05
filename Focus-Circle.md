# Focus Circle
## Subject attention focus circle, 2]:
The focus circle shown in Figure 1 (c) serves to draw the patient's attention 
to the centre of the screen before the stimulus is displayed.

### Builder implementation:
The sections used to adjust the focus circle are located under:
  - 'SETTINGS' -> "user_settings" -> ‘”Before Experiment”’
  - 'Standby' -> "focus_circle"

#### 'SETTINGS' -> "user_settings" -> ‘”Before Experiment”’:
Under Stimulus and feedback images, this code block holds the user settings for 
the focus circles, direction stimulus (arrows), and the feedback images:
```python
# Stimulus and feedback images:
fb_size = 0.6675
arrowStimSize = 0.18
circle_size = 1.24
circle_thickness = 3
```

#### 'Standby' -> "focus_circle":
The properties menu for the "focus_circle" object houses additional settings
such as colour, screen position, and onset duration.