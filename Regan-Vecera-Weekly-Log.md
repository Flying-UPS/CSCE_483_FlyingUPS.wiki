## Week of 12-7-2016  
### (12-9-16)  
I am balancing completing the report with the 3 finals I have today. The numbering and formatting of the google doc is a little screwy and I fear that properly formatting it will take longer than anticipated. In addition, the final report needs to be bound/presented in a professional manner.  
  
### (12-8-16)  
I arrive at lab around 8 a.m. and begin cleaning up our area. Once my group members arrive we quickly go over about half of our presentation before having to leave to see the others. We give our presentation around 10:45. It went very well in my opinion. After the presentation, we spoke briefly with Dr. Song who seems understanding of our situation. I go home and work on my parts for the presentation. Namely, the Power subsystem, Motors and ESC subsystem, economic viability, ethical concerns, manufacturability, project timeline, task division, recreated the Gantt chart, recreated the block diagram, created some annotated pictures, and added some additional pictures to the appendices.  
  
### (12-7-16)  
We all arrive at lab around 12:30 and prepare for a very long day. I spend around an hour or more reprogramming the ESC and trying to calibrate the throttle max and min. We still see the CW spinning and decide to replace all the motors. We are able to remove all but one motor because I misplaced the properly sized hex wrench. We take a lunch break then proceed to look for it at Sam's with no success. We then head to Sears to buy another set. In the Sears parking lot, we replace the motors, but now we have forgotten the telemetry module and must go back to lab to get it. Not being able to test on campus is inconvenient and wastes a considerable amount of time going back and forth.   
Upon returning to lab we do a quick motor test to insure the blades are spinning the proper direction and take off in stabilize mode. The turning issue has been solved, but the controls are very sensitive and it is hard to find a middle ground on the throttle so the drone will hover. We take numerous videos of flight and attempt to auto tune the drone inside the lab. We abandon the idea for the safety of others in lab.  
Around 7:10, I take off in stabilize mode then switch to Alt. Hold. I have much less control over the drone b/c of its auto stabilizing features and it hits Sam twice in the nose and once on his right hand. There is a small amount of blood splatter and all 3 of us head for the emergency room. After some trouble with getting Sam's insurance confirmed, we leave the emergency room and Sam buys the necessary first-aid at Walgreens. I drop him off at home and Diego and I return to lab. Diego and I create a demo of the application working before going home around 9:00 p.m. At home, I practice the presentation a bit and compile the demo videos.  
  
### (12-6-16)  
We all meet in lab to demonstrate our project to Dr. Song. We have yet to achieve stable flight and Diego's demo wasn't very effective because of a poor GPS signal in the building. Dr. Song did not seem impressed.  
Luckily I was able to find another telemetry module in lab from a previous project and after a few iterations I discover that the telemetry module on board the drone is no good. I believe we bricked it in some way by always connecting and reconnecting the power and/or reinstalling the firmware. Regardless, we leave the old one on board (its location makes it hard to remove), and attach a new module to the drone. Telemetry works fine now.  
After the demo, we head to Sam's apartment again to do testing. I pilot the drone and record using my GoPro while Diego and Sam prevent the drone from crashing. We try Stabilize, Alt Hold, and Auto modes but the drone always want to spin CW. I try changing some yaw parameters in Mision Planner but the problem persists.  
Later that evening at home, I calibrate the ESC using the remote control to set the minimum and maximum throttle. After that step is completed, the motors go live for testing. Upon testing I notice that the front left motor doesn't spin when given the same amount of power as the other three and begin to isolate the issue.  
  
### (12-5-16)  
Diego confirms the app is working when he takes the drone home on Sunday. On Monday, we meet at Sam's house to do testing. The weather outside is misty and not good for drone flying. We stay in Sam's apartment and troubleshoot the telemetry b/c it connects only about 10% of the time. We are unable to determine the exact cause of this problem, so I take the drone home to do some troubleshooting myself. We also epoxy the holster plate the the cover supports so that it won't slip when turned upside down. Later that night, I reprogram the ESC and now it plays two songs at one time. At home, I try various time to exactly match the parameter of the two telemetry modules and even reinstall the firmware on both. No success.     
  
