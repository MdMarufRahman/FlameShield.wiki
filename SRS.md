# Software Requirements Specification for FlameShield Web Application

**Prepared by**

MD Maruf Rahman - 2111978642

Sabiha Sofder - 2121173642

Shafin Ahmed - 2121170642

Rapa - 2121438642

****************

**North South University**

**Software Engineering(CSE-327)**

**8th April 2024**

********
# Chapter 1

##  Introduction

In response to the pressing need for effective fire hazard management, we introduce an emergency assistance
web application designed to expedite reporting and response to fire incidents. This project is dedicated to
enhancing emergency services specifically within the fire hazard domain, ensuring prompt deployment of aid
during fire outbreaks. FlameShield, an Emergency Fire Web Application, embodies this ethos by offering
a groundbreaking solution to address fire emergencies comprehensively. Emphasizing the urgency of timely
communication, we advocate for immediate reporting upon the detection of fire alarms. Tailored for the
emergency sector, our project integrates critical components including Real-Time Fire Incident Tracking,
Emergency Alerts and Notifications, Restaurant Fire Safety Certificate Clearance, and a GPS System. Our
primary objective is to provide crucial support to individuals during fire emergencies, thereby fostering safer
communities through proactive hazard management measures. With its focus on health and social awareness, In Bangladesh, the looming threat of fire emergencies poses significant risks to both lives and property.
Acknowledging the imperative need for a responsive and efficient system, we are excited to introduce our innovative solution: the FlameShield Web Application. Real-time fire incident tracking ensures that individuals
stay informed about the location and severity of ongoing fire incidents, enabling timely decision making and
proactive measures to ensure safety. The sign-up/login page offers secure access to the platform, prioritizing
user privacy and data security. One of FlameShield’s standout features is its emergency alerts and notifications
system, which delivers immediate alerts when fire incidents are reported nearby. Moreover, our application
features comprehensive fire safety tips, evacuation procedures for emergency services, equipping users with
essential knowledge to safeguard themselves and their communities. FlameShield is committed to inclusivity,
with accessibility features built into the application to cater to users of all abilities. Furthermore, the platform
goes beyond individual safety by providing information on restaurant fire safety certification and certified fire
safety building records, empowering users to make informed decisions about their surroundings. By harnessing
the power of GPS technology, FlameShield accurately determines user locations, facilitating swift response
and assistance during emergencies. Additionally, users can locate nearby sources of water, vital for firefighting
efforts and ensuring community resilience. Through its innovative features and unwavering commitment to
user wellbeing, FlameShield stands poised to revolutionize how we respond to fire incidents, ultimately saving
lives and strengthening communities. By promoting proactive measures and enabling rapid response, our goal
is to reduce the impact of fire emergencies in Bangladesh and enhance overall safety and resilience.

###   1.1 Purpose

To enhance early warning and alert systems for fire emergencies, particularly in densely populated urban
areas and vulnerable rural communities. Also, to protect the lives of the people by providing timely and
accurate information to residents, emergency responders during fire emergencies. The emergency response
should be improved so this application aims to facilitate rapid and coordinated responses to fire incidents by
enabling real-time communication, resource allocation, and situational awareness among response teams. The
primary objective is to provide crucial support to individuals during fire emergencies, empowering them with
timely information, evacuation routes, fire safety tips for emergency services. FlameShield is committed to
Chapter 1: Introduction 3
inclusivity and accessibility, catering to users of all abilities, and aims to reduce the impact of fire emergencies
in Bangladesh while enhancing overall safety and resilience.

### 1.2 Intended Audience

The intended audience for an emergency fire web application could include:

* Software Developers

* Project Testers

* Scrum Master

### 1.3 Intended Use

**Software Developers:** SRS serves as a comprehensive guide for developers to gain a clear understanding of
the project’s scope and objectives. It provides detailed insights into the project’s purpose, areas of emphasis,
potential areas for enhancement, and opportunities for future feature additions or upgrades. Developers can
utilize this SRS as a roadmap to discern the project’s primary objectives and areas requiring greater attention.
Additionally, it enables them to identify potential areas for refinement and improvement, facilitating the
optimization of project deliverables 

**Project Testers:** Testers can leverage SRS to conduct systematic software testing in accordance with specified requirements. By referencing the SRS, testers gain clarity on areas to focus on during testing and the
specific errors or bugs they should be vigilant for. This structured approach enhances testing organization and
efficiency, facilitating thorough examination of the software’s functionality.

**Scrum Master:** The role of the Scrum Master encompasses planning daily stand-up meetings and sprint
activities in alignment with the SRS. Additionally, the Scrum Master utilizes the SRS to gain a comprehensive
overview of the project and effectively communicates project details to stakeholders. This ensures a shared
understanding of the project’s objectives and requirements, facilitating smoother collaboration and decisionmaking processes.

### 1.4 Product Scope
Our system is a web-based application software which is mainly made for the people who work in fire service
stations. But common people can also use this system whenever they face any kind of incident related to fire.

As this system has two actors so this system can be used by both sides. Here are the benefits of our web
application are:

* Users can inform the fire service instantly.

* Users can seek help from the fire station.

