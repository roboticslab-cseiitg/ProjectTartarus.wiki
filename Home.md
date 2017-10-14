# Welcome to the Project Tartarus wiki!

## Getting Started

Since Tartarus runs over SWI-Prolog the first step is to ensure that you have the latter installed in your system. SWI-Prolog can be downloaded from www.swi-prolog.org.  Also ensure that you have Java installed, in case you need to use Lego NXT Robots.

> Note: All through this manual, the terms Tartarus and Platform have been used interchangeably.

### Installing and Loading the Tartarus platform

#### (i) For Windows OS

Follow the steps below to install Tartarus on your Windows-based machine:
1.	Download and install the SWI-Prolog on your system. SWI-Prolog can be downloaded from  [here](http://www.swi-prolog.org/download/stable). 
2.	Run the Tartarus installer file which can be downloaded from [here](http://www.iitg.ernet.in/cse/robotics/?page_id=2302).
3.	There are two ways to load the Tartarus platform on SWI-Prolog:
a.	If you are new to SWI-Prolog, just double-click on the Tartarus icon. This will open an SWI-Prolog instantiation with Tartarus pre-loaded onto it. You can now go ahead to use Tartarus.
b.	For others who use SWI-Prolog, just consult (load) the platform.pl file resident in the Tartarus directory.

#### (ii) For Debian based OS (Ubuntu, Raspbian Jessie)

1.	Install SWI-Prolog using the command: 
sudo apt-get install swipl
2.	Download the tarball from the link: http://www.iitg.ernet.in/cse/robotics/?page_id=2302
3.	Untar the tarball to any desired location in your system. Use the following command to untar the tarball: 
tar -xvf <tar ball> -C <desired location>
4.	In a new command line terminal, type: swipl
5.	This will start an SWI-Prolog session. Now to load the Tartarus platform, enter the command: 
consult(‘/home/<Installed Tartarus directory>/platform.pl’).
