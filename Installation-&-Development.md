# Installation & Development

## Requirements
The visualization server is written in Java and visualizations can be viewed in a browser. Thus, it should work on most systems. However, a guarentee can only be given for systems that are comparable to the test system.

* Operating System: Windows 10 / Ubuntu 17.10
* Browser: Firefox 68.0.2 (64-Bit)
* Display: 1920x1080 Fullscreen
* \>4GB RAM for big datasets (like Cocome)

## Install

1. **Glassfish 5.0**:
    1. Download (Full Platform) from the [official site](https://javaee.github.io/glassfish/download)
    2. Extract to a directory with write access
    3. Start the server as explained in the README
2. **Configure Glassfish Server** _(Optional)_:
    1. Open the UI of the server (usually http://localhost:4848)
    2. Search for the _JVM Settings_ in the _Configurations_
    3. Increase memory from _-Xmx512m_ to _-Xmx4096m_
    4. Save & Restart the server
3. **Visualization Server**:
    1. Download WAR-file from the [release page](https://github.com/SQuAT-Team/squat-vis/releases)
    2. Open _Applications_ in server UI
    3. Deploy the downloaded file
    4. Click on _Launch_ at the application

## Usage
In order to send data do the server you can either implement the [Connector Interface](https://github.com/SQuAT-Team/squat-vis/wiki/ConnectorInterface) to use it with your own optimization tool. You can also download the test clients from the [release page](https://github.com/SQuAT-Team/squat-vis/releases) and send existing experiment data to the visualization server.

To send the experiment data, first extract the ZIP-file. Then open a console in the new directory and start the client. For example, to send the test project you can use the following command:
> java -jar TestData-TestClient.jar

## Development

The following tools are necessary for the development:
* Java Eclipse IDE for Enterprise Java Developers (2019-03 R) or compatible - [Link](https://www.eclipse.org/downloads/packages/release/2019-03/r/eclipse-ide-enterprise-java-developers)
* Eclipse GlassFish Tools - [Link](https://download.eclipse.org/glassfish-tools/1.0.0/)
* Lombok - [Link](https://projectlombok.org/)

Checkout the code from the repository. There are three projects to import: SquatVis (Maven Project), SquatVisToolConnector (Maven Project), and SquatVisClient (Java Project). After the import, you should first run Maven Install on the SquatVisClient project and then on the SquatVis project. If the project contains compile errors, solutions might be available in the next section.

## Troubleshooting
### Client receives _SocketException: Broken pipe_ when sending data to the tool
This error is usually caused by _OutOfMemoryException_ on the server. Thus, increasing the allocated memory of the JVM at the server should solve this issue.

### _Security Exception_ during deployment.
Go to the glassfish directory and clear the directory _glassfish\domains\domain1\osgi-cache_

### Build errors related to wrong Java version / Missing JDK
It might help to set the location of the jdk in the projects' pom.xml. Search for _configuration_ in _maven-compiler-plugin_ and add the JDK path, e.g.,:
> \<fork\>true\</fork\>
> \<executable\>C:\Program Files\Java\jdk1.8.0_201\bin\javac\</executable\>

### Errors in xhtml-files: _Applying operator to method binding_
This is a false positive error. Deactivate the error/warning in _Window \> Preferences \> Web \> JavaServer Faces Tools \> Validation \> Applying operator to method binding_

### Maven error _Description Resource Path Location Type Could not calculate build plan_
See https://stackoverflow.com/questions/5074063/maven-error-failure-to-transfer