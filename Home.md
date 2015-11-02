Welcome to the ChemicalPlant wiki!

The goal of this project is to create a Raspberry Pi- and/or Arduino-based emulation of a chemical plant process controller that will be used during an event to introduce cybersecurity concepts to high school students. This controller will be programmed to create a mixture of colored water by pumping water from three source jars in a particular combination into a single collector jar.

The source jars will contain red, green, and blue food coloring. The process will be configured to pump each color at specific times for specific durations into a collector jar in which the water will become the desired color. For instance, pump 1 (red) may run for 3 seconds every 20 seconds; pump 2 (green) will run for 1 second every 30 seconds; and pump 3 (green) will run 2 seconds every 60 seconds.

The students will be tasked with finding security holes in the application for remediation, so there should be some security holes built-in for the students to discover. For instance, there may be an insufficient check on account privileges that allows a regular user to elevate her privileges to administrator.

This project will be made open source with a Creative Commons license in order to share with the community, so no code requiring third-party licenses should be included in this project.

# Interface #

I would like the interface to be a command-line application at this point. A web-based front end will be added in a later project.

# Functions #

## Modes ##
The application should allow for two different functional modes the will be tied to different account roles.

### Maintenance mode - ###
	This mode is enabled by technicians with the “Configuration” account role for initial configuration of the process and maintenance. They have the ability to suppress alarms and have full configuration access to change and/or modify the timing of the process in milliseconds. This mode also allows the pumps to be run in reverse;

### Safety mode - ###
	Shuts down the process in case of emergency;

### Monitor mode - ###
	This is the mode the controller should be in the majority of the time. It prevents accidental changes, and allows the “Monitor” users to check status without the ability to make only minor changes.

## Role-Based Access Controls ##

### Administrator account: ###
	Create users;
	Assign users to roles;
	Enable/disable user accounts.
### Configuration account: ###
	Set timing of the sequence of the process;
	Modify sequence;
	Set the directions of the pumps;
	Take one or more pumps offline;
	Set configuration parameters for Monitor users.
### Monitor account: ###
	Read-only access to monitor status of the lights, controller, and open alarms; 
	May mark alarms as closed:
	May make modification to timing of lights within configured parameters;
	May put the system in Safety mode in an emergency.

## Alarm Conditions ##

The controller should generate alarms in the interface under the following conditions:

An attempt to set a parameter outside of acceptable bounds is made or is successful;
A pump comes offline or online;
A pump is run in reverse.

## Status Codes ##

Status codes or the ability to create status codes will be provided as a basis for future functionality additions.

## Security Logging ##

Basic security logging will provided for the following events:

Login;
Logout;
Alarm condition generated;
Alarm condition closed;
Maintenance mode enabled.

Security logging can be enabled/disabled with administrator privileges.

The following information will be included in the logs:

Date and time of the event;
User name;
Short description of the event based upon the descriptions of the events above.
