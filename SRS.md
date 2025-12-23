# **3\. Software Requirements Specification**

## **3.1 Introduction**

### **3.1.1 Purpose**

The purpose of this Software Requirements Specification (SRS) document is to define the functional and non-functional requirements of a cloud-based fire and smoke detection and alerting system that operates on existing IP camera infrastructures. This document serves as a reference for system developers, project stakeholders, instructors, and evaluators by clearly describing system behavior, constraints, performance expectations, and user interactions.

The SRS provides a structured description of system functionalities, access control rules, alert workflows, performance criteria, and security requirements to ensure a reliable and safe fire detection solution.

### **3.1.2 Scope**

The system described in this document is an AI-assisted fire and smoke detection platform designed to analyze live video streams from IP cameras deployed in buildings, industrial facilities, and designated zones. The system automatically detects potential fire incidents, generates alerts, and supports human-in-the-loop verification through managerial approval.

Key features within the scope of the system include:

- User and role-based access management  

- IP camera and zone management  

- Real-time fire and smoke detection  

- Alert generation and notification workflows  

- Controlled live camera access during incidents  

- Event logging and reporting  

- Mobile application support using BYOD principles  

The system does not perform physical fire suppression, firefighting actions, or emergency dispatch operations. It functions solely as a detection, alerting, and decision-support system.

### **3.1.3 Definitions, Acronyms, and Abbreviations**

| **Term** | **Description** |
| --- | --- |
| CCTV | Closed-Circuit Television |
| IP Camera | Network-enabled video camera |
| RTSP | Real-Time Streaming Protocol |
| ONVIF | Open Network Video Interface Forum standard |
| CNN | Convolutional Neural Network |
| FR  | Functional Requirement |
| NFR | Non-Functional Requirement |
| BYOD | Bring Your Own Device |
| Cloud Server | Centralized remote computing infrastructure |

### **3.1.4 References**

- IEEE Std 29148-2018 - Systems and Software Engineering - Life Cycle Processes - Requirements Engineering  

- Fire and Smoke Detection Using Deep Learning Techniques (academic literature)  

- OpenCV, PyTorch / TensorFlow documentation  

- ONVIF and RTSP protocol specifications

## **3.2 Overall Description**

### **3.2.1 Product Perspective**

The proposed system is a new, standalone software solution designed to integrate with existing CCTV and IP camera infrastructures. It operates as a cloud-based service that receives video streams from cameras, performs real-time analysis, and distributes alerts to users through a mobile application.

The system architecture includes:

- IP cameras deployed in zones  

- Cloud-based AI processing servers  

- Mobile applications for users  

- Secure communication channels between components  

A system context diagram will be provided to illustrate the interaction between users, cameras, cloud services, and external systems.

### **3.2.2 Product Functions**

At a high level, the system provides the following functions:

- Secure user authentication and role-based authorization  

- Management of cameras and operational zones  

- Continuous analysis of camera streams for fire and smoke detection  

- Generation and distribution of fire suspicion and confirmed fire alerts  

- Controlled live camera access during incident verification
- Logging of system events and generation of reports  

### **3.2.3 User Classes and Characteristics**

The system defines four user roles:

- **Admin**: Technical user responsible for system configuration, user management, camera setup, and system monitoring.  

- **Manager**: Decision-making authority responsible for verifying fire alerts and approving or rejecting incidents.  

- **Employee**: Non-technical users who receive alerts related to their assigned zones.  

- **Other**: External or emergency response users who receive alert notifications but have no system configuration privileges.  

Each role has strictly defined permissions to ensure security, privacy, and operational correctness.

### **3.2.4 Operating Environment**

The system operates in the following environment:

- Cloud-based servers for video processing and data storage  

- IP cameras supporting RTSP/ONVIF protocols  

- Mobile devices (Android and iOS) owned by users (BYOD)  

- Internet connectivity for real-time communication  

### **3.2.5 Design and Implementation Constraints**

- The system must be compatible with commonly used IP camera standards.  

- Real-time processing constraints require low-latency data transmission.  

- Mobile access must support personal devices without compromising security.  

- Organizational data must remain isolated across tenants.  

### **3.2.6 Assumptions and Dependencies**

- IP cameras are operational and properly configured.  

- Internet connectivity is available for cameras and mobile devices.  

- Managers are reachable to make timely approval decisions.  

- Cloud infrastructure resources scale according to system load.

# **3.3 Functional Requirements**

**Context Diagram**


<img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/a014feec-b841-4631-af1e-ec85a59b6a82" />

**Admin Use case**


<img width="600" height="800" alt="image" src="https://github.com/user-attachments/assets/1b932298-d9fa-4856-bab3-a5615bfdbd5b" />

**Manager useCase**


<img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/0a8352fe-6201-40d3-bbf4-41d6b98f7d6a" />

**Employee and Fire Unit Use Case**


<img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/b83e9120-89d2-4895-a189-7e10924898ab" />

### **3.3.1 User & Access Management**

**FR-01 (Admin Only)** - The Admin shall create user accounts and enable users to log in to the system securely. **FR-02** - The Admin shall assign a role to each user from the following roles:

- Admin  

- Manager  

- Employee  

- Other

**FR-03 (Admin Only)** - The Admin shall reset user passwords when required..  
**FR-04 (Admin Only)** - The Admin shall control user access by assigning permissions based on user roles.  
**FR-05 (Admin Only)** - The Admin shall ensure that users can access only the data belonging to their own organization.