* Users can describe the level of fire to the fire station whether the fire is at a moderate or extreme level.

* The admin panel can send help based on the level of fire.

* The website has information about how buildings are designed for fire safety., providing them with a fire
safety clearance certificate.

* Admin panels can notify people around the spot about the fire incident so that people can be aware of
the accident and can save them from the incident.

**Aims:** The primary aim would be to enhance early warning and alert systems for fire emergencies, particularly
in densely populated urban areas and vulnerable rural communities. In Bangladesh, fire incidents have been a
very common issue nowadays. Many people are dying in fire accidents for not getting help on time. By using
our system, people can send information to the admin panel and also people around the spot can be notified
within a moment. So, we will ensure no people suffer in fire accidents without getting help.

### 1.5 Risk Definition

* Unstable or poor internet connection can cause disruption between the website and server.

* So many users attempting at the same time to the server can cause server traffic.

* Incorrect or outdated information on fire safety protocols,emergency procedures,or contact details could
lead to confusion or errors during critical situations,jeopardizing public safety.

* Server Downtime or performance issues with the website could impede access to essential resources,such
as fire prevention tips or updates on current incidents.

* There is a risk of inaccurate information, suppose an user might give a wrong report where there is no
need of support.

# Chapter 2

## Overall Description

FlameShield is a web application designed to enhance the response to fire emergencies. The web application
is developed with a focus on the health and social awareness sector. FlameShield serves as a valuable tool
for alerting users when there will be a massive fire outbreak. Its innovative approach creates a significant
difference during fire incidents, ultimately contributing to enhanced public safety and well-being. With the
help of this web application, we can reduce the impact of fire by sending assistance to the fire-affected spot,
through prompt deployment of fire emergency forces.

### 2.1 User Classes and Characteristics

This web application helps in the health and social awareness sector.It alerts users if there is a fire outbreak.This
web application is user friendly so anyone can use this application for their emergency situation.

### 2.2 User Needs

Users will be using this web application whenever they face any emergencies related to fire. Sometimes,
situations don’t have enough time to call a fire station or talk over a phone in such terrible situations. But
users can inform fire stations with just a click through this application. Also, sometimes the fire service can
not come on time because of the proper location and address. But, this application will contain real-time
monetization so it will automatically track the users’ location and can send help instantly. Also, the people
around the fire incident spot will be notified after informing this application.

### 2.3 Operating Environment

The Operating Environment for the Flame Shield is given below.

* Operating System: Any kind of browsing that is supported by the OS.

* Database: MySQL

* Platform: Html,CSS,Python,Django Framework, Javascript.

### 2.4 Constraints

* We have to complete this project within 2 months, which is a short period of time.

* We can only include 8-10 limited features to establish this project.

* We are unable to include actual users in our project, so we are not able to obtain user feedback.

* To use this application users must have to have a smartphone and have to be able to run that phone.

### 2.5 Assumptions

* Users will have a smartphone to use this system.

* Users will have a decent internet connection.

* Users are able to use a smartphone and will have knowledge about the system.

* Users will get a minimum time to inform the system about any accident.

* Users must have basic English knowledge.

# Chapter 3

## Requirements

### 3.1 Functional Requirements

As a user, I require an online system for reporting fire outbreak incidents seamlessly. To use this application,
the user must have an account, enabling users to submit reports effectively. Upon receipt of a report, immediate
assistance should be dispatched. It is important that the system accurately displays the location of reported
incidents for efficient tracking. Furthermore, the system must include comprehensive records of fire safetycompliant architectural buildings/restaurants, ensuring users are informed about safe locations. The system
must also contain some safety tips and educational resources for the user to deal with fire more efficiently.
Additionally, the system should provide information on the locations of large water reservoirs, such as rivers
and ponds, to support firefighters with additional water sources if required.

**Front-end Requirements:** The front end will feature a user-friendly interface comprising a homepage and
admin dashboard, with options for both light and dark modes. The admin dashboard will grant access to
various functionalities. Additionally, there will be dedicated "Contact Us" and "About Us" pages providing
an overview of the web application.

**Back-end Requirements:** Upon successful login, users will receive a confirmation message, and their information will be securely stored in the database. Whenever a report will be done, the user must fill-up his/her
personal information to validate the report. The system will consist of two primary actors: users and admins,
with admins having access to all functionalities and users having access to limited features. Building safety
records will be stored in the database for reference. Admins will have the capability to send alerts to users
upon receipt of a report, ensuring timely notifications.

**Possible Features:**

1.Homepage

2. Reporting

3. Real-Time Fire Incident Tracking

4. Emergency Alerts and Notifications

5. Fire Safety Tips and Resources

6. Admin dashboard

7. Building/Restaurant Fire safety clearance records

8. GPS System

9. Nearest large reserves of water

### 3.2 Non Functional Requirements

1. Performance

2. Response time

3. Availability

4. Security

5. Accessibility

6. Usability

## Glossary

**SRS:** : A software requirements specification (SRS) is a description of a software system to be developed. The
software requirements specification lays out functional and non-functional requirements, and it may include a
set of use cases that describe user interactions that the software must provide to the user for perfect interaction.




 




















 







        