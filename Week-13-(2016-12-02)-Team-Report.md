## Weekly Meeting Agenda  
The deadline for the project is approaching so this week will see a lot more activity and meetings than usual. First and foremost, the parts must be attached to the drone. Once this is done, we will have to begin flight testing first with manual control, then with Diego's script. It is likely we will meet over the weekend to begin working on the presentation and demo.  
  
## Accomplishments This Period  
Diego completes backend, still needs testing (11-28-16)  
All parts attached to drone (11-30-16)  
Lots of flight testing done (11-30-16)  
Diego successfully tests script with drone and it works (12-3-16)  
    
## Plans for Next Week  
Next week will be spent finishing whatever needs to be finished. Diego will be tweaking backend, Regan will tweak Mission Planner parameters, and Sam will carry out most of the flight testing. All three members will have to contribute to making a demonstration video and the industry presentation. Also peer review 3 is due 12-9-16 at 5 p.m.  
    
## Project Management Status  
### Schedule and Milestones
We are behind schedule and it will take some extra effort these last 2 weeks to complete the design and create the presentation.

### Teamwork

### Purchases
Plexi glass  
    
## Minutes  
### Meeting (12-3-16)  
All three members meet briefly at Sam's apartment to assess the damage and discuss the remaining work to be done. The lock nut appears to be a sound fix, and we removed the landing skids and legs altogether. We are able to get all the motors spinning, but are having lots of trouble connecting through telemetry. At the end of the day, Diego takes the drone to test the back and forth between the drone and the app.  
    
### Field Testing (12-2-16)  
Regan took the drone to do some testing. He installed the spacers and used the vibration reducting foam that game with the pixhawk kit. The intention was to test a way point file and see if the drone navigated accordingly. Upon getting to the field, he goes through the setup wizard yet again, ties a rope to the back left landing strut and sets the drone to Loiter mode. Upon arming the drone immediately began to spiral out of control upward. Disarming from mission planner was unsuccessful, turning off the radio transmitter didn't help, and the drone crashed on the other side of a restricted area. Luckily, Regan was able to recover the drone and the damage was only moderate. The rear legs broke off and one was lost. One of the lock nuts that held the propellers onto the front right motor was also lost. All the electronic components seem to be securely in place with no damage. Some of the wiring was exposed on the black lead of the front right motor. Regan bought replacement lock nuts, realigned a crooked motor, taped the black lead with electrical tape, repositioned the box, and temporarily fixed the back legs with rubber bands (this will keep the struts from dangling freely). More testing will be done tomorrow.  
  
### Meeting (11-30-16)  
Morning of - Regan attaches battery and box to underside of drone. Puts on cover.  
  
12:30 - Regan and Sam arrive in lab and pack up to meet Diego around Sam's apartment building to test flight.  
  
1:00 - All three members are hands on for flight testing. There is much confusion over the flight mode to be used and initially the pitch and roll orientations are switched. This issue occurred because the flight controller is pointed to the right instead of forward w.r.t the drone. This was fixed by setting the parameter in Mission Planner **AHRS_ORIENTATION = YAW90.** To summarize some flight modes:  
1. Stabilize mode - Manual control, but self levels roll and pitch.  
2. Alt Hold - Throttle is auto controlled to maintain altitude. Roll, Pitch, Yaw work as in stabilize mode.  
3. Loiter - attempts to maintain current location, heading, and altitude. Can control manually, but when sticks are released the vehicle will slow to a stop and hold position. A good GPS lock, low magnetic interference on the compass and low vibrations are all important in achieving good loiter performance.  
  
We have yet to achieve stable flight using the RC controller or a script. There was a lot of spinning, beeping, and jerking around, but we didn't feel confident enough to let it go and try to fly on its own.   
  
### Meeting (11-28-16)  
Morning of - Sam drops of plexi-glass holster plate. Diego is out of town.    
  
12:25 - Regan arrives and begins drilling holes. He tapes the plexi-glass and uses progressively larger bits to make the desired hole both in an effort to not shatter or crack the piece like last time.  
  
12:40 - Sam arrives and catches up on his personal log.  
  
12:50 - Regan finishes drilling holes. He and Sam begin attaching parts using the double sided tape and epoxy.  
  
1:30 - Sam and Regan have successfully attached the radio receiver, telemetry module, flight controller, and GPS base using double sided tape. They epoxy the GPS compass to the base and let it cure. Regan cleans up the lab area a bit. Sam exits.  
  
2:10 - Regan finishes cleaning and finds extenders for the frame cover. Hopefully these will provide enough clearance because Home Depot, Hobby Lobby, nor Sears had a screw small and long enough.  



