## Weekly Meeting Agenda

Note: We are assuming that this portion of the team report centers around our plans for the upcoming week.  The syllabus specifically states weekly meetings with the instructor and the TA.  As such, this section will be devoted to our plans pertaining to that, and also our plans to meet with each other.  

We plan to meet with each other a minimum of two times next week in order to finish our design proposal/prepare for the presentation.  Scheduled meeting times are on Monday the 12th from 1:00 to 4:00 and on Wednesday the 14th also from 1:00 to 4:00.  

After our first meeting on Monday, we hope to have a firm idea of what we intend to do in our project.  On Tuesday after lecture, it is our goal to bring these ideas to Dr. Song and the TA in order to obtain feedback and modify our design ideas before completing our report.   

Further detail regarding future meeting plans and ideas is enumerated in detail in the Scheduling section of this report.  


## Accomplishments this period

We scavenged the lab room for parts that we believe may be pertinent to our project.  A short inventory of those parts is as follows:
* RPi 1
* RPi 2
* 4000 mAh battery
* X-Frame
* 9 extra propellors
* 2 sonic sensors
* HDMI to DVI cable
* PixHawk kit
* 4 motors attached to propellors
* 1 extra motor with mounting piece
* 5V transformer
* SD and microSD to USB adapter
* long Cat 5
* Voltmeter
* micro B charger cord
* HDMI cable
* Breadboard
* Wires
* 15 clear LEDS


