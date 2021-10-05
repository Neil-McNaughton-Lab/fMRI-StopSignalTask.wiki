# ♥ The Stop Signal Task Wiki - fMRI ♥
*__Disclaimer:__ I am still currently editing this wiki due to free account orgonisations not having private wikis. So if you notice things are missing/any typos, don't worry I'm getting to them.* 🍡 

Welcome to the fMRI-StopSignalTask wiki! This is the companion wiki for the Stop Signal Task (SST) written in PsychoPy for Niel McNorton’s lab in 2021 using the PsychoPy builder API. Its purpose is to illustrate where in the SST (Figures 1 (a) & (b)) the settings and code for each element of the flow chart (Figure 1 (c)) can be found. For information on the behaviour of the SST see the [ReadMe of this repository](https://github.com/Neil-McNaughton-Lab/fMRI-StopSignalTask) or [Appendix A](https://github.com/Neil-McNaughton-Lab/fMRI-StopSignalTask/wiki/Appendix-A---SST-task-overview). 



------------------
![](https://raw.githubusercontent.com/Neil-McNaughton-Lab/fMRI-StopSignalTask/main/doc/figures/fullsetup.png)
<p align="center" style="font-size:5px">
    Figure 1<br />  
    (a) The PsychoPy Builder interface. (b) An expanded flow chart map which 
    is shown in the Builder under the ‘Flow’ section. (c) The experimental 
    flow chart of the Stop Signal Task as the subject experiences it.
</p>

------------------

## Task Steps:
In Figure 1 (c) there are seven steps in a single loop of the task which have 
been labelled 1 through to 7 respectively. These steps consist of: 
1. [Sequence preparation](https://github.com/Neil-McNaughton-Lab/fMRI-StopSignalTask/wiki/Sequence-Preparation)
2. [Subject attention focus circle](https://github.com/Neil-McNaughton-Lab/fMRI-StopSignalTask/wiki/Focus-Circle)
3. [Stimulus display](https://github.com/Neil-McNaughton-Lab/fMRI-StopSignalTask/wiki/Stimulus-Display)
4. [Variable inter stimulus interval](https://github.com/Neil-McNaughton-Lab/fMRI-StopSignalTask/wiki/Inter-Stimulus-Interval)
5. [Feedback display](https://github.com/Neil-McNaughton-Lab/fMRI-StopSignalTask/wiki/Feedback-Display)
6. [Variable inter trial interval](https://github.com/Neil-McNaughton-Lab/fMRI-StopSignalTask/wiki/Variable-Inter-Trial-Interval)

Additionally, I will also discuss the external functions ([subject GUI](https://github.com/Neil-McNaughton-Lab/fMRI-StopSignalTask/wiki/Subject-Information-GUI) and [sound testing script](https://github.com/Neil-McNaughton-Lab/fMRI-StopSignalTask/wiki/Test-Sound-(PsychoPy-Script))) called prior to the sequence shown in Figure 1 and the conditions file (which is used to determine the number of blocks in a task, the trail types present in each block, and the ratio of left to right arrows present in each block).

## Structuring:
Finally, and of some import, is the structure naming convention I use in this document. The PsychoPy Builder structures tasks in three levels: Routines, Components, and Properties (see Figure 2). When referring to a specific level I will use the following syntax: 'Routine' -> "Component" -> ‘”Property”’. I chose this syntax over the standard folder path syntax to ensure uniqueness. A brief description of level is given below, but for our purposes you just need to know where they’re located in the Builder. 

------------------
![](https://raw.githubusercontent.com/Neil-McNaughton-Lab/fMRI-StopSignalTask/main/doc/figures/builder_codeblock.png)
<p align="center" style="font-size:10px">
    Figure 2<br />  
    An illustration of the location of the Routines, Components, and 
    Properties inside the PsychoPy Builder interface.
</p>

------------------

As above the syntax used when referring to a specific settings level in the PsychoPy Builder is: 'Routine' -> "Component" -> ‘”Property”’. 


* __Routine:__ 
   “An experiment consists of one or more Routines. A Routine might specify the timing of events within a trial or the presentation of instructions or feedback” (excerpt from the PsychoPy webpage). 

* __Component:__
  “Routines in the Builder contain any number of components, which typically define the parameters of a stimulus or an input/output device” excerpt from the PsychoPy webpage).

* __Property:__ 
  Properties are where the settings of a component are viewed and edited. These are accessed by clicking on the component in the builder.
