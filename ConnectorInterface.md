# Connector Interface

The purpose of the Connector Interface is to allow Software Architecture Optimization approaches to send their data to a remote or local visualization server. It provides classes which help developers to format their data in the right way. In addition to that, it mostly hides the communication with the visualization server in executable protocols.


## Install
To use the Connector Interface in another project, it simply has to be imported as a dependency. As the Connector Interface is a java project, this approach is limited to other Java projects. However, it is up to the developer to implement another layer between his/her project (written in an arbitrary programming langugage) and a Connector project (written in Java).

These are the instructions to install the Connector Interface in another Java-based project:
1. Download the Connector Interface. Make sure to use the same version as the visualization server. Usually, this is the most recent one. The *.jar can be found in [Releases](https://github.com/SQuAT-Team/squat-vis/releases).
2. Put the downloaded file in your project's build path.
3. If you plan to use a remote connection to a visualization server, make sure that TCP Port 4242 is open.


## Usage
When using the Connector Interface you usually have to take care of two tasks: i) providing data for the visualization and ii) executing the correct protocols. The suggested approach is to first take care of the protocols and then provide the data that is required to use them.

### Protocols
The protocols in the Connector Interface all implement *IClientProtocol*. This interface extends *Callable*, which can be executed in an ow thread and can return a result. Thus, client protocols have to be provided with the necessary data in their constructor and are executed by calling the *call* method. They also require a *ServerConfiguration*, which tells the protocol to which server it should connect to. *ServerConfiguration* also provides a default configuration, which can be used in most of the cases.

The correct use of the protocols is visualized in the following diagram. Each activity (circle) is related to one particular protocol.

[[images/ActivityClientSideCommunication.png]]

* *NewProjectClientProtocol*:
First, a project has to be requested. The project contains all the information about the project settings (*CProject*), the Software Architecture Optimization tool (*CToolConfiguration*) and the goal (*CGoal*) of the optimization. This protocol returns a *ProjectConnector*, which identifies the projects in the other protocol.
The visualization server expects the Software Architecture Optimization tool to send at least one level of search as soon as it is available. Thus, the request to create a new project marks the start of the optimization process.

* *UpdateStatusClientProtocol*:
Sending status updates (*CStatus*) is an oportunity to tell the visualization server that the optimization is still running and to give the user feedback about the progress. Updating the status is optional, but strongly recommended for long durations of optimization. If the status during optimization is not updated for at least three minutes, the visualization server might assume that the optimization failed.

* *NewLevelClientProtocol*:
This protocol should be used to send the newly discovered candidates after a level of search terminated. 

* *LevelResponseClientProtocol*:
If further optimization is possible, this protocol should be used after a *NewLevelClientProtocol*. The response contains the IDs of the candidates that should be optimized in the next level. If the response is empty, then no further optimization should be performed. Note that this response is based on interaction with the user. Thus, the response should not be expected to be received quickly.

* *ProjectTerminatedClientProtocol*:
If no further optimization is possible, the visualization server should be notified. This is important to let the user know that the termination of the optimization process occured intentionally.

### Data
There are 7 important Connector Data classes. These classes contain the different kinds of data that are sent to the visualization server. It is therefore important to assure that as many information as possible are set.

* *CToolConfiguration*:
Provides options to tell the visualization server which Software Architecture Optimization tool was used and which informations it does provide. For example, a tool that can not determine the parent of a generated architecture should set the option *hasParents* to false, so the visualization server can assure that visualizations of parents are not offered to the user.

* *CProject*:
Provides general information about the project that should be created, e.g., the displayed name.

* *CGoal*:
Specifies the goal of the optimization run. Only one root goal can be provided, but it can contain subgoals. For example, the root goal could have a child for Performance, which has a child for throughput. Only the leaf-goals (throughput in the example) are expected to provide values for each architectural candidates.

* *CRange*:
The range describes the minimum and maximum (real) values that should be displayed in visualization to the user. These values should be set, if there is a natural minimum or maximum for a value, e.g., utilization can only take values between 0 and 1. In other cases, the visualization server can compute the (current) minimum and maximum values for all the candidates on its own.

* *CStatus*:
Describes the progress of the optimization process and should provide a human-readable status message. The progress value should be proportional to the real progress with regard to the execution time.

* *CLevel*:
A level contains candidates that have been discovered together during a step without user interaction in the optimization process. If the optimization process is based on an initial architecture(s), it is suggested to send the initial architecture as the first level.

* *CCandidate*:
Candidates are architectures that have been discovered during the optimization. They also have been evaluated, so that values for each leaf-goal can be provided.

## Important Notes
The protocols and the visualization server make some assumptions that you have to consider if you want to use the Connector Interface.
- The visualization server can handle multiple projects at once. A project is related to a full optimization run by a Software Architecture Optimization approach. This run is usually interrupted by user interaction and can also be continued after some time. However, the Software Architecture Optimization tool needs to store the Project Connector in order to send data to the same project.
- The Software Architecture Optimization tool needs to provide unique IDs for each candidate within a project.
- The Software Architecture Optimization tool is responsible for storing candidates from the last levels. The visualization server will only return their IDs to tell the Software Architecture Optimization tool which candidates should be analyzed in the next level.