During lab times this week, we also performed the following tasks{:
* Re-imaged one of our lab computers with Debian.  Three out of the four of us have laptops, so it is not critical to immediately re-image the other one.  Laboratory computer reimaged with Debian.  
* Created project website on github: https://github.com/Flying-UPS/CSCE_483_FlyingUPS
* Drone registered with FFA. Reg. No FA3R7XTMCK
* Established meeting times and location going forward


The answers to the questions asked during our first meeting are as follows:
* **Andrew**: The motors that we found that belonged to an old discarded drone are discontinued by the original manufacturer.  They don't even have any information that we could use to identify their technical specifications.  As such, we may be required to purchase new motors that we can use in our final design.  Beforehand, these motors will suffice for testing.  
* **Sam**: Discovered a flight controller used by previous projects.  The website for said flight controller contains helpful information about drone construction and configuration.  
* **Regan**: There are a variety of flight controllers that we could use each having different modules and features. A cheap option for flight control would be the MultiWii. Going with this option would require separate GPS module, antenna, and 4G connection. Another popular option is the Navio2. This one has a variety of built in features and improvements from previous versions. It has an onboard GPS but requires an antenna. This setup would cost around $200. Lastly, we could use the Pixhawk that we discovered in lab. This would cut down the cost significantly, but the Pixhawk requires a separate GPS module, antenna, and will require a 4G dongle. It is compatible with RPi using something called MavLink.  
* **Diego**: Determined that we potentially will need two batteries, one for the motors which require approximately 12 volts, and another for the raspberry pi that requires 5 volts.  Additionally, if the raspberry pi is unable to pull the amount of current that it needs, it begins to disable key system features such as networking and peripherals.  If power fluctuates while in flight, it could be disastrous if the raspberry pi powers off.  This, especially given that the things turned off due to lack of power do not turn back on unless you manually restart the system.  


## Plans for next period

Since the Project Proposal will be due the week of the 19th, we intend to use next week solely for the completion of our proposal (pdf report and powerpoint presentation).  Doing so will involve making high level design decisions (such as which parts we plan to use), deriving technical specifications, making a list of needed components (along with expected monetary cost), and formatting that information into a PDF document and a presentation.  

Our next meeting time will be Monday, September 12th.  At that meeting, we will formulate a plan for the rest of the week along with individual work assignments.  Most likely, after we formulate our design together, each team member will be assigned a portion fo the document to construct.  Afterwards, the writing from each team member will be combined into one document and edited/completed as a group.  We expect that the same procedure will be observed regarding the powerpoint presentation.  

## Project Management Status

### Schedule & Milestones

This week, we met for the first time as a team on Wednesday, September 7th.  The minutes and results of that meeting are documented in the Minutes section.  

For the future, all team members have allocated a full three hours every Monday and Wednesday (1:00-4:00) for meetings and work together as a group.  This is in addition to the time spent in class on Tuesdays and Thursdays.  We have also agreed that deadlines and project due dates will necessitate meetings outside of these times.  They are as of yet unscheduled.  However, as soon as we know more about what work still needs to be put into completing an assignment, those extra meeting times will be listed on our schedule.  

Milestones and Scheduling decisions for next week are as follows:
* Meet on Monday (9/12/16) and fully hash out the design for our drone.  This includes final preliminary decisions into implementation/design of hardware and software for all systems.  This should give us a complete and total basis for writing our design document and presentation.  If we have any time left on Monday, it will be devoted to writing a first draft of the design document.  
* Meet on Wednesday (9/14/16) and continue working on the design document and presentation for the full three hours.  The design document should be done by EOD on either Saturday or Sunday (determine a hard limit on this during our next meeting).  
* Group members or open to potential meetings during the week in the event that they are needed to complete the design document.  Meetings will either be in person (in our lab room) or will occur online.  Whichever method of commyunication is most convenient for the group.  

### Teamwork

As enumerate in the Minutes section of this weekly report, our team spent a significant amount of time during our Wednesday meeting (around two hours) getting to know one another and working on team building exercises.  During this meeting, we strove to understand each others' work strategies and the ways with which they approach solving problems.  We specifically used past projects as examples into how we have experienced issues and dealt with them in the past.  Using the five dysfunctions from the required book as a guide, we identified our own weaknesses and hashed out plans for how we would deal with them in our new team environment.  

All in all, our first group meeting to work on teamwork was helpful in understanding each other more effectively.  In the future, we will revisit team building activities in order to continue functioning smoothly as a unit.  

### Purchases

In order to facilitate testing our drone design, we purchased a FAA drone license for $5 which allows us to fly any unmanned aerial device for the next three years.  We simply need to ascribe the registration number that we were given onto any craft that we create.  The $5 was paid out of pocket by Andrew Kirfman.  

####Summary:
* Total budget: $150 per person x 4 people = $600
* Expenditures:
    * FAA Drone Registration: $5
* Total Expenditures: $5
* Remaining budget: $595

##Minutes

This week, we did not have a planned meeting with the instructor or TA.  However, we did ask a series of clarifying questions that helped us start to brainstorm about our desired plans for the project.  Those questions along with the answers provided were:
* Does the drone have to actively pick up and drop off packages?  If not, can we design it such that the users are responsible for placing packages on and retrieving packages from the drone?  
    * A: The drone does not need to be capable of picking up and dropping off packages autonomously.  It simply needs to be able to move from point A to point B once a package has been loaded.  
* Can we build a website instead of a mobile application?
    * A: Yes, if we believe that we can create a website that is pleasing to use and is functional.  
* Does our drone have to possess collision avoidance?
    * A: No, it does not.  (Side note: We do plan to pursue implementing a simple object detection system using sonic sensors that will allow the drone to avoid simple collisions with objects in its way.  Such a system could save us considerable amounts of money and time in the event that it prevents our drone from crashing.  

Along with the questions asked to Dr. Song and Jasmine, we had a team meeting separate from faculty on Wednesday, September 7th.  The minutes of that meeting are as follows:
* Introduced ourselves to each other.  
* Performed a team building exercise from _The Five Dysfunctions of a Team: Leadership_:
    * Individually talked about ourselves and past project experience (Mostly 315 and 462)
    * Talked about our own strengths and our weaknesses and how they relate to the five dysfunctions.  
    * In order to get to know each other more, we all shared one random fact about ourselves.  
* Laid out how we planned to conduct meetings and organize ourselves throughout the semester.  
* Engaged in a short technical discussion wherein we laid out some of the ideas we immediately had based solely on the project description.  
    * We discussed the merits/demerits of designing our own drone vs. buying a kit and assembling one.  
    * If we built our own, what parts would we need to construct it successfully?
        * Motors
        * Motor Control
        * Frame
        * Method of control (Ways we might be able to issue commands to the drone)
        * Communication (WiFi or GPS)
        * Battery/battery life
    * If we bought a kit, would we be able to tailor it to our needs?
        * Would any kits be capable of carrying any weight, unmodified?
        * Could we even afford a kit on our budget along with everything else that we need to purchase throughout the semester?
        * Would a kit/prebuilt drone possess software that could be modified?
* At the end of the technical discussion, we put together a short list of tasks to be performed off-line by each of us.  That way, we could use the time between meetings effectively in order to advance our project.  
* The tasks assigned are as follows.  The results are listed in the Accomplishments section.  
    * **Andrew**: Research into the technical specifications of the drone parts and their relative usefulness in our project.  
    * **Sam**: Find out how we can control the drone and issue commands/directions to it.  
    * **Regan**: Determine the feasibility of usb GPS and 4G modules that we could possibly plug into an on-board raspberry pi computer.  
    * **Diego**: Qualitatively measure power consumption of all possible devices and find some examples of battery systems that we potentially will need to use on the drone.  
