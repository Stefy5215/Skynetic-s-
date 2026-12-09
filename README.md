# Skynetics

Aerofix is a project developed by Skynetic's, a Guatemalan team participating in WRO 2026, on the road to Puerto Rico. 🇬🇹

<img width="1086" height="1448" alt="image" src="https://github.com/user-attachments/assets/d8e3e571-fc5a-4768-8930-938ec0731b0a" />

<a href="https://www.instagram.com/Skynetics.team/" target="_blank">
  <img src="https://cdn.simpleicons.org/instagram/E4405F" width="22" align="center"> </a>
   LEARN MORE ABOUT SKYNETIC'S

## TEAM MEMBERS 🩷

- Melanny Jimena Lisseth Muralles Estrada (Lead Programmer)

- Kyrsten Arlette Nicole Márquez Escobar (Lead Designer)

- Stefany Andrea Tobar de Paz (Electronics Specialist)

We are Skynetic's, a team of three 16-year-old Guatemalan girls passionate about technology, robotics, and innovation. We combine our skills in programming, electronics, and design to create solutions that generate a positive impact, driven by our desire to learn, overcome new challenges, and showcase Guatemala's young talent at WRO 2026. 

## Discover Our Project

- [Fieldwork and Validation](FIELDWORK.md)
- [Computer Vision](Computer_Vision/)
- [Communication](Communication/)

## Meet Aerofix 🎥

Discover how we turn technology into a tool to protect history and preserve our cultural heritage for future generations.


