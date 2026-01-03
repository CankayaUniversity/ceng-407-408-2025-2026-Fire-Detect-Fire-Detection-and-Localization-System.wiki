    Early fire detection is important for preventing damage to life, property, and the
environment. Fire detection systems, which often rely on local heat or smoke sensors, are
limited in coverage and scalability, making them insufficient for modern, distributed
environments such as residential areas, agricultural lands, and industrial zones. Based on
these limitations, this project proposes the development of a system that enables users to
detect fires in their own environment via cloud based fire detection and monitoring platforms
whether homes, farms, factories or forests through an intelligent, camera integrated mobile
application.

    The main objective of this project is to design and implement a system that allows
users to remotely monitor their areas via connected CCTV cameras, while fire detection is
performed automatically by a deep learning model developed from scratch. The cameras
stream video data to a cloud environment, where the footage is securely stored and
processed. A custom deep learning model, specifically trained for fire and smoke
recognition, analyzes the incoming frames in real time to identify fire incidents. Once a
potential fire is detected, the system sends a notification to the user’s mobile application,
allowing immediate awareness and response. Each user can access and monitor only their
own designated areas, ensuring both privacy and control over the viewing process.

    The scope of the project involves the full integration of data acquisition, model
training, inference, and mobile based visualization. The backend will be implemented on
cloud infrastructure such as Amazon Web Services (AWS), enabling scalable video storage,
efficient computation, and secure user data management. The deep learning component will
be the core of the system, focusing on developing a robust model capable of separate real
fire events from false alarms under various environmental conditions. Training will be
managed using an extensive dataset collected from real world fire and non fire scenes. The
mobile application will serve as the primary interface for users, displaying real time alerts,
event history, and live camera feeds

    From a hardware perspective, the system no longer relies on embedded devices such
as Raspberry Pi. Instead, it operates through network connected IP cameras that transmit
video streams directly to the cloud via secure communication protocols. This approach
eliminates the need for on site processing units, reduces maintenance costs, and enhances
scalability by allowing easy addition of new cameras. All computational tasks, including model inference, data storage, and system management, are handled centrally on cloud servers, ensuring continuous operation and efficient resource utilization.
    
    The project is developed under several practical and environmental constraints.
Network latency and bandwidth limitations are key considerations, as video data must be
transmitted continuously to the cloud. Cost efficiency will be achieved through the use of
optimized cloud resource management. Ensuring data privacy and system reliability are also
critical, as the platform handles sensitive visual information from user environments.
Furthermore, the fire detection model must maintain high accuracy under challenging
conditions such as changing light levels, weather variations, and smoke interference.

    In conclusion, this project aims to create an intelligent, scalable, and user-friendly
fire de ling remote monitoring and real-time alerts through a mobile application, the
proposed system enhances safety, promotes environmental sustainability, and provides a
modern, accessible solution for early fire detection across diverse domains.