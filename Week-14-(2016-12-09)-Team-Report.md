## Weekly Meeting Agenda  
It almost goes without saying, everything must be completed this week. Weather conditions have not been ideal for testing so we are behind on that task. We will have to do as much testing on possible on Monday in order to create the demo on Tuesday. If need be, we will have to perform more tests on Wednesday in order to have a complete and comprehensive report. All this week we will also be compiling the final report and presentation.  
   
## Accomplishments This Period  
Regan and Diego start on final report (12-6-16)  
Lots of flight testing done (12-6-16)  
Motors replaced, much more stable flight (12-7-16)  
Recorded application working (12-7-16)  
Presentation (12-8-16)  
  
## Plans for Next Week  
Graduate.  
    
## Project Management Status  
### Schedule and Milestones


### Teamwork
Every team member has been hands on for testing, contributing to the final presentation, and working on the final report. We will be submitting the final peer review by 5:00 p.m. on 12-9-16.  
  
## Minutes 
### Presentation (12-8-16)  
Morning of - Sam adds slides about safety  
  
8:00 - 8:30 Regan arrives at lab and cleans up lab area.  
  
8:30 - 9:15 All team members are present to discuss and make final revisions to the presentation as well as a practice run.  
  
9:15 - Other teams start presenting in HRBB 303  
    
10:45 - Presentation time.  
  
Later that day - All team members agree to work on the final report remotely.  
  
### Meeting (12-7-16)  
12:30 - Regan and Diego arrive at lab. They begin charging battery and discussing the presentation tomorrow. Diego also removes the motors from a previous drone project in anticipation of replacing all 4 motors. Regan begins taking notes and working on the presentation. 
  
12:30 - 2:30 Sam and Diego are primarily working on the presentation. Regan is trying to recalibrate and reflash the ESC. It seems successful, but the ESC emits all three songs at the same time upon successful arming. The spinning problem is still present even when the ESC programming goes live.  
  
2:30 - 3:30 Team lunch with exceptionally slow and questionable service at potato shack.  
  
3:30 - 5:00 Time spent looking for hex wrench to replace motors. This includes a trip to Sam's house followed by a trip to Sears.  
  
5:00 - 6:00 All three are hands on to replace the motors in the Sears parking lot. There is a small amount of rain coming down and telemetry module is in lab so we pack up and return to lab.  
  
6:00 - 7:00 We perform flight tests in a parking lot. Stabilize mode works well, but the drone still wants to drift a little bit. It is very sensitive to the controls. After a crash, the GPS came loose. We bring the drone back inside to hot glue the GPS back into position and to do some more flight testing. We try to run an auto tune feature, but stop mid way through for the safety of others in lab.  
  
7:00 - 7:10 Regan uses the controller to set the drone to Alt Hold mode and eases off the throttle. Alt Hold isn't very responsive to user inputs. This lack of control caused the drone to cut Sam twice on the left side of his nose and on the right side of his right hand as he was trying to stabilize it.  
  
7:10 - 8:45 All three team members go to the Emergency Room. After a small amount of paperwork and trouble getting Sam's insurance verified the nurse "recommended" that we just get super glue, neosporin, rubbing alcohol, and some band-aids.  
  
9:00 - 9:50 Diego and Regan return to lab to create the telemetry demo. At first Diego is outside HRBB on Mission Planner and Regan tries to walk the drone all the way around, but the building itself blocks the signal. Next Diego walks in a straight line from the ground station and achieves much better range. Regan walks across the open quad field with the drone in hand while Diego is tracking it's movements from the ground station and using screen capture. Finally Diego captures the app sending a coordinate to Mission Planner and Mission Planner updating with the appropriate way point.  
  
9:50 - 12:00 Team members all work on their individual contributions to the presentation. Regan creates the demo videos. Custodial staff cleans up blood.    
    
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



