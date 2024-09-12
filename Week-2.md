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

To interplay with human drivers, nonverbal communication could be employed such as changing colors, using blinkers/high beam.

### City driving
There is mixed traffic in the city, with pedestrians as well. Due to the lower driving speeds and close proximity to other road users, nonverbal communication becomes a lot more important. As an example, the text sign on the outside of the car can be employed.