### **3.3.2 Camera & Zone Management**

**FR-06 (Admin Only)** - Admin shall add, edit, and remove IP cameras.  
**FR-07 (Admin Only)** - Admin shall define operational zones (e.g., A Block, B Block).  
**FR-08 (Admin Only)** - Cameras shall be assigned to zones by the Admin.

### **3.3.3 Fire & Smoke Detection**

**FR-10** - The system shall automatically analyze incoming camera images for fire and smoke detection.  
**FR-11** - The system shall classify detections as: Smoke Flame Smoke & Flame

### **3.3.4 Alerting & Notification**

**FR-12** - When the system detects a possible fire event in a zone (e.g., A Block), it shall generate a **Fire Suspicion Alert** and send it to:

- The **Manager** (with approval authority),
- The **Employees of the related zone** (e.g., A Block workers),
- The **Other users / Fire Response Unit**.

**FR-13** - The system shall allow the **Manager** to:

- Approve the fire alert as **Confirmed Fire**, or
- Reject the alert as **False Alarm**.

**FR-14** - If the Manager confirms the fire:

- The system shall send a **fire alert notification to all employees across the entire company**.

**FR-15** - If the Manager marks the alert as **False Alarm**:

- The system shall send a **false alarm notification only to**:
  - The related zone (e.g., A Block employees),
  - The **Other / Fire Response Unit**.
- No company-wide alert shall be sent.

### **3.3.5 Live Camera Access**

**FR-16** - When there is no active fire alert:

- **Only the Admin** shall be always allowed to access **live cameras** for:
  - Camera testing,
  - System check purposes.
- Manager, Employee, and Other users shall NOT have live camera access during no active alarm.

**FR-17** - When a **Fire Suspicion Alert** is generated:

- **Only the Manager** shall be able to:
  - Access the **live camera** of the related zone,
  - Visually verify the incident,
  - Approve or reject the alert.

**After Decision**

- If **Confirmed Fire**:
  - Every employee of the building receives notification.
  - **NO live camera access is given to Employees or Other users.**

- If **False Alarm**:
  - Only the **related zone employees and Other users** receive false alarm info.
  - **Live camera access remains restricted.**

**FR-18** - Employees and Other users shall **never** access live camera streams under any condition.

### **3.3.6 Mobile Application Functions**

**FR-19** -Only the **Manager** shall be allowed to confirm or reject fire alerts.

**FR-20** - Users shall view alert lists relevant to their assigned zone and role.

**FR-21 (BYOD)** - Users shall log in from their **own personal mobile devices**.

### **3.3.7 Logging & Reporting**

**FR-22** - The system shall log all major system events.  
**FR-23** - Admin and Manager shall access system reports.

# **3.4 Non-Functional Requirements**

NFR-01 - Secure Communication  
All data transmitted between IP cameras, cloud servers, and mobile applications shall be encrypted to prevent unauthorized access and data interception.

NFR-02 - Organizational Data Isolation  
The system shall ensure strict data isolation between different organizations so that users can only access camera streams, alerts, and reports belonging to their own organization.

NFR-03 - Automatic Session Expiration  
User sessions shall automatically expire after a period of inactivity in order to reduce the risk of unauthorized access, especially on personal mobile devices.

NFR-04 - Continuous System Availability  
The system shall operate continuously (24/7) to provide uninterrupted fire monitoring and alerting services, except during scheduled maintenance periods.

NFR-05 - Low Latency Alert Delivery  
Fire suspicion and confirmed fire alerts shall be delivered to users with minimal delay to support rapid decision making and emergency response.

NFR-06 - Usability for Non-Technical Users  
The mobile application shall be easy to understand and use by non technical users such as factory workers and emergency response personnel.

NFR-07 - Scalability of Cameras and Users  
The system shall support the addition of new IP cameras, zones, and users without requiring major changes to the system architecture.

NFR-08 - Clear Emergency Communication  
Alert messages displayed in the mobile application shall be clear, concise, and easy to understand under emergency conditions.

**NFR-09 - Data Storage Security** Sensitive user data, particularly passwords and personal information, shall be stored in the database using strong hashing or encryption methods to prevent exposure in case of a data breach.

**NFR-10 - Audit Log Integrity** All system logs regarding alerts, user decisions (confirm/reject), and access history shall be stored securely and protected against unauthorized modification to ensure accountability.

**NFR-11 - Detection Accuracy** The fire detection algorithm shall be optimized to distinguish actual fire/smoke from similar visual elements (e.g., strong lights, steam) to minimize the rate of false alarms.

**NFR-12 - Fire Detection Latency** The system shall detect fire or smoke events from incoming camera frames and produce a detection result within **≤ 2 seconds** after the frame is received by the cloud server.

**NFR-13 - Alert Delivery Latency** Fire suspicion alerts shall be delivered to the relevant users' mobile applications within **≤ 3 seconds** after the detection decision is made.

### **NFR-14 - Manager Decision Response Time**

After a Fire Suspicion Alert is generated, the system shall allow the Manager to access the live camera stream and submit an approve/reject decision with a system response time of **≤ 1 second** per action.

### **NFR-15 - System Throughput**

The system shall support simultaneous processing of video streams from at least **N cameras** without degradation in detection latency beyond defined limits.

### **NFR-16 - Detection Accuracy**

The fire detection algorithm shall achieve at least:

- **≥ 90% precision**,  

- **≥ 88% recall**,  

- ≤ 5% false alarm rate  
    under standard lighting and environmental conditions.