[![Watch Aerofix in Action](https://img.youtube.com/vi/O5u81x28sIo/0.jpg)](https://youtu.be/O5u81x28sIo)

▶️ [Watch the full video on YouTube](https://youtu.be/O5u81x28sIo)

## Table of Contents

- [What is Aerofix?](#what-is-aerofix)

- [Robot Views](#robot-views)

- [Problem Statement](#problem-statement)

- [Why Did We Choose to Develop a Drone?](#why-did-we-choose-to-develop-a-drone)

- [General Objective](#general-objective)

- [Specific Objectives](#specific-objectives)

- [How Does Aerofix Work?](#how-does-aerofix-work)

## What is Aerofix?

Aerofix is an autonomous aerial robotic system developed by Skynetic's that integrates flight technology, electronics, computer vision, and artificial intelligence to perform visual inspections of historical structures. It consists of an aerial platform equipped with image capture systems, computational processing capabilities, and electronic components that enable the system to perform its various functions.

The drone incorporates a camera that captures images of surfaces during the inspection process. These images are processed using computer vision and artificial intelligence tools, allowing the system to identify potential cracks and analyze their characteristics. Based on this processing, the system classifies its findings into three severity levels: mild, critical, and urgent, according to the classification criteria established within the project.

Aerofix also integrates Aerofissure, a complementary application that serves as an interface for visualizing and consulting the results obtained during inspections. It displays the identified findings, their classification, and the corresponding recommendations for each severity level. These recommendations are based on technical documentation and U.S. assessment criteria used as references throughout the project.

Additionally, Aerofissure incorporates a voice notification system that communicates results and alerts generated during the analysis, facilitating access to information without relying exclusively on the screen.

Together, Aerofix consists of an aerial platform, an electronic and computational system for image capture and processing, artificial intelligence tools, and a results management application. These elements work together to carry out the inspection process and present the information obtained.

## ROBOT VIEWS

| FRONT VIEW | REAR VIEW |
|:---:|:---:|
| ![Front](imagenes/frente.jpg.jpeg) | ![Rear](imagenes/Atrás.jpg.jpeg) |

| LEFT SIDE | RIGHT SIDE |
|:---:|:---:|
| ![Left](imagenes/Izquierda.jpg.jpeg) | ![Right](imagenes/Derecha.jpg.jpeg) |

| TOP VIEW | BOTTOM VIEW |
|:---:|:---:|
| ![Top](imagenes/Arriba.jpg.jpeg) | ![Bottom](imagenes/Abajo.jpg.jpeg) |

## Problem Statement

In every corner of the world, there are structures that preserve part of our history: monuments, temples, archaeological sites, and buildings that have stood for generations. However, the passage of time does not always treat them kindly.

Humidity, climate variations, pollution, and material degradation cause damage that may begin with small cracks and eventually compromise the preservation of an entire structure. In many cases, this deterioration goes unnoticed or occurs in hard-to-reach areas, making inspection and monitoring more challenging.

But when a historical structure is lost, it is not only its walls that disappear. A part of the memory, identity, and stories it represents is also lost. Behind every monument lies a legacy that, once lost, can never truly be rebuilt.

## Why Did We Choose to Develop a Drone?

When analyzing the challenges involved in inspecting historical structures, we realized that we needed a tool capable of moving and capturing images from different perspectives, including elevated and hard-to-reach areas. Therefore, we chose to develop a drone: an aerial platform capable of approaching different surfaces without relying on scaffolding or requiring a person to physically access every inspection point.

Unlike a fixed camera or a ground-based inspection tool, a drone can move around a structure, adjust its position, and capture images from different angles. This expands visual coverage and allows the documentation of areas that might go unnoticed during conventional inspections.

Furthermore, by integrating a camera with computer vision and artificial intelligence tools, we transformed the drone into part of an intelligent analysis system rather than using it solely to capture photographs.

We chose a drone because we wanted to bring technology to places where human observation may be limited, combining aerial mobility, intelligent image processing, and digital analysis into a single solution.

## General Objective

To contribute to the preservation of humanity's historical and cultural heritage through the application of robotics and artificial intelligence technologies that enable the timely identification of potential damage in historical structures, facilitating their inspection, monitoring, and assessment, so that the traces of our past do not disappear over time and future generations can discover, appreciate, and preserve what tells the story of who we are.

## Specific Objectives

1. Facilitate the visual inspection of historical structures, including elevated and hard-to-reach areas.

2. Support the timely identification of cracks and other signs of deterioration that may require specialized assessment.

3. Provide organized information about identified damage to facilitate monitoring and prioritization.

4. Promote the use of robotics and artificial intelligence as supporting tools for cultural heritage conservation.

5. Contribute to the protection of communities' historical, architectural, and cultural memory for future generations.

## How Does Aerofix Work?

## 01. Crack Detection

**Tool:** HuskyLens Smart Vision Camera.

<img src="imagenes/husky.webp" width="250">

### Reasons for Selection

- Incorporates an intelligent visual recognition system.

- Allows the camera to be trained using reference photographs.

- Facilitates the identification of visual patterns without developing the entire recognition system from scratch.

- Can be integrated with other electronic and computational devices.

- Provides a compact solution for incorporating computer vision into Aerofix.

### Function

The HuskyLens Smart Vision camera is responsible for visually recognizing potential cracks during aerial inspections. It was previously trained using photographs of cracks to learn the patterns it needed to identify.

The detection process begins with a command executed from the Raspberry Pi 5 terminal, activating the program responsible for communication with the camera.

During flight, the system examines surfaces and, upon identifying a potential crack, enables the image capture process to document the finding.

## 02. Image Capture

**Tool:** 8 MP Raspberry Pi 5 Camera.

<img src="imagenes/Camara de raspberry pi 5.webp" width="250">

### Reasons for Selection

- Compatible with Raspberry Pi 5.
- Captures digital photographs for surface analysis.
- Its compact size facilitates integration into the drone's structure.
- Provides a suitable solution for visually documenting findings.
- Enables direct integration of image capture with the control system.

### Function

The camera connected to the Raspberry Pi 5 captures photographs of areas where potential cracks are identified.

When the HuskyLens recognizes a learned pattern and communicates the detection to the system, the Raspberry Pi executes the image capture command.

The resulting image is stored for further processing, analysis, and classification, allowing the system to maintain a visual record of each potential instance of damage identified during the inspection.

## 03. Image Processing and Classification

**Tool:** Raspberry Pi 5.

<img src="imagenes/raspberry pi 5.jpeg" width="250">

### Reasons for Selection

- Processing capabilities to execute image analysis programs.
- Compatibility with programming and computer vision tools.
- Ability to communicate with other system components.
- Integration capabilities with external applications.
- Centralizes data processing and report generation.

### Function

The Raspberry Pi 5 receives the images captured by the system and performs the corresponding analysis process.

Based on the results obtained, it organizes the findings and generates an inspection report in which identified cracks are classified into three severity levels: mild, critical, and urgent.

This classification allows inspection results to be organized and facilitates their subsequent consultation through Aerofissure.

## 04. Aerofissure – Management and Visualization Application

Aerofissure is a complementary application developed by Skynetic's to visualize, organize, and consult the results obtained during inspections performed by Aerofix.

Its development aims to transform the data generated by the detection system into clear, accessible, and useful information for the user. Once the Raspberry Pi 5 processes the images and generates the inspection report, the results are transmitted to the application for organized consultation.

The interface allows users to visualize identified findings and understand their severity level, classified into three categories: **mild, critical, and urgent**.

Each category includes a recommendations section based on technical documentation and U.S. assessments used as references during the development of the project.

Additionally, Aerofissure incorporates a voice notification system that communicates generated alerts, allowing users to receive information about inspection results without relying exclusively on the screen.

The application is designed to facilitate the interpretation of results and support the monitoring of conditions detected in inspected structures.

In this way, Aerofissure complements Aerofix by transforming analysis results into organized and accessible information.

<table>
  <tr>
    <td><img src="imagenes/principal.jpeg" width="250"></td>
    <td><img src="imagenes/gravedad1.jpeg" width="250"></td>
    <td><img src="imagenes/gravedad.jpeg" width="250"></td>
  </tr>
  <tr>
    <td><img src="imagenes/reportes.jpeg" width="250"></td>
    <td><img src="imagenes/recomendaciones.jpeg" width="250"></td>
    <td></td>
  </tr>
</table>