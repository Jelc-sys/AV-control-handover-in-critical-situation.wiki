# Meeting 12-9-2024

## Ideas for the AV experience
* Add color filter to simulate color blindness to make auditory signals widely useful
* Simulate a difficult situation for the AV to navigate, so that it must hand over control to the occupant of the car.
* The occupant could also choose to overrule the autopilot.
* The same thing could occur the other way around, where control is taken by the AV in a dangerous situation.

### How to simulate the difficult situation?
* Construction work on the road
* An unknown or narrow road
* Emergency vehicles
    * Emergency vehicle communicates with AV through V2V ahead of time, so car tells you to pull over
* Occupant is disabled (falls asleep, faints)


### Figure out ways for AV to signal to human to take over
* Auditory: Figure out how to play sounds in the simulator
* Visual: How to change colors inside the car, perhaps add the external sign to the inside of the car as well

## Driving scenarios

### Highway driving
The AV could be driving on the leftmost lane of the highway, when an emergency vehicle comes along prompting the AV to move over. There could be other AVs in the righthand lane that communicate through V2V with our AV to create space to merge.

### What is the setting going to be?
* Highway driving
    * With other traffic (no pedestrians)
    * Nonverbal communication
        * Changing speed (when someone wants to merge, for example)
        * Blinkers, high beams
        * 
* City driving
    * With other traffic, including pedestrians
    * More nonverbal communication