This page describes the ARCOR2 system architecture.

![arcor2-architecture](https://user-images.githubusercontent.com/1199396/147582107-98c9c0f5-b82f-4d0a-a575-a823a7793baf.png)

The framework is divided into a set of services (backend) and a user interface (frontend). The main service of the system is ARServer, which acts as a central point for user interfaces and mediates communication with other services. So far, only one implementation of a user interface has been developed, a tablet-based app providing full functionality ([AREditor](https://github.com/robofit/arcor2_areditor)), however, the intention is to allow the involvement of several simpler, complementary interfaces providing only some aspect of functionality, e.g. RGB LED strip indicating system status or hand tracking-based interface for controlling a robot. Therefore, the server must be able to deal with multiple connected interfaces even in single-user scenarios.

Interfaces are connected to ARServer through Websockets, which allows bidirectional communication. The ARServer holds the system state, while interfaces can manipulate it using a set of RPCs and receive notifications on changes. It is assumed, that each workplace runs its own instance of ARServer and therefore, the server maintains only one session for all users: if one user opens a project, the same project is
shown to other connected users as well. In order to support efficient and safe collaboration between users, there is a locking mechanism that prevents multiple users to manipulate the same element (e.g. control the robot).

The ARServer also serves as a proxy between Python code and AR environment, which is code-agnostic. It analyzes code of Object Types in order to extract available Actions and their parameters and creates JSON metadata, that is available to user interfaces. The code analysis takes advantage of [PEP 484](https://www.python.org/dev/peps/pep-0484/) type hints in order to extract e.g. parameter types and matching nodes of [Abstract Syntax Tree](https://docs.python.org/3/library/ast.html) (AST) in order to e.g. inspect value ranges, that are defined using assertions or check if a method (feature) is implemented.

The scene or project opened within the server could be either offline or online. In the online state, instances for all objects are created meaning that e.g. connection to a robot is made. In an online state, any action instance added to a project may be executed, which simplifies a debugging process. However, it is also possible to work offline, where just functionalities as controlling a robot are not available.

The roles of other services are:

- Project Service provides persistent storage for workplace-relevant data: scenes, projects, Object Types, models, etc.
- Scene Service, used e.g. in cases where underlying implementation is based on ROS, is responsible for the management
of collision objects.
- The [Build Service](/robofit/arcor2/tree/master/src/python/arcor2_build) creates for a given project a self-contained executable package. The logic could be defined
within the AR environment or provided in a standalone file. When generating logic from its JSON representation, it is first assembled in a form of AST and then compiled into Python code. Moreover, a set of supplementary classes e.g. simplifying work with Action Points are generated.
- [Execution Service](/robofit/arcor2/tree/master/src/python/arcor2_execution) manages execution packages created by the Build Service. The most important functionality is running the package when the service streams events regarding execution state (e.g. which action with what parameters is being executed) to ARServer. The execution can also be paused or resumed when needed.
- [Calibration Service](/robofit/arcor2/tree/master/src/python/arcor2_calibration) provides a method to perform camera pose estimation based on ArUco marker detection and a method to adjust the pose of the robot using an RGBD camera.

Project and Scene services are being developed by project partner ([Kinali](https://www.kinali.cz/en/)). This repository contains [mocks](https://github.com/robofit/arcor2/tree/master/src/python/arcor2_mocks) of these services that may be used for testing purposes.

## Integration of Devices

TODO: direct communication, OT+service, ROS example, custom scene service explained