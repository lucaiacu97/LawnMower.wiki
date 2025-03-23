# Introduction
Maintaining a lawn is a repetitive, time-consuming task, especially when dealing with a large garden filled with obstacles.  
Manually maneuvering around these elements requires constant attention, making the process both physically demanding and inefficient.  
In such scenarios, automation presents a practical solution by handling these challenges systematically and with precision.

## About the project
This project aims to develop a fully autonomous lawn mowing system capable of navigating complex layouts, adapting its path around obstacles, and maintaining a consistent cutting pattern without the fatigue and inconsistencies of manual labor.  
With smart scheduling, adaptive obstacle handling, and customizable mowing zones, the system enhances convenience and ensures a well-maintained lawn with minimal user intervention.  

## The target
The goal of this project is to develop an autonomous lawn mowing system that is both cost-effective and capable of handling a variety of real-world challenges found in residential and commercial gardens.  
The design prioritizes affordability without compromising functionality, ensuring that the system remains accessible while delivering reliable performance.  
It must navigate despite various challenges, such as:
- Complex obstacle layouts – The mower must detect and maneuver around trees, bushes, and temporary obstacles like outdoor furniture.
- Varied terrain – The system should operate effectively on different surfaces, like soft grass, uneven soil and permeable grass pavers.
- Large areas – The mower must efficiently cover extensive gardens while optimizing battery usage and mowing time.
- Narrow passages – It should be capable of navigating tight spaces without getting stuck and with high precision.
- Steep slopes – The design must ensure stability and traction on inclines, preventing slippage or loss of control.
- Raised areas – Some parts of the terrain may include strips of wall (over 10 cm high), requiring the system to navigate transitions between the ground and elevated surfaces.

## Objectives
Beyond its technical ambitions, this project allows me to challenge and expand my theoretical knowledge, practical skills, and problem-solving abilities.  
Moreover, it is a great opportunity for professional growth by enhancing my expertise in automation and project management.  
Typically, various aspects of automation are handled by separate departments in industrial settings, while this project bridges those disciplines—from hardware integration and software development to data analysis—offering a comprehensive, hands-on learning experience.  
Additionally, developing a challenging system demands a structured, disciplined approach to avoid excessive time consumption and high research and development costs.  
This forces me to refine my skills in project planning, risk management, and iterative improvement—key competencies for managing larger, more complex projects in the future.

# System architecture 
## High-level structure
The system is divided into three interdependent components:
- Mower:  
The core autonomous unit responsible for physically cutting the grass.  
It navigates the lawn using a suite of sensors to detect obstacles and ensure full coverage while transmitting essential telemetry data.
Its function is primarily to manage the real-time issues, leaving the long-term planning to the station.
- Station:  
A centralized hub that functions both as a charging base and as a high-bandwidth communication and data-processing center.  
The station is in charge of computationally intensive tasks, managing communications, and supports firmware updates and diagnostics.
- User interface:  
A mobile app that enables remote control, scheduling, monitoring, and performance analysis.  
It displays real-time data (battery status, task progress, etc.) and allows users to set preferences and receive maintenance alerts.

## Operational Principles
After a setup that maps the garden and its obstacles, the system operates as a coordinated whole:  
- The mower begins its operation either on a predefined schedule or via a direct command from the mobile app.
- The station, given the map of the portion of garden to cut, computes the best strategy for navigation and starts the mower with instructions according to the plan
- The mower starts moving and cutting, while handling real-time scenarios
- Frequently the mower checks its position with the station, sending the last movements done
- Now 2 main problems might occur:  
    - A mis-position is detected  
    The station  stops the mower until the mower receives the correct position and the station sends the new path to follow to cover also any patch of grass that might were not cut due to the position error
    - The mower detects an obstacle  
    The station checks the mower position and orientation, and returns to the mower if the obstacle is not present in the map, in which case the mower moves around it to map the obstacle size and position
- The mower returns to ordinary moving and cutting
- Ones the mower finishes its job or the battery power is low, it returns to the station were all data are transferred to the user app and the battery of the mower can be charged

# System design
## Lower-level structure
The design is mainly composed by:  
- Hardware 
- Communication
- Orientation and navigation

### Hardware
The hardware section can be divided into two main units:
- the mower
- the sttion.

#### Mower
The mower is the mobile unit designed to navigate, detect obstacles, and cut grass efficiently under various environmental conditions.
- Embedded Controller:
    - The STM32F407 was chosen, due to its ability to balance processing power with energy efficiency and supports multiple interfaces (UART, SPI, I2C, PWM), but mainly because already owned.
- Motors and Actuators:
    - Drive Motors: Two independent motors enable differential steering. BLDC motors are preferred for their efficiency and durability, though brushed DC motors remain an alternative.
    - Cutting Motor: A high-torque motor powers the cutting mechanism with integrated safety features (emergency stop, lift sensors).
