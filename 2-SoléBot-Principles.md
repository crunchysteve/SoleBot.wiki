The aim of this project is to create a simple, scaleable and adaptable set of hardware and firmware tools to allow almost any drumkit or percussion to be operated via a MIDI signal from any drum machine, sequencer or Digital Audio Workstation (DAW) with MIDI capabilities. To this end, this wiki will provide instruction and explanation of the how and why of each step in the process.

To be simple, the mechanical hardware needs to readily available, have as few moving or electronic parts as possible per drum or percussion instrument. The firmware (software that is "hard coded" into a microcontroller's memory) has to be concise and readable, it also has to be easy to explain to a novice. All parts need to be readily available, online or locally to a person wishing to follow this project and build their own. To this end, I'm using free, open source tools to create the part designs and the firmware to operate them. Namely, OpenSACD and Arduino IDE. At a later stage, I may also expand the project to FreeCAD and PlatformIO on Visual Studio Code for broader accessibility. A project is neither simple nor accessible if it requires expensive subscription tools.

[![Like 2 sticks playing a practice drill!](https://img.youtube.com/vi/GSSUouHyVOM/0.jpg)](https://youtu.be/GSSUouHyVOM)

To be scaleable, the project needs to be modular, with reusable part designs that are easy to make and fit to each drum or percussion instrument. These modular components need to be controlled centrally but mounted specifically on each drum they're built for, while the central microcontroller needs to be mounted front and centre for easy wiring and distribution of control signals to the mechanisms which will operate the drums and percussion. If you can understand the signal paths of a guitar effects pedal array, especially one with multiple "loops" to different pedal arrays, you will be able to understand the control wiring of this project.

To be adaptable, brackets to mount beaters will need to be flexible in design, as will brackets to mount control hardware and facilitate cabling between the controller and beater hardwares. A Tama kit has different rim dimensions to a Pearl kit so, while the current brackets are designed specifically for my compact (16" kick), four-piece kit, the design files should eventually accomodate a wide range of drum and percussion architectures.

This is not an original idea. The robotic heavy metal covers band Compressorhead is probably the state of the engineering arts involved. At a less advanced level there are several other robotic drum and percussion projects, both here on GitHub and further afield. The aim of this project is to generalise the tools to allow musicians to create something more than a "band in a box" with their DAW. The example I will come back to to illustrate this is my Alesis SR18 drum machine. This device has a bass track as well as its various drum and percussion tracks. If I were to do a show backed by this machine, while the sound would be great, the staging would be just one guy singing and playing guitar. Attach this drum machine to a robotic drum set and a robotic bass guitar, where there are moving parts playing beats and notes, and those individual control tracks are also triggering lighting effects, the show becomes almost as dynamic as a human live band. It becomes an opportunity for a single musician to compete on price point with a DJ, while making the same money. More musicians making live music! I'm a dreamer, if nothing else.

Now, I mention a robotic bass in that previous paragraph. Yes, I have plans to create one of those, too, but am focussing on the drums first. The concepts at play in the drumming robot are adaptable to bass, guitar, keys, even wind and brass. While most of these are beyond the scope of this project, they'd be more than doable by anybody who begins learning how to with this project. What we learn making a robotic drum kit will teach us how to make any instrument a part of a robotic band.

Meanwhile, if you've not seen them before, check out Compressorhead's cover of "Ace Of Spades" by Motörhead...

[![Compressorhead's cover of "Ace Of Spades" by Motörhead](https://img.youtube.com/vi/3RBSkq-_St8/0.jpg)](https://youtu.be/3RBSkq-_St8)

## Mechanical

### Motors

(---)

### Percussion Instruments

(---)

### Brackets

(---)

### Other Hardware

(---)

### Tools

(---)

## Electronics

### Microcontrollers

(---)

### Power Drivers (MOSFETs)

(---)

### Wiring

(---)

### Electronics Tools

(---)

## Firmware (code)

### MIDI

(---)

### 

### Arduino IDE

(---)