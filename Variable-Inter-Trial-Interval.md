# Variable Inter Trial Interval
## 1.6 – Variable Subject Wait Time (ITI), 6]:
This section has the subject wait for a duration which randomly sampled from 
the logarithmic function
<p align="center">
    <i>t(x) = -ln(⁡x)/λ</i>,
</p>
such that *t(x) ∈ [ITImin, ITImax]* and each sampled value is a integer 
multiple of ITIfactor. Additionally, the scaling factor, *λ*, is chosen via 
*λ = meanITItime/1000*. Figure 3 shows an example of *10,000* samples 
using *t(x) ∈ [0.5, 4]* s,  *ITIfactor = 125* ms, and, 
*meanITItime = 1000* ms.

------------------
![](https://raw.githubusercontent.com/Neil-McNaughton-Lab/fMRI-StopSignalTask/main/doc/figures/ISIvalues.png)
<p align="center" style="font-size:5px">
    Figure 3<br />  
    A “typical” sample set of the logarithmic function used to determine our 
    variable ITI times (*100,000* samples).
</p>

------------------

### Builder implementation:
The sections of code used to sample and implement said samples are located under:
  - 'SETTINGS' -> "user_settings" -> ‘”Before Experiment”’
  - 'Instructions' -> "run_on_start" -> ‘”Before Experiment”’ 
  - 'Pre_Trial' -> "pre_trial_stim”  -> ‘”Begin Routine”’
  - 'ITI' -> "blank_ITI_stim"

#### 'SETTINGS' -> "user_settings" -> ‘”Before Experiment”’:
Under Inter-Stimulus Interval settings, this code block holds the user 
settings for the sampling of the log function above:
```python
# Inter-Stimulus Interval settings (see 'Instructions' -> "run_on_start"):
meanITItime = 1000    # ms
ITImin      = 500     # ms
ITImax      = 4000    # ms
ITIfactor   = 125     # ms
```

#### 'Instructions' -> "run_on_start" -> ‘”Before Experiment”’:
Under Functions, the python function `sample_logdist()` performs a single 
sample of the above logarithmic function. Under `## Generating ITI times… `
the number of trials being used in the experiment is determined and the 
function `sample_logdist()` is called to generate an array of ITIs for each.

#### 'Pre_Trial' -> "pre_trial_prep" -> ‘”Begin Routine”’:
Under the section `# Call ITI time` the current trial number is used to call 
the appropriate ISI time so it may be used in the following Routine.

#### 'TTI' -> "blank_ITI_stim":
This black polygon (which is invisible to the subject on the task’s black 
background) displays for the duration called during the 'Pre_Trial' routine 
above.