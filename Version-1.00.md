# Introduction
The traffic at the intersection of the road YetAnotherRoad is getting worse day by day as the population in the area has almost doubled in the last 5 days.
To improve the traffic conditions the council has decided to install new traffic signals and has requested whimzyLive to create a software solution to timely control the traffic lights.

## Requirements
- The system must be able to sequencely control bi-directional traffic
- System should be able to control traffic singal consisting of three lights - Red, Yellow, Green
- The wait times for Green, Red signals must be configurable as the traffic flow can vary on different days

## Proposed Solution
This will be the very first version of the Traffic management system, including only a single intersection and 4 signals - North, South, East, and West for roads.
It will be developed in .NET Core in form of a console app, which upon executing, runs infinitely until stopped.

## Features
- Automated timer based triggers for switching between lights for both signals
- Configurable Red, and Green wait times

### Technical Details
- The system makes use of the [State design pattern](https://refactoring.guru/design-patterns/state) to correctly transition to the correct state
- Traffic Controller (to be installed at every intersection) makes use of the [Mediator pattern](https://refactoring.guru/design-patterns/mediator)
 