- Navigation & Localization Sensors:
    - IMU (for real-time orientation and tilt)
    - Wheel Encoders (to estimate distance traveled)
    - Optional: GPS for enhanced localization in open spaces.
- Obstacle Detection & Safety:
    - Ultrasonic or LiDAR sensors for real-time detection
    - Bumper sensors as redundant safety measures
    - Optional: Camera for future AI-based object detection.
- Communication Modules:
    - LoRa Module: For low-power, long-range telemetry during field operation.
    - Wi-Fi module: Activated during docking for detailed data transfer and diagnostics.
- Power System:
    - Battery Options: Li-ion or LiFePO4, with a preference for LiFePO4 for its longevity and safety.
    - Battery Management System (BMS): Monitors charge levels and optimizes energy distribution across all components.

#### Station
The station is both a charging base and a central hub for data processing and communication.
- Computing Unit: A high-performance microcontroller or single-board computer (e.g., Raspberry Pi) handles real-time data logging, system diagnostics, and control.
- Docking Mechanism: Ensures precise alignment and efficient charging, aided by sensors for proper contact.
- Charging System: Designed to balance fast charging with long-term battery health by preventing overcharging and overheating.
- MQTT Broker: Manages all communications between the mower, station, and app.
- Communication Modules:
    - LoRa Module: long-range telemetry to communicate with the mower.
    - Wi-Fi module: for transfering complex data with user app and mower while charging
- Optional Enhancements: Environmental sensors to monitor conditions (temperature, humidity) that might affect performance.

### Communication
Reliable communication is critical to enable the user to configure and adjust operations via app, but more importantly the transferring of data between the mower and the station to ensure real-time analys and diagnostic.
The most reliable solution is using a hybrid approach using Wifi and Lora communicating using mqtt protocol.

#### Wifi
The Wifi communication is best for firmware updates, detailed diagnostics, and high-data transfers.
However it can presents connectivity issues if used when the mower is far away from the router, therefore its function is limited for user-station comunication and when the mower is charging inside the station.

#### LoRa
The LoRa technology is best for long range and battery efficiency communication.  
It is needed due to the dimensions of the garden and possible interference with the obstacles.  
It provides low data rate, but it sufficient for the real-time communication between the station and the mower.

#### Mqtt
It is a lightweight protocol of communication that also supports a publish/subscribe model and offers Quality of Service (QoS) levels to ensure message reliability.

### Orientation and Navigation
Effective navigation is key to ensuring complete and efficient lawn coverage. Several approaches were considered:

Wheel Encoders: Measure rotations to estimate distance traveled.
IMU: Provides data on acceleration and angular velocity to determine orientation.
GPS: Offers absolute positioning but can be unreliable in obstructed environments.
LiDAR and Computer Vision: Enable dynamic mapping and obstacle detection but require significant processing power.
SLAM (Simultaneous Localization and Mapping): Uses sensor fusion to build a map and track position, though at higher complexity and cost.
6.2 Chosen Method: Dead Reckoning with Wheel Encoders and IMU
Strategy:
The primary navigation method employs dead reckoning by fusing data from wheel encoders and an IMU.

Advantages:

Cost-Effective: Utilizes affordable and readily available components.
Self-Contained: Operates independently without reliance on external signals.
Simplicity: Easier integration with the existing control system.
Challenges:

Accumulated Drift: Small measurement errors may compound over time.
Wheel Slippage: Can result in inaccurate distance estimation.
Mitigation: Periodic recalibration or supplemental sensor inputs may be required to maintain accuracy.
6.3 Path Planning: Random vs. Structured Approaches
Random Movement:

Pros: Simplicity and minimal processing overhead.
Cons: Can lead to redundant passes and inefficient energy use.
Structured Coverage (Preferred):

Pros: Follows predetermined patterns (e.g., grid, spiral, parallel lines) to ensure full coverage with minimal redundancy and optimized energy consumption.
Cons: Requires precise positioning and more advanced path-planning algorithms.
6.4 Future Enhancements: AI-Assisted Navigation
To further boost navigation efficiency, future iterations may incorporate:

Computer Vision: For real-time terrain analysis and dynamic obstacle detection.
SLAM Algorithms: To build and update an internal map for more accurate localization.
Machine Learning: To refine path planning based on historical data and environmental conditions.
Challenges with AI Integration:

Increased computational load may require offloading processing to the station.
Higher hardware costs and greater system complexity.
More sophisticated data management and software development.
Conclusion
This project is not merely about building an autonomous lawn mower—it’s an evolving learning platform. By integrating robust hardware, reliable communication, and advanced navigation techniques, the system offers a scalable and adaptable solution. The design lays a solid foundation for future enhancements, including AI-driven navigation and predictive maintenance, ensuring its relevance and applicability well beyond lawn maintenance.