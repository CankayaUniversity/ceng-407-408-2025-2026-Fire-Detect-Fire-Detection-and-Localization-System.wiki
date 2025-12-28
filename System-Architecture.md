# 4. System Architecture Document

## 4.1 Introduction

### 4.1.1 Purpose
This System Architecture Document explains the architectural design of the cloud based fire and smoke detection system described in the Software Requirements Specification (SRS). The document focuses on how the system is structured, how its main components interact with each other, and how the architecture supports both functional and non functional requirements. It is intended to guide developers during implementation and to help evaluators understand the technical decisions behind the system.

### 4.1.2 Architectural Objectives
The architecture is designed to support real-time fire detection, secure access control, low-latency alert delivery, and continuous system availability. Since the system is expected to operate in safety-critical environments, particular emphasis is placed on reliability, scalability, and security. The architecture also ensures that users with different roles interact with the system in a controlled and restricted manner.

## 4.2 Architectural Overview
The proposed system adopts a cloud-centric and layered architecture. Video data captured by IP cameras is transmitted to cloud servers where all processing and decision-making take place. Mobile applications act as clients that receive alerts and allow authorized users to interact with the system. This approach eliminates the need for specialized hardware at the camera level and enables centralized management and scalability.  
At a high level, the architecture consists of IP cameras deployed in physical zones, cloud-based processing services responsible for fire and smoke detection, application services that manage users and alerts, mobile applications used by end users, and secure data storage components for persistence and logging.

## 4.3 High-Level System Architecture
The system operates as an integrated set of distributed components. IP cameras continuously stream video using standard protocols such as RTSP and ONVIF. These streams are received by cloud servers where video frames are extracted and analyzed by an AI based fire detection module. When a potential fire or smoke event is detected, the system generates an alert and triggers the appropriate notification and verification workflow.  
The mobile application communicates with the cloud through secure APIs. All user interactions, including authentication, alert viewing, and managerial decision-making, are handled by the cloud application layer. Direct communication between mobile devices and cameras is not allowed, which helps maintain security and enforce access control rules.

## 4.4 Layered Architecture Description

### 4.4.1 IP Camera Layer
The IP camera layer represents the physical data source of the system. Cameras are installed in predefined zones such as building blocks or industrial areas and are responsible only for capturing and streaming video. No processing or storage is performed at this level. By relying on standard protocols, the system remains compatible with a wide range of commercially available cameras.  
This design decision reduces system complexity at the edge and ensures that camera failures or replacements do not require changes in the overall architecture.

### 4.4.2 Cloud AI Processing Layer
The cloud AI processing layer is the core of the system. It receives video streams from cameras and converts them into individual frames suitable for analysis. These frames are processed by a convolutional neural network trained to detect fire and smoke patterns under different environmental conditions.  
The output of the AI model is evaluated by a decision module that classifies detections as smoke, flame, or both. If a suspicious event is identified, the system immediately forwards this information to the application layer to initiate the alerting process. Hosting this functionality in the cloud allows the system to scale dynamically and meet strict latency requirements.

### 4.4.3 Application and API Layer
The application and API layer acts as the control center of the system. It manages user authentication, role-based authorization, camera and zone configuration, alert workflows, and live camera access control. All system rules defined in the SRS, such as restricting live camera access to managers during active alerts, are enforced at this layer.  
This layer also coordinates communication between the AI processing services and the mobile clients. Secure APIs are used to ensure that only authorized users can access system data and perform actions according to their assigned roles.

### 4.4.4 Mobile Application Layer
The mobile application layer provides the user interface for interacting with the system. Users log in using their personal devices in accordance with the BYOD principle. Employees and other users can view alerts related to their assigned zones, while managers are additionally allowed to verify fire suspicion alerts and make approval or rejection decisions.  
Live camera access through the mobile application is strictly limited. Only managers are granted temporary access during a fire suspicion event, and this access is revoked immediately after a decision is made. This approach ensures privacy and prevents misuse of surveillance data.

### 4.4.5 Data Storage and Logging Layer
The data storage and logging layer is responsible for maintaining persistent system data. This includes user accounts, camera configurations, alert records, managerial decisions, and system logs. Sensitive information such as passwords is stored using strong hashing techniques, and all data is logically isolated between different organizations.  
Audit logs are protected against unauthorized modification to ensure accountability. These logs support reporting, system monitoring, and post-incident analysis.

## 4.5 Alert and Decision Workflow Architecture
When the AI processing layer detects a potential fire or smoke event, a fire suspicion alert is generated and distributed to the relevant users. Managers receive the alert with the ability to access the live camera feed of the affected zone. Employees and other users are informed of the situation but are not granted any camera access.  
If the manager confirms the fire, the system escalates the alert and notifies all employees across the organization. In the case of a false alarm, notifications are limited to the affected zone and relevant external users. This workflow ensures both rapid response and controlled information dissemination.

## 4.6 Deployment Architecture
The system is deployed on cloud infrastructure using a scalable and multi-tenant model. Processing services can be replicated to handle increasing numbers of cameras and users without degrading performance. Load balancing and resource monitoring mechanisms are used to maintain continuous operation.  
This deployment approach supports the system’s 24/7 availability requirement and allows future expansion without significant architectural changes.

## 4.7 Security Architecture
Security is a fundamental aspect of the system architecture. All communication between cameras, cloud services, and mobile applications is encrypted. Access to system resources is governed by strict role-based authorization rules. Automatic session expiration is implemented to reduce the risk associated with lost or unattended mobile devices.  
Additionally, organizational data isolation ensures that users can access only information belonging to their own organization, preventing data leakage between tenants.

## 4.8 Architectural Compliance with SRS
The proposed architecture fully supports the requirements defined in the SRS. Functional requirements related to fire detection, alerting, and access control are handled through dedicated cloud services, while non-functional requirements such as low latency, scalability, and security are addressed through cloud deployment, optimized AI processing, and secure communication mechanisms.

## 4.9 Conclusion
This system architecture provides a robust and scalable foundation for a cloud-based fire and smoke detection platform. By centralizing processing in the cloud and enforcing strict access control rules, the system achieves reliable real-time detection while maintaining security and privacy. The architecture is well-suited for deployment in industrial and commercial environments and aligns closely with the requirements specified in the SRS.
