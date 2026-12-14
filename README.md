<div align="center">

# Ismail Djebli

**Software Development · Data Engineering · Autonomous Robotics**

Hildesheim, Germany · [Connect on LinkedIn](https://www.linkedin.com/in/ismail-djebli/)

![Python](https://img.shields.io/badge/Python-24577A?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-12665D?style=flat-square)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-345D86?style=flat-square&logo=postgresql&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-245BA1?style=flat-square&logo=typescript&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00777C?style=flat-square&logo=arduino&logoColor=white)

</div>

I build software for problems I know from logistics. Since 2021, I’ve worked in letter and parcel delivery at Deutsche Post in Hildesheim. That experience shapes the questions I explore in code. How should a robot react when its route is blocked? How can someone reviewing five supplier documents find the one issue that needs attention first?

I hold an **M.Sc. in Information Management and Information Technology** from the University of Hildesheim, with a focus on business information systems, and a **Professional Master’s in Logistics Management** from ENCG Marrakech.

## Selected projects

### [Administrative Document Review Assistant](https://github.com/Isma-DJB/Administrative_Document_Review_Assistant_Showcase)

I built a local application that checks supplier onboarding documents across PDF and Excel files. It runs **12 rule-based checks** and shows reviewers the evidence, source location and suggested next step for each finding.

[![Review dashboard showing five synthetic supplier documents, including one expired insurance certificate](https://raw.githubusercontent.com/Isma-DJB/Administrative_Document_Review_Assistant_Showcase/main/assets/review-dashboard.jpg)](https://github.com/Isma-DJB/Administrative_Document_Review_Assistant_Showcase#screenshots)

In this example, the reviewer can trace an expired insurance certificate back to the date in the original PDF. The public showcase uses synthetic data. The implementation is private.

**Python · pandas · Docling · openpyxl · Streamlit · pytest**  
[Explore the workflow and validation results →](https://github.com/Isma-DJB/Administrative_Document_Review_Assistant_Showcase#verified-demonstration)

### [AI Logistics Robot](https://github.com/Isma-DJB/AI-Logistics-Robot)

I developed a robot that plans a route toward a light target, avoids obstacles and returns to base. I first tested autonomous missions in simulation, then connected the planner to a physical prototype using an overhead camera and ArUco markers.

[![Eight camera views showing the robot leaving its base and approaching the target on a calibrated grid](https://raw.githubusercontent.com/Isma-DJB/AI-Logistics-Robot/main/docs/assets/i-1.0/images/batch-e-final-mission-outbound-steps-01-08.jpg)](https://github.com/Isma-DJB/AI-Logistics-Robot#current-status)

The software suite includes **677 automated tests**. The final physical mission required manual assistance because the chassis could not follow the planned path consistently. I documented all 16 stages so readers can compare the planned route with the camera observations.

**Python · A\* pathfinding · OpenCV · Arduino · ESP32-CAM · unittest**  
[Explore the source code and mission documentation →](https://github.com/Isma-DJB/AI-Logistics-Robot)

### Travel planning platform · Private project

I’m building a platform to help travelers plan around location, time and budget constraints. My work so far includes designing a relational model for places, providers, prices and geographic data, versioning database changes and setting up a modular backend.

**SQL · PostgreSQL · PostGIS · TypeScript · Node.js · NestJS**

## How I work

- **Start with a real decision.** Identify who will use the result and what they need to do next.
- **Reuse proven tools.** Use existing libraries and APIs where they fit, then focus on the rules specific to the problem.
- **Make results traceable.** Keep the source of a finding or the observation behind a decision available for review.
- **Test the limits.** Use Git and GitHub to track changes, automate repeatable checks and document where physical tests differ from simulation.

## What I’m exploring next

I want to bring these projects closer together by building **Power BI** reports for delivery quality, exploring how **AI agents** can explain anomalies using verified data, and testing **multi-robot coordination** in warehouse simulations.
