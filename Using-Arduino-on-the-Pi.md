PlatformIO is a new command line building tool for the Arduino and other embedded platforms. It replaces inotool, arturo and the arduino command line. Its very easy to setup and runs on a Pi. 

# Setting up platformIO on the pi:

sudo apt-get install libmpc-dev libelf1 libftdi1 &&
sudo python -c "$(curl -fsSL https://raw.githubusercontent.com/platformio/platformio/master/scripts/get-platformio.py)"

## Setting up a project

* Put code in src subdirectory. 
* Put libraries in lib subdirectory.
* DON'T SYMLINK INSIDE THE SRC DIRECTORY
* Run "platformio init --board uno" to initalise the project
* To compile/upload run "platformio run"
