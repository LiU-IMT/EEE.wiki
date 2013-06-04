# Installing LiU EEE

**DOCUMENT UNDER CONSTRUCTION... Installation using the present version of instructions might be possible for experienced hackers...**

* First make sure that your system has Java and Maven installed, see http://maven.apache.org/ (You may need to modify your system path setting manually to be able to execute the mvn command in a simple way from any directory.)

LiU EEE depends on the openEHR java-libs, but right now (when this is written) there is now place for Maven to download pre-built jars from, thus we build the java-libs from source:
* Get a copy of the openEHR java-libs project from https://github.com/openEHR/java-libs You can either use GIT to clone that repository to your local machine or download (and unpack) a zip-file from that page.
* Let Maven automatically download dependences from the internet, build and install the java-libs project to your local Maven repository in your computer. This is done by simply executing "mvn install" (without quotation marks) in the directory where you cloned or unpacked the java-libs project. Wait until the maven install process has finished. 
* Get a copy of LiU EEE (via GIT or ZIP) from https://github.com/LiU-IMT/EEE/ if you have not already done that.
* Let Maven download dependences, and build and test the EEE project to your local Maven repository in your computer. This is done by simply executing "mvn test" (without quotation marks) in the directory where you cloned or unpacked the java-libs project. Wait until the maven process has finished.
 