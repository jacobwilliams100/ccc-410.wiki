# Methods for implementing Footpath GPS Navigation with MOAA Weather Satellite Data

Since [Organic Maps](https://github.com/jacobwilliams100/ccc-410/wiki/Literature-Review) already implements most of what [Topic 1](https://github.com/jacobwilliams100/ccc-410/wiki#topic-1-opensource-gps-navigator) seeks to accomplish, and is open-source in both design and implementation. After an informal testing phase of using the program for day-to-day navigation tasks, I have assessed it as a suitable starting point for integrating footpath navigation with weather data received via satellite from MOAA.

## Learning the Organic Maps Codebase

In order to know how to implement new features, I will need to spend some time familiarizing myself with the project's codebase. As an open-source project, all of the project's code is publicly available on GitHub [1]. It is large and complex, and it will take some time to figure this out. Specifically, I need to figure out which files need to be modified, potential new files that need to be created. 

## Outline of Desired Feature Implementation

The modifications will need to allow the program to interface with a compact hardware QFH antenna, receive and parse weather data from the current location, and display it in a logical way on the Organic Maps GUI. I already found some resources for doing this on an open-source platform [2]. For simplicity's sake, implementation will be limited to the Linux Desktop version of the software for now.

### Improving my familiarity with C++

Since Organic Maps is programmed in C++, a programming language I have little experience with, I will need to improve my skills with this language substantially. To do this, I will be utilizing tutorials such as learnCPP.com [3] and Stanley Lippmann's C++ Primer textbook [4]. Most of my programming experience is with Java and Python, so this could be challenging.

## Testing

Throughout development, I will test features of this implementation for incremental partial functionality. Once I believe the application is feature-complete, I will begin testing its use in the field.

## References

1. GitHub - organicmaps

https://github.com/organicmaps/organicmaps/tree/master

2. Autodesk Instructables - Raspberry Pi NOAA Weather Satellite Receiver

https://www.instructables.com/Raspberry-Pi-NOAA-Weather-Satellite-Receiver/

3. LearnC++ - Skill Up with Free Tutorials

https://www.learncpp.com/

4. Stanley Lippman - C++ Primer

https://zhjwpku.com/assets/pdf/books/C++.Primer.5th.Edition_2013.pdf
