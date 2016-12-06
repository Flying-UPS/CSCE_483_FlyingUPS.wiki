# Information
## Reference Materials
Contact information:  
### Andrew Kirfman
Phone number: 214-448-8654  
Email address: andrew.kirfman@tamu.edu  
### Sam Gwydir
Phone number: 713-446-0367  
Email address: sam@samgwydir.com  
### Regan Vecera
Phone number: 979-966-3313  
Email address: regan.vecera@tamu.edu  
### Diego Oliveros
Phone number: 979-224-2304  
Email address: doliveros@tamu.edu  

## Meeting notes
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
* Notes: Andrew's absence has not slowed us too much, and by this point we have adapted quite well as a three-member team.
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
* Motors, one for each rotor blade  * 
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


# Sketches
![](http://i.imgur.com/PHOoLF2.jpg)

# Results
404 - Results not found

# Thoughts
I believe this is the perfect team for this job. It is probably one of the more challenging projects I've been in, but this team seems to be covering everyone's strengths in a very nice manner. I cannot see how this can go wrong.