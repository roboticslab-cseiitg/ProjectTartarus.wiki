# Welcome to the Project Tartarus wiki!

## <img src="https://github.com/tushar-semwal/ProjectTartarus/blob/master/Images/Tartarus.ico" width="80" height="80" /> Introducing Tartarus 
Written in SWI-Prolog, Tartarus, facilitates users to create overlay sort of network of nodes comprising either a single PC/laptop/embedded system or several such devices connected as a LAN (wired/wireless) and then program both static and mobile agents. Agents in Tartarus are basically programs written in Prolog. They can be programmed to perform tasks autonomously at select nodes and even migrate to others in the network they inhabit. Such agents can even be programmed to clone (copy and multiply) on-the-fly and then move around the network and execute tasks concurrently, providing a distributed and decentralized processing environment. These agents can also carry programs as payloads. Payloads could be written in Prolog or Python and executed at desired nodes. One could try out using other languages as well. Agents can communicate amongst one another and also with programs at a node. As of now, Tartarus can be run on Windows, Ubuntu and Raspbian operating systems. Tartarus can run on the Raspberry Pi. It can be used to sense the sensors on-board and also control the actuators (motors, relays, etc.) connected to the board.

For an interactive gist, please watch this [video](https://youtu.be/VeryfhtT5Tk):
## Getting Started

Since Tartarus runs over SWI-Prolog the first step is to ensure that you have the latter installed on your system. SWI-Prolog can be downloaded from www.swi-prolog.org.  Also ensure that you have Java installed, in case you need to use Lego NXT Robots.

> Note: All through this manual, the terms Tartarus and Platform have been used interchangeably.

### Installing and Loading the Tartarus platform

#### (i) For Windows OS

Follow the steps below to install Tartarus on your Windows-based machine:
1.	Download and install the SWI-Prolog on your system. SWI-Prolog can be downloaded from  [here](http://www.swi-prolog.org/download/stable). 
2.	Run the Tartarus installer file which can be downloaded from [here](http://www.iitg.ernet.in/cse/robotics/?page_id=2302).
3.	There are two ways to load the Tartarus platform on SWI-Prolog:
* If you are new to SWI-Prolog, just double-click on the Tartarus icon. This will open an SWI-Prolog instantiation with Tartarus pre-loaded onto it. You can now go ahead to use Tartarus.
* For others who use SWI-Prolog, just consult (load) the platform.pl file resident in the Tartarus directory.

#### (ii) For Debian based OS (Ubuntu, Raspbian Jessie)

1.	Install SWI-Prolog using the command: 
sudo apt-get install swipl
2.	Download the tarball from [here](http://www.iitg.ernet.in/cse/robotics/?page_id=2302).
3.	Untar the tarball to any desired location in your system. Use the following command to untar the tarball: 
        ```tar -xvf <tar ball> -C <desired location>```
4.	In a new command line terminal, type: 
        ```$ swipl```
5.	This will start an SWI-Prolog session. Now to load the Tartarus platform, enter the command: 
        ```consult(‘/home/<Installed Tartarus directory>/platform.pl’).```

## Tartarus Built-in Predicates

Tartarus provides a range of predicates to be used in conjunction with agent programming. They have been categorized below for convenience.

| Platform predicates| Agent predicates| Log Server | Miscellaneous |
|:-------------: |:-------------:|:-----:|:---------------:|
| [start_tartarus/2](https://github.com/roboticslab-cseiitg/ProjectTartarus/wiki/start_tartarus) | [create_mobile_agent/3](https://github.com/roboticslab-cseiitg/ProjectTartarus/wiki/create_mobile_agent) | [set_log_server/2](https://github.com/roboticslab-cseiitg/ProjectTartarus/wiki/set_log_server)|[get_new_name/2](https://github.com/roboticslab-cseiitg/ProjectTartarus/wiki/get_new_name)|
| [close_tartarus/0](https://github.com/roboticslab-cseiitg/ProjectTartarus/wiki/close_tartarus)  | [create_static_agent/3](https://github.com/roboticslab-cseiitg/ProjectTartarus/wiki/create_static_agent)|   [send_log/2](https://github.com/roboticslab-cseiitg/ProjectTartarus/wiki/send_log) | [get_new_name_alpha/1](https://github.com/roboticslab-cseiitg/ProjectTartarus/wiki/get_new_name_alpha)|
|  [reset_tartarus/0](https://github.com/roboticslab-cseiitg/ProjectTartarus/wiki/reset_tartarus)     |   [purge_agent/1](https://github.com/roboticslab-cseiitg/ProjectTartarus/wiki/purge_agent)    |   -   | - |
| [print_tartarus_status/0](https://github.com/roboticslab-cseiitg/ProjectTartarus/wiki/print_tartarus_status) | [execute_agent/3](https://github.com/roboticslab-cseiitg/ProjectTartarus/wiki/execute_agent) | - | - |
| [assert_file_to_tartarus/1](https://github.com/roboticslab-cseiitg/ProjectTartarus/wiki/assert_file_to_tartarus)| [execute_agent/4](https://github.com/roboticslab-cseiitg/ProjectTartarus/wiki/execute_agent_4)| - | - |			
| [get_tartarus_details/2](https://github.com/roboticslab-cseiitg/ProjectTartarus/wiki/get_tartarus_details) | [add_payload/2](https://github.com/roboticslab-cseiitg/ProjectTartarus/wiki/add_payload)	| - | - |
| [set_token/1](https://github.com/roboticslab-cseiitg/ProjectTartarus/wiki/set_token) | [remove_payload/2](https://github.com/roboticslab-cseiitg/ProjectTartarus/wiki/remove_payload)| - | - |				
| [load_tartarus_state/1](https://github.com/roboticslab-cseiitg/ProjectTartarus/wiki/load_tartarus_state) | [clone_agent/3](https://github.com/roboticslab-cseiitg/ProjectTartarus/wiki/clone_agent) | - | - |	
| [save_tartarus_state/1](https://github.com/roboticslab-cseiitg/ProjectTartarus/wiki/save_tartarus_state) | [move_agent/2](https://github.com/roboticslab-cseiitg/ProjectTartarus/wiki/move_agent)  | - | - |
| - |  [add_token/2](https://github.com/roboticslab-cseiitg/ProjectTartarus/wiki/add_token) | - | - |		
| - |  [save_agent/2](https://github.com/roboticslab-cseiitg/ProjectTartarus/wiki/save_agent) | - | - |
| - | [isexist_agent/3](https://github.com/roboticslab-cseiitg/ProjectTartarus/wiki/isexist_agent)| - | - |
| - | [list_agent/0](https://github.com/roboticslab-cseiitg/ProjectTartarus/wiki/list_agent) | - | - |
			
# AgPi: An interface for Tartarus and Raspberry Pi
Tartarus has transcended its predecessor by diving into the realm of embedded systems such as Raspberry Pi. Through a WiringPi-Prolog wrapper, the mobile agents can now access the hardware inputs and output pins of a Raspberry Pi, making Tartarus a cross-device emulator software. 
To avail AgPi and know more about it, click [here](https://github.com/roboticslab-cseiitg/ProjectTartarus/wiki/AgPi:-Agents-on-Raspberry-Pi)!

			