## Week of 11-30-2016  
This week is crunch time. On Monday, Sam and I had a relatively short meeting but we were able to attach most of the parts to the drone. I spent a good amount of time making sure not to crack the plate this time. I used tape on the plate as well as progressively larger bits to make the necessary holes.  
  
Diego says he has finished the backend. But it still needs to be tested. On Wednesday, I came in early to finish attaching all the parts to the drone. Around noon, we take the drone to Sam's apartment to do some testing. We carry out all the testing with someone (mostly Sam) holding the drone. It still seems very unstable and we don't feel comfortable letting it go.  
  
We planned to meet on Friday, but Sam decided to work on his backlogged ECEN 454 labs. I attempt the do some testing on my own in an open field near my house. I rerun he setup wizard and attach the rope to the left landing strut. I set the drone to loiter mode and arm it from mission planner. Upon arming the drone it immediately spirals upward with no control from the RC transmitter. I try to disarm in mission planner with no success then I turn off the RC transmitter and begin chasing the tether. The drone drifts North about 200 - 250 feet and crashes in a substation. Luckily there were workers present and I was able to recover the drone. Damage report and fixes:  
* Front left motor twisted off center (Loosened motor, straighten, tighten)  
* Wire exposed on black extender to front right motor (electrical tape fix)  
* Box and battery misaligned (readjust them)  
* Motor cap nut missing (bought 4 replacement lock nuts at Lowe's size = 6m)  
* Back legs broken, one lost (temp fix with rubber bands)  
  
![Holster_plate](https://cloud.githubusercontent.com/assets/22061552/20707628/caf0db1a-b5f1-11e6-959e-2a73351dd230.jpg)  
![11_28_16]( https://cloud.githubusercontent.com/assets/22061552/20707629/caf118e6-b5f1-11e6-9c95-36788b8cd7b8.jpg)  
   
## Week of 11-23-2016  
This week we only had one meeting. My main concern was cutting the holster plate, Sam wanted to do more lift tests, and Diego worked on the back end. As soon as I got to lab on Monday I went upstairs to cut the plexi-glass to the appropriate size. However, since I was using a hand saw I applied to much force and simply cracked the plate. The plate could've been cut with scissors. In response to breaking the plate, Sam volunteered to cut a new one (with a better saw) over the Thanksgiving break. Even though the initial try was a failure, the size, weight, and flexibility of this holster plate are superior to our 3D printed solution. We then conducted lift measurements by flipping the blades upside down and reversing the direction of the motors so we could measure a downward force. The results are shown below.   
![11_21_16](https://cloud.githubusercontent.com/assets/22061552/20632670/e836b4f0-b304-11e6-97f6-dcb9fd3f745c.jpg)  
  
## Week of 11-16-2016  
This week, Sam wanted to conduct lift measurements, Diego kept working on the backend, and I tried to find a solution to the 3D printing problem. Last week I discovered that the 3D printed piece wouldn't fit (it was also much too heavy). I intended to correct this, but never got around to doing so. Sam was working on this problem on Monday as I was trying to find objects to weigh down the drone. During this time, it was brought to your attention that 3D printing is not necessary (although it would be nice). At this point, Sam stopped working on the design and we began imagining alternative solutions. We could have used a piece of wood, but decided that plexi-glass would work best. I went to the Home Depot to buy the plexi-glass, velcro, and black spray paint. I forgot these items for the meeting on Wednesday. We managed to do some lift tests, but our setup was very unstable and at around 50% the drone tipped over and damaged two of the propellers.  
On Wednesday, Sam and I checked the drone for damage and rewired the ESC to the flight controller such that the motors A,B,C,D matched up with what Mission Planner was expecting. 

![11_16_16](https://cloud.githubusercontent.com/assets/22061552/20632667/e835a100-b304-11e6-92fe-c62dc0b7009c.jpg)  
  
![11_14_16](https://cloud.githubusercontent.com/assets/22061552/20632668/e835f4fc-b304-11e6-87d5-52a2e7e2289c.jpg)  

## Week of 11-9-2016  
This week saw a very productive Monday. Diego is just one step away from finishing the back end, Sam created the holster plate, and I was able to begin writing the report. Sam and I completed our reimbursement paper work. Sam was out on Wednesday and another one of my classes had been canceled so Diego and I decided not to meet. I came in on my own time on Friday and discovered the 3D printing measurement were off. I intending to correct them myself by downloading Sketch Up, but the application doesn't launch on my laptop, doesn't crash, doesn't give terminal output, and I can't seem to find any type of log file. I don't know what the problem is. Hopefully Sam can make the necessary corrections next week.  
![11_7_16](https://cloud.githubusercontent.com/assets/22061552/20632669/e8366414-b304-11e6-9d1e-d122aa1c6400.jpg)  
  
## Week of 11-2-2016  
This week, I worked more with mission planner and the control side of things. I read about the various flight modes, figured out how to solve the "Switch Error" that sometimes appears, and helped Sam measure for 3D printing. On Monday, I could control the drone with the Turnigy 9x transmitter and the stick output showed up in mission planner. On Wednesday, I could still control the drone, but he stick levels just werent' showing up in Mission Planner. I don't know if this will be a problem or not.  
![11_2_16](https://cloud.githubusercontent.com/assets/22061552/20009643/48f8d9dc-a273-11e6-90f7-dae3b7088b04.jpg)  
  
## Week of 10-28-2016  
This week, we successful got all the motors spinning in the lab and I realized this project is a lot more dangerous than previously thought. That test was carried out with a hardwired connection though, so telemetry communication is the next step. On Monday, Sam and I ran the wires for the motors through the arms and attached the ESC to the drone body. On Wednesday, I spent most of the time installing the back light for the RC transmitter. As a team after that, we ate lunch and went to Hobby Lobby to buy a box for carrying our payload. The box fits nicely, but is clear plastic which makes it an eyesore. I suggest we paint the box either black, red, or possibly green to match the other components. Next week, I would like to start attaching pieces to their final place so we can do remote testing more easily.  
![10_26_16](https://cloud.githubusercontent.com/assets/22061552/19852928/35f426d0-9f34-11e6-849e-85ee049cfc9b.jpg)  
![10_24_16](https://cloud.githubusercontent.com/assets/22061552/19852927/35f1dc2c-9f34-11e6-8def-3df0de02cb57.jpg)  
  
## Week of 10-21-2016  
This week began with the whole team working on getting the motors running. On monday, we spent a large amount of time outside HRBB trying to arm and fly the drone. We were able to ARM the drone, but no flight.  
On Wednesday, I arrived at lab early to work on the drone. I first reprogrammed the ESC and the constant beeping noise stopped. I also downloaded Universal ground control station (UgCS) and Mission Planner on my computer. I could not get the drone to successfully arm so instead I took measurements that Sam can use when 3D printing. A picture of my meeting notes and the measurements taken are shown below. However, Diego was able to get the motors spinning and we discovered a loose connection on the black lead of the front left motor. Diego was able to solder this back together, and the motors worked fine. He was able to control the drone with a PS4 controller and set it up outside HRBB for a test flight. Upon giving it throttle however, the drone almost immediately tipped on its side and broke one of the propellers. I believe there are enough laying around lab to easily replace it, and I could change the ESC throttle sensitivity from NORMAL to VERY SOFT to help with the issue.  
![10_19_16](https://cloud.githubusercontent.com/assets/22061552/19620161/313966b8-983c-11e6-93eb-4a2e6cfb42ad.jpg)
![10_17_16](https://cloud.githubusercontent.com/assets/22061552/19620160/313597c2-983c-11e6-892d-b62e117520ab.jpg)
![measure1](https://cloud.githubusercontent.com/assets/22061552/19620158/3134ddfa-983c-11e6-94fd-92d388ba70f2.jpg)
![measure2](https://cloud.githubusercontent.com/assets/22061552/19620159/3135619e-983c-11e6-96f4-546606d5eeec.jpg)  

## Week of 10-14-2016  
This week I was able to program the ESC and as a team we completed the CDR and gave a presentation. I also submitted peer reviews of my teammates. The meaning of 35C 5000mAh battery means that battery can supply a continuous 35 A for 5 hours. In regards to the motors, Kv stands for R.P.M/Volt. Our 850 Kv motors will spin at 850 rpm for each volt of difference between the leads. Lower values mean slower top speed but more torque. 
![10-12-16](https://cloud.githubusercontent.com/assets/22061552/19404898/7bb42062-9237-11e6-8b2d-9a3c97d72537.jpg)  
![10-10-16](https://cloud.githubusercontent.com/assets/22061552/19296883/44c804f8-9005-11e6-8ac4-cdda19b6f39f.jpg)  

## Week of 10-7-2016  
We only had one meeting this week as progress was delayed waiting on additional parts  
![10-3-16](https://cloud.githubusercontent.com/assets/22061552/19296884/44ca195a-9005-11e6-9169-a5c64eb0fbc0.jpg)  

## Week of 9-30-2016  
This week we ordered additional parts that we only realized we needed after the ESC, motors, and battery arrived  
![9-28-16](https://cloud.githubusercontent.com/assets/22061552/19296882/44c7dfbe-9005-11e6-8a69-30954dcc53c5.jpg)  

## Week of 9-23-2016  
![9-21-16](https://cloud.githubusercontent.com/assets/22061552/18861025/cfc0035e-8447-11e6-9697-fc3d87f1c0a2.jpg)
![9-19-16](https://cloud.githubusercontent.com/assets/22061552/18861023/cfbbbe8e-8447-11e6-87cd-accf2b3a9995.jpg)
## Week of 9-16-2016  
**Members Present (4/4):**  
Regan Vecera, Andrew Kirfman, Diego Oliveras, Sam Gwydir   
  
Most of my writing is already in the google docs, beyond that I have been doing some research on motors and ESCs on hobbyking.com  
![9-14-16](https://cloud.githubusercontent.com/assets/22061552/18861026/cfc0acbe-8447-11e6-9124-5e74a870602d.jpg)
![9-12-16](https://cloud.githubusercontent.com/assets/22061552/18861027/cfc0c15e-8447-11e6-97e3-a231f7aa1a99.jpg)


## Week of 9-9-2016  
**Members Present (4/4):**  
Regan Vecera, Andrew Kirfman, Diego Oliveras, Sam Gwydir  

**Agenda for Weekly Meeting:**  
1. Share past team experiences, strengths/ weaknesses  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a. Andrew – hard working, doesn’t like to brag about strengths, avoids conflict with unfamiliar team members  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;b. Diego – quiet, likes to start something and stay with it until it is finished, familiar with lots of languages, some HW experience  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;c. Sam – Manages time, works set number of hours not all nighters. Very familiar with Unix environment. Project manager type roll.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;d. Regan – quiet, SW focus, some app development experience. Values time highly  

2.Clarify specs with Dr. Song  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a. No picking up, dropping off, or collision avoidance  

3.Re-image Computer to have Linux  

4.Lay out preliminary design ideas  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a. We have decided on making a web application/ web site (Andrew has experience) that will allow the user to control the drones and send en route updates.   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;b. Control will done with cellular and GPS modules connected to RPi (not going to put cell phone directly on board)  

5.More parts salvaged  

6.Register drone with FFA (Diego) Registration number: FA3R7XTMCK  

**Work Assignments for next week**  

1.	Diego – Research power supplies and requirements  

2.	Andrew – Research motors  

3.	Sam – Research flight control system  

4.	Regan – Research GPS and 4G cellular modules for RPi  
![9-7-16](https://cloud.githubusercontent.com/assets/22061552/18861024/cfbfed7e-8447-11e6-9f30-1d1a205aa6c7.jpg)
![9-9-16](https://cloud.githubusercontent.com/assets/22061552/18861022/cfbb8996-8447-11e6-84c9-bb8a7c3a9961.jpg)


