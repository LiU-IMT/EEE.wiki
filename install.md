Installing LiU EEE

* First make sure that your system has Java and Maven installed, see http://maven.apache.org/ (You may need to modify your system path setting manually to be able to execute rhe mvn command in a simple way from any directory.)
* Get a copy of the openEHR java-libs project from https://github.com/openEHR/java-libs You can either use GIT to clone that repository to your local machine or download (and unpack) a zip-file from that page.
* Let Maven download dependences, build and install the java-libs project to your local Maven repository in your computer. This is done by simply executing "mvn install" (without quotation marks) in the directory where you cloned or unpacked the java-libs project. Wait until the maven install process has finished.