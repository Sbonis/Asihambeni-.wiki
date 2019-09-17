### **1. Architectural Representation**

This document presents the architecture as a series of views; Logical view - Class diagram, Process view - Activity diagram, Development view - Component view and Physical view - Deployment view . These are views on an underlying Unified Modeling Language (UML) model.

Before, jumping into the Views, Audience refers to people who will be dealing with the particular view at that time and Area explains what each view achieves.

### **1.1 Logical View**

* Audience: Drivers, Riders.
* Area: Functional requirements, system layers, describes the design of object model. This is the end user view of the system.

### **1.2 Process View**

* Audience: Developers, Integrators.
* Area: Non-functional requirements, describes the design’s concurrency and synchronization aspects. 

### **1.3 Development View**

* Audience: Developers, Testers.
* Area: Software components, describes the modules and subsystem divisions of the system.

### **1.4 Physical View**

* Audience: System engineers, Deployment managers.
* Area: Persistence- describes architecturally significant persistent elements in the data model. Describes the mapping of the software onto the hardware and shows the system’s distributed aspects.

### **2. Architectural Goals and Constraints**

There are some key requirements and system constraints that have a significant bearing on the architecture. They are:

### **2.1 Server side**

Web Data Labeling project will be hosted on a web server. Since this is a web based application, the underlying client OS can be any computer or mobile operating system (Linux, MAC, Windows and Android). Django as a framework, provides the central database server and all communication with client has to comply with public TCP/IP communication protocol standards.

### **2.2 Client side**

Users will be able to access Web data Labeling only online. Initially, this will be hosted as a standalone application but may later be integrated with other university systems. Clients/users are expected to use a modern web browser such as Mozilla Firefox 10, Internet Explorer 9, Google Chrome, or Safari to get full user experience.

### **2.3 Persistence**

All the data will be saved in the central server.

### **2.4 Reliability/Availability**

The system will be subjected to several continuous testing (unit testing, integration testing, system testing) before being deployed to make sure that the system is reliable. These tests will be implemented at every phase of development. The SQLite server can respond to many clients at the same time while maintaining data integrity.

### **2.5 Performance**

The system performance depends on available hardware, network and internet connection capabilities. Tasks like labeling  may take comparatively high time. Therefore, actual performance can only be determined after the system is deployed and tested.

### **2.6 Development tools**
The project incorporates many development tools.

* Programming: Android Studio.
* Database: Firebase.
* Diagrams: draw.io
* Schedule: taiga.io


### Component Diagram

![](https://github.com/Sbonis/Asihambeni-/blob/master/Diagrams/Component%20Diagram.png)

### Deployment Diagram

![](https://github.com/Sbonis/Asihambeni-/blob/master/Diagrams/Deployment%20Diagram.png)