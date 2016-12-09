# Information
## Meeting notes
### Final Thoughts:
Even though we were not successful in completing the project, I believe that we made very good progress, considering our bad luck. After losing a member, not much had changed since the three of us were able to work together in a very efficient manner, but we did lose a lot of time trying to figure out what was wrong with the drone's flight (which was the motors). Then we lost more time figuring out why the drone would sometimes connect and other times not connect (which was the telemetry). Then we lost about four days because of rain. Then we had that final accident with Sam. However, there are things we could have done differently, and what matters the most is that we all learnt from this experience.
### Week of 12/05
#### 12/08 09:15 AM
Presentation went smoothly. It went much better than we anticipated, and we are all proud of our work.
#### 12/07 12:40 PM
Today was our longest meeting so far. We did made a lot of progress, though, and we are ready to present for tomorrow. In the morning I decided we should try different motors, so we took off four motors of a previous drone. However, we were missing one tool to take out the previous motors, so we had to go buy it. After replacing all four motors, the drone seems to be much more stable. However, leaving the drone to be fully controlled by the Mission Planner is incredibly scary, since the drone almost crashed into me and Regan. After the crash, the GPS came loose, so we went back into the lab to glue it back together. While performing more tests, and after plenty of warnings from me to go outside instead of testing in lab, Sam got into an accident. The Mission Planner mode, Alt-Hold, tries to hold altitude, but since Sam was holding it down, it got really confused and decided it didn't want none of that, so it lost control and went straight to Sam's face, cutting him on the nose, pinkie finger, and forearm. We had to take him to the emergency room, which stopped our willingness to keep testing flight. After leaving Sam in his house, me and Regan went outside to make a video of what we had so far to show in the presentation. We showed the map's capabilities to track the drone's position, and the ability to send coordinates to the Mission Planner to create a new waypoint.
#### 12/06 12:40 PM
We changed the telemetry, so we're again able to test flight. However, the drone keeps trying to spin right. Sam says it's a software issue, but I believe it to be a hardware issue. There is something wrong with some of the pieces. Recalibrating the ECS does not seem to change much. 
#### 12/05 12:40 PM
Weather conditions have prevented us from testing flight. However, we did find a window of opportunity today. The only problem: The telemetry is no longer operational. The few times we have been able to get a signal has been very short-lived. We are not able to test flight today. Also, for some reason the ESC plays two songs at the same time now. Weird.
### Week of 11/28
#### 12/03 12:40 PM
We meet up at Sam's house again to assess the damage and to plan the next steps. The motors still work perfectly, but we are having plenty of problems trying to connect via telemetry. Sometimes it works, and other times it will time out. It could have been because of yesterday's crash, but we are not sure. After our meeting, I took the drone home to do the final tests on the back-end communication. The Mission Planner successfully updates the Drone's waypoint when the online web interface receives new instructions, and the online web interface's map gets updated every five seconds with the current drone's location. The software side of the project is a success. If only the drone was able to fly, the project would have been completed.
#### 12/02 12:40 PM
Sam has to complete a lab, so we decide to not have a formal meeting. We agree on having Regan take the drone to perform some flight tests on an open field by his house. This does not end well, since as soon as the drone is armed, it takes off uncontrollably. Neither the RC controller or the Mission Planner have any effect on it, and so it crashes down. Although there was some external damage, no internal component was damaged.
#### 11/30 12:40 PM
We go to Sam's apartment to test flight. Sam is holding the drone while we try to stabilize it using the controller and testing out the different modes that the Mission Planner provides. It is very unstable. In one of the tests, the drone loses control and flips over. No major damage was done.
#### 11/28 12:40 PM
I was in Mexico this meeting, but I kept working on the back-end side. After the successful communication between our online web interface and the Mission planner, I am working on requesting the drone's location from the Mission Planner so that the online web interface can draw it on the map. My implementation works, but since I don't have access to the drone, it shows up as 0's for both the latitude and longitude. This request is sent every five seconds. I will do more testing once I have access to the drone. Sam and Regan are working on attaching all parts to the drone.
### Week of 11/21
#### 11/21 12:40 PM
Next meeting is Thanksgiving, so we will not be meeting. The new propellers came in, so we continue to do load testing, now making sure that our drone is more stable. These tests are successful, showing that at 90% power, we have a lift of 8.9 lbs, close to 4 lbs more than the initial requirement. On my side, communication between Python and IronPython using sockets was a success. With a server on the Mission Planner and a server on the Online Web Interface, the Python Client can communicate with the Online Web Interface through SocketIO and with the Mission Planner using plain sockets. Next step is giving the instructions to fly to the new destination to the Mission Planner.
### Thoughts:  
I am concerned that we have not tested flight yet. I have been too busy doing the software side that I haven't been keeping track of how close we are to the deadline. After what happened with the propellers, I am starting to get worried about the stability of the drone in mid-flight.  
### Week of 11/14
#### 11/16 12:40 PM
Sam and Regan check for damages after what happened last meeting. It seems the motors were not in the correct positions. I am still working on socket communication. Sockets are successful in two different Python processes, but I am testing other solutions which would be optimal if they were to work with IronPython. No luck yet.
#### 11/14 12:40 PM
After fixing the direction of the propellers, we began performing load-tests. However, the drone was very unstable, causing it to fall and damage two of the propellers. More propellers have been ordered. I am still working on the back-end, doing some tests for socket communication between Python processes.
### Week of 11/7
#### 11/7 12:40 PM
Now that the communication between NodeJS and Python works, I have been working on getting Google Maps to run on NodeJS. It was a little more complicated than I expected, but using Express.io I managed to create the website fully on NodeJS. After that, I set it up so that when the form with the coordinates is sent, it sends out a message through SocketIO to the Python client, successfully displaying it. The next step is to transfer this information to IronPython. I'm planning on using normal sockets for that. We will only have one meeting this week since Sam will be in a conference on the next meeting, so we agreed on working remotely on that meeting. The plate that Sam and Regan designed does not fit the drone.
### Week of 10/31
#### 10/31 12:40 PM
I started work on the back-end development of the software side. I am looking into NodeJS, since I'm planning on sending the information obtained from the Google Maps API to the Mission Planner. The Mission Planner is capable of running scripts in IronPython. However, there is very little documentation on how to control the drone's missions in this mode. Regan bought a scale, so Regan and Sam started working on testing the load and the power of the drone's motors.
#### 11/02 12:40 PM
The communication between the NodeJS server and Python was successful. I used SocketIO to open a connection between these two languages since both have a SocketIO package. Sadly, SocketIO does not work on the Mission Planner, so I will have to figure out a different way to send the information between Python and IronPython. Sam and Regan started designing the 3D printed plate which we want to put over the components to prevent damage to them. Regan's drawing of this plate is as follows:  
![](https://cloud.githubusercontent.com/assets/22061552/20009640/48f68240-a273-11e6-9ddb-125794932f18.jpg)  
### Week of 10/24
#### 10/24 12:40 PM
Today we tested the motors with the propellers attached. We put the drone in the middle of the room and weighted it down so it wouldn't move. Using the Mission Planner, we tested each motors at different power inputs, up to 60% since we thought any more would be dangerous to test indoors. Sam and Regan then started planning the layout of the drone. I started working on the front-end of the online web interface.
#### 10/26 12:40 PM
Regan worked on installing a back light for the RC transmitter, since the screen was too dark. Sam was researching about 3D printing. I finished the front end using the Google Maps API, which is extremely useful and helpful for developers since it has tons of tutorials online. The user can click on the map to input an address, or he can also input an actual address into an input box. When the form is sent, the Google Maps API translates the address into coordinates, which I'm planning to send to the Mission Planner to indicate the travel location of the drone. A picture of the online web interface is shown here:  
![](https://github.com/Flying-UPS/CSCE_483_FlyingUPS/blob/master/Pictures/online_web_interface.PNG)  
This meeting we also went out to buy a very useful box, which we will use as the container of the drone.
### Week of 10/17
#### 10/19 12:40 PM
Sam was away at an interview. I worked on fixing the connection that had came off on one of the motors. By the end of the meeting, all motors were spinning successfully. Regan took plenty of measurements of the drone. Here are the pictures he took of his drawings:  
![](https://cloud.githubusercontent.com/assets/22061552/19620158/3134ddfa-983c-11e6-94fd-92d388ba70f2.jpg)  
![](https://cloud.githubusercontent.com/assets/22061552/19620159/3135619e-983c-11e6-96f4-546606d5eeec.jpg)  
#### 10/17 12:40 PM
After connecting the flight controller to the computer via telemetry, we were able to arm it using the Mission Planner. However, motors don't spin. One of the motor's cables came off. The outcome of this meeting was that we should download different software other than the Mission Planner to try to connect to the drone. We also changed each individual person's goals to focus more on what we will do. I started doing research on a client-server interface, and started thinking about how I would let a user control the drone via an online web app. Regan began working on the flight controller and took plenty of measurements for the layout of the drone. Sam will be researching Solid Works so that we can 3D print something.
### Week of 10/10
#### 10/10 12:40 PM
This meeting was spent working on the CDR since the deadline is coming up. I worked on the introduction, updates to proposed design, software module specification, and preliminary results. Sam completed the validation and testing procedures, as well as the hardware module specification. Regan created new PERT and Gantt charts. Regan also programmed the ESC.
#### 10/12 12:40 PM
We connected the battery to the ESC and soldered it. We also kept working on the CDR report and presentation. I tested connecting the flight controller to the Mission Planner on my laptop via a telemetry and it connected successfully.
#### 10/13 12:40 PM
We gave the CDR presentation.
### Thoughts:  
Andrew's absence has not slowed us too much, and by this point we have adapted quite well as a three-member team. I believe we can still easily succeed if we keep working together as a team.
### Week of 10/03
#### 10/03 12:40 PM
This week we will only meet once since we are waiting on the arrival of the parts purchased last week. Andrew has not returned, and Dr. Song informed us he will most likely not be coming back this semester. All of Andrew's tasks have been redistributed between us. I will be doing the front-end and back-end side of the project, meaning I will be making all software related work on the project. We started mounting the parts on the drone.
### Week of 09/26
#### 09/28 12:40 PM
There were a couple of sections missing in the report, mainly the software side and the approach for design validation. Sam revised the design validation and I wrote a couple of paragraphs for the software side. Regan and Sam researched a bit more about what we would be needing and made some extra necessary purchases. This included a programming card for the ESC, some cable adapters, a battery monitor, and bullet extenders.
#### 09/26 12:40 PM
Andrew has been feeling sick since last week. He is now in the hospital. The ordered pieces have yet to arrive. We are starting to prepare for the Critical Design Review with a template and a TODO list. We have been doing research on the different parts of the drone that we'll be using. I'm researching how to manage the communication between the drone and the Mission Planner via telemetry. Sam and Regan have been researching how to put the drone together, including the layout, wiring, and other calculations that will be required to ensure the drone can carry 5 lbs.
### Week of 09/19
#### 09/21 12:40 PM
Working on the proposal report. Regan has calculated the weight of the drone, which we will need to measure the amount of power our motors will require. The motors, ESC, and Battery have all been ordered.
#### 09/19 12:40 PM
All team members are working on the proposal, each with their own assigned tasks, as well as the presentation. We must have the presentation ready by Wednesday. I'm working on the software side of both the proposal presentation and report. On the report, I'll be working on the executive summary, introduction, needs statement, and goals and objectives. Sam will write about the design constraints and feasibility, as well as the alternate solutions, design validation, and hardware. Regan is also working on the hardware, as well as the PERT and Gantt charts. Andrew is working on the social, environmental, and economic analysis portions of the report.
### Week of 09/12
#### 09/14 12:40 PM
This meeting was mostly spent working on the proposal individually but together. 
I wrote the introduction, including the needs statement and goals. I also did some more research on the battery. 
Regan did more research on Electric Speed Control (ESC) and the telemetry.
Andrew worked on the proposal and reviewing other people's work.
Sam spent time researching a new Pixhawk, since the one on the lab disappeared. By the end we decided to buy a Pixhawk Kit from HobbyKing which includes a GPS module, the Pixhawk flight controller, and a telemetry.
We also decided to use a telemetry instead of a 4G since we found out it has much more capability than we initially thought.
#### 09/12 12:40 PM
This meeting was spent dividing the project proposal between the four of us. We read through the requirements and started discussing the various sections orally with the team. We also spent a big amount of time searching for the PixHawk, with no luck.
We decided to use the name Quick Unmanned Air Courier (QUAC) for our project team.
### Week of 09/05
#### 09/08 1:00 PM
This meeting we introduced ourselves to each other, discussing about our past experiences with other classes, mainly 315 and 462. We also talked about our strengths and weaknesses, as well as experience with skills related to our project, such as programming, circuits, soldering, 3D printing, and such.  
Andrew Kirfman is skilled with HTTP, CSS, Latex, circuits, 3D printing, and project management.
Sam Gwydir has experience in soldering, circuits and operating systems.  
Regan Vecera has had experience on app development and is experienced in Java and other programming languages.
And me, Diego Oliveros, have software development experience in Java and other programming languages, as well as some soldering experience.    
#### 09/07 2:00 PM
This meeting was was spent cleaning our environment and discussing when our meetings would take place.  
It was decided that the best time for meetings for everyone was Monday-Wednesday, from 1:00 PM to 4:00 PM.  

After that, we started talking about the project, starting with what was required and how we would get there.  
The project is to have drone which can deliver a package from point A to point B, specified through an app.  
What is required is a drone which satisfies the following requirements:  
* Can fly  
* Must be able to land and take off successfully
* Must be able to navigate to a desired location  
* Has a GPS  
* Can communicate with an app to receive instructions as well as send status reports  
* Must be able to change its course if the user changes it on the app  
* Must be on accordance with the [FAA safety regulations](https://www.faa.gov/uas/media/Part_107_Summary.pdf)    

What is NOT required of the drone:  
* Pick up/drop off packages  
* Collision avoidance    

Extra features that we discussed:  
* Landing if low on power  
* If we have time, have some sort of obstacle avoidance    

Materials needed:  
* Motors, one for each rotor blade  
* Rotor blades, we currently have 4 but might use 6 for more carrying capacity  
* Motor control  
* Frame  
* Method of control  
* Communication (WiFi or GPS)  
* Battery  
* Raspberry Pie, along with all its modules    

We decided to do a Web App instead of a mobile app for the following reasons:  
* It is hard to make a multi platform app (Apple's iOS is very different from Android)  
* None of us has any major mobile app experience, but many of us is experience in web apps  
* Having a mobile app makes little sense if what the user wants is to have a purchase delivered, which is usually purchased online    

This meeting we purchased the FAA drone license to be able to legally fly our drone by ourselves.  

Some of the questions that came up this meeting were:  
* Should we buy a kit to modify or should we create a drone from scratch?
* Which modules exist for Raspberry Pie which would help us create this drone?
* Which battery would be sufficient for our drone?
* Should we implement collision avoidance?
* Should we build a mobile app instead of a web app?
* How will we design our drone for a user to be able to place and retrieve packages from it?

![](http://i.imgur.com/PHOoLF2.jpg)


# Thoughts
I believe this is the perfect team for this job. It is probably one of the more challenging projects I've been in, but this team seems to be covering everyone's strengths in a very nice manner. I cannot see how this can go wrong.