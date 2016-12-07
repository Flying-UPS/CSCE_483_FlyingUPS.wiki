## Weekly Meeting Agenda  
It almost goes without saying, everything must be completed this week. Weather conditions have not been ideal for testing so we are behind on that task. We will have to do as much testing on possible on Monday in order to create the demo on Tuesday. If need be, we will have to perform more tests on Wednesday in order to have a complete and comprehensive report. All this week we will also be compiling the final report and presentation.  
   
## Accomplishments This Period  
Regan and Diego start on final report (12-6-16)  
Lots of flight testing done (12-6-16)  
  
 

## Plans for Next Week  
Graduate.  
    
## Project Management Status  
### Schedule and Milestones


### Teamwork

### Purchases


## Minutes 
### Meeting (12-7-16)  
12:30 - Regan and Diego arrive at lab. They begin charging battery and discussing the presentation tomorrow. Diego also removes the motors from a previous drone project in anticipation of replacing all 4 motors. Regan begins taking notes and working on the presentation. 
### Meeting  (12-6-16)  
We met briefly in lab to demonstrate what we have accomplished so far. Diego's software appears to be working, it just needs a reliable GPS signal. Most of the day was spent testing flight. Regan operated the RC controller, while Sam and Diego held the drone. Currently the drone still wants to spin to the right no matter what we do. We have tried different flight modes and changing various YAW parameters, but with no success yet. A motor test seems to provide even lift once all the motors have fired. Regan took the drone home and calibrated the ESC using the RC controller instead of the programming card. He looked through some of the YAW parameters on Mission Planner and found a few parameters of interest.  
**AHRS_YAW_P = [0.1 0.4] Default=0.2** This controls the weight the compass or GPS has on the heading. A higher value means the heading will track the yaw source (GPS or compass) more rapidly.  
**MNT_RC_IN_PAN = 0:Disabled 5:RC5 6:RC6 7:RC7 8:RC8** 0 for none, any other for the RC channel to be used to control pan (yaw) movements. This was set to 7 so that the Pit. Trim knob (top left of controller) could be used to adjust the yaw. 
  
It appears that the ESC calibration may be off, the ESC is faulty, or one of the motors is faulty. Immediately after calibrating the ESC using the RC controller the motors go live for testing. Upon raising the throttle all the motors seemed to fire in unison except the front left motor which didn't spin at all (throttle tested to about 40%)  
  
"I max yaw was changed from 100 to 450" - Diego   
  
### Meeting (12-5-16)  
We met briefly at Sam's apartment today. We are having trouble connecting using the telemetry module. In addition, we epoxy the plexi glass to the roof supports so that the flight controller will stay in place even when the drone is upside down. ESC programmed as follows:  
Brake: OFF  
Battery Type: Li-xx  
Cut Off Type: Soft Cut  
Cut Off Voltage: Low  
Start Mode: Very Soft  
Timing Mode: High  
Music: "ABC"  
Governor Mode: OFF  
  
Oddly enough now the ESC plays two songs at the same time on boot up. Regardless, Regan took the drone home and reuploaded the firmware to both telemetry modules. That didn't work, so instead we replaced the onboard telemetry module and can now connect with more success.    



