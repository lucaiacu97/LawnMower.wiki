# Overview  
Maintaining a lawn is a repetitive, time-consuming task, especially when dealing with a large garden filled with obstacles.

Manually maneuvering around these elements requires constant attention, making the process both physically demanding and inefficient. In such scenarios, automation presents a practical solution by handling these challenges systematically and with precision.

This project aims to develop a fully autonomous lawn mowing system capable of navigating complex layouts, adapting its path around obstacles, and maintaining a consistent cutting pattern without the fatigue and inconsistencies of manual labor. With smart scheduling, adaptive obstacle handling, and customizable mowing zones, the system enhances convenience and ensures a well-maintained lawn with minimal user intervention.

## General structure
The system is divided into three interdependent components:

### Mower
The core autonomous unit responsible for physically cutting the grass.
It navigates the lawn using a suite of sensors to detect obstacles and ensure full coverage while transmitting essential telemetry data. Its function is primarily to manage the real-time issues, leaving the long-term planning to the station.
### Station
A centralized hub that functions both as a charging base and as a high-bandwidth communication and data-processing center.
The station is in charge of computationally intensive tasks, managing communications, and supports firmware updates and diagnostics.
### User interface
A mobile app that enables remote control, scheduling, monitoring, and performance analysis.
It displays real-time data (battery status, task progress, etc.) and allows users to set preferences and receive maintenance alerts.
## Operational Principles
After a setup that maps the garden and its obstacles, the system operates as a coordinated whole:

The mower begins its operation either on a predefined schedule or via a direct command from the mobile app.
The station, given the map of the portion of garden to cut, computes the best strategy for navigation and starts the mower with instructions according to the plan
The mower starts moving and cutting, while handling real-time scenarios
Frequently the mower checks its position with the station, sending the last movements done
Now 2 main problems might occur:
A mis-position is detected
The station stops the mower until the mower receives the correct position and the station sends the new path to follow to cover also any patch of grass that might were not cut due to the position error
The mower detects an obstacle
The station checks the mower position and orientation, and returns to the mower if the obstacle is not present in the map, in which case the mower moves around it to map the obstacle size and position
The mower returns to ordinary moving and cutting
Ones the mower finishes its job or the battery power is low, it returns to the station were all data are transferred to the user app and the battery of the mower can be charged