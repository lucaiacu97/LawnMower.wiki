# Introduction
Maintaining a lawn is a repetitive, time-consuming task, especially when dealing with a large garden filled with trees, bushes, and other obstacles.  
Manually maneuvering around these elements requires constant attention, making the process both physically demanding and inefficient.  
In such scenarios, automation presents a practical solution by handling these challenges systematically and with precision.

This project aims to develop a fully autonomous lawn mowing system capable of navigating complex layouts, adapting its path around obstacles, and maintaining a consistent cutting pattern without the fatigue and inconsistencies of manual labor.  
With smart scheduling, adaptive obstacle handling, and customizable mowing zones, the system enhances convenience and ensures a well-maintained lawn with minimal user intervention.  

Beyond its technical ambitions, this project allows me to challenge and expand my theoretical knowledge, practical skills, and problem-solving abilities.  
Moreover, it is a great opportunity for professional growth by enhancing my expertise in automation and project management.  
Typically, various aspects of automation are handled by separate departments in industrial settings, while this project bridges those disciplines—from hardware integration and software development to data analysis—offering a comprehensive, hands-on learning experience.  
Additionally, developing a challenging system demands a structured, disciplined approach to avoid excessive time consumption and high research and development costs.  
This forces me to refine my skills in project planning, risk management, and iterative improvement—key competencies for managing larger, more complex projects in the future.

In summary, I see the autonomous lawn mowing system as more than just an automation project, it is an opportunity for growing and learning.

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
- the station.

#### Mower
The mower is the mobile unit designed to navigate, detect obstacles, and cut grass efficiently under various environmental conditions.

- Embedded Controller:
    - Selection: STM32F4 Series (e.g., STM32F407)
Rationale: Balances processing power with energy efficiency and supports multiple interfaces (UART, SPI, I2C, PWM).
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
Overview:
The station is both a charging base and a central hub for data processing and communication.

Key Components:

Recharging and Power Management:

Docking Mechanism: Ensures precise alignment and efficient charging, aided by sensors for proper contact.
Charging System: Designed to balance fast charging with long-term battery health by preventing overcharging and overheating.
Data Processing and Communication:

Computing Unit: A high-performance microcontroller or single-board computer (e.g., Raspberry Pi) handles real-time data logging, system diagnostics, and control.
MQTT Broker: Manages all communications between the mower, station, and app.
High-Speed Connectivity: Integrated Wi-Fi and Bluetooth modules enable rapid data transfers when the mower is docked.
Optional Enhancements:

Environmental sensors to monitor conditions (temperature, humidity) that might affect performance.
Security measures such as cameras to monitor the docking area and prevent unauthorized access.

5.3 Integration and Assembly
Mower Assembly:

The STM32F4 controller orchestrates all functions—sensor data processing, motor control, and communication.
Dedicated motor drivers and strategically placed sensors ensure precise operation and obstacle avoidance.
The integrated power system efficiently manages energy distribution across all modules.
Station Setup:

The docking mechanism is engineered for precise alignment to maximize charging efficiency.
Automated communication between the mower and station guarantees smooth transitions between low-power telemetry and high-bandwidth data exchange.
The station serves as the operational command center, overseeing diagnostics, data logging, and firmware updates.
Overall Integration:

The modular design allows independent optimization of the mower and station.
Seamless switching between communication modes and robust data handling lay the foundation for future enhancements like AI-based navigation and predictive maintenance analytics.


## Communication
4.1 Importance of Robust Communication
Reliable communication is critical to ensure:

Telemetry: Continuous reporting of battery status, progress, and potential errors.
Remote Control: Enabling users to configure and adjust operations via the app.
Data Exchange: Transferring sensor and operational data for real-time analysis and diagnostics.
Firmware Updates: Applying updates to enhance performance and address issues.
4.2 Evaluating Communication Technologies
Several wireless technologies were considered:

LoRa:
Range: 2–15 km
Power Consumption: Very low
Data Rate: 0.3–50 kbps
Use Case: Ideal for lightweight telemetry and basic messaging.
Wi-Fi:
Range: 30–100 m
Power Consumption: High
Data Rate: Up to ~100 Mbps
Use Case: Best for firmware updates, detailed diagnostics, and high-data transfers.
Bluetooth:
Range: 10–50 m
Use Case: Useful for close-range control and pairing.
Cellular (4G/5G):
Range: Global
Note: Overkill for local operations due to high power consumption and cost.
Zigbee:
Range: 10–100 m
Data Rate: Low (~250 kbps)
Limitation: Limited outdoor coverage.
Final Decision:
A hybrid approach was chosen—using LoRa for long-range, low-power communication during field operations and switching to Wi-Fi (or Bluetooth) when docked for high-bandwidth data exchange.

4.3 Seamless Mode Transition
Key challenges and solutions include:

Automatic Detection: The mower automatically detects when it’s within Wi-Fi range at the station and switches from LoRa to Wi-Fi.
Data Integrity: Transition management ensures no data is lost during mode switches.
Fallback Mechanism: In case Wi-Fi connectivity fails, the system reverts to LoRa to maintain critical communication.
Periodic Pinging: Regular pings to the station help assess connectivity and ensure smooth transitions.
4.4 Protocol Selection
After assessing several protocols:

HTTP: Not ideal due to its pull-based nature.
WebSockets: Supports real-time communication but has high overhead.
MQTT:
Advantages: Lightweight, supports a publish/subscribe model, and offers Quality of Service (QoS) levels to ensure message reliability.
Final Choice: MQTT is used as the unified messaging protocol across the mower, station, and app.
CoAP: Considered less flexible compared to MQTT.
4.5 Communication Summary
LoRa: For long-range telemetry during operation.
Wi-Fi/Bluetooth: For high-speed data exchange when docked.
MQTT Protocol: Provides a reliable, scalable, and efficient messaging backbone.
Seamless Transition: Automated handover between communication modes ensures continuous data flow.


## Orientation and Navigation
6.1 Overview of Navigation Methods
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