# Installation instruction

## Server (Ubuntu 16.0.4)

### Install OpenJDK
``` bash
sudo apt-get install openjdk-9-jdk (or java-8-openjdk-amd64)

# Export Java path
export PATH=$PATH:/usr/lib/jvm/java-9-openjdk-amd64/bin
export JAVA_HOME=/usr/lib/jvm/java-9-openjdk-amd64

# Edit environment in /etc/environment and /usr/environment 
(one of the above may not be needed).
JAVA_HOME="/usr/lib/jvm/java-9-openjdk-amd64"

# Also add the following to the path in environment file in ETC
/usr/lib:/usr/lib/jvm/java-9-openjdk-amd64/bin
```
### Install OpenAlpr

``` bash
# Install prerequisites
sudo apt-get install libopencv-dev libtesseract-dev git cmake build-essential libleptonica-dev
sudo apt-get install liblog4cplus-dev libcurl3-dev

# If using the daemon, install beanstalkd
sudo apt-get install beanstalkd

# Clone the latest code from GitHub
git clone https://github.com/openalpr/openalpr.git

# Setup the build directory
cd openalpr/src
mkdir build
cd build

# Remove files in /src/bindings/java

# Copy the files in /src/bindings/java from (https://github.com/sungwook-moon/openalpr/tree/2018-3-22-ChangJNIWrapperName) to the current /src/bindings/java
This will ensure copying the files that match to Android app.

# setup the compile environment
cmake -DCMAKE_INSTALL_PREFIX:PATH=/usr -DCMAKE_INSTALL_SYSCONFDIR:PATH=/etc ..

# compile the library
make

# Install the binaries/libraries to your local system (prefix is /usr)
sudo make install

# Test the library
wget http://plates.openalpr.com/h786poj.jpg -O lp.jpg
alpr lp.jpg
```

### Run Sapphire kernel server for OpenAlpr
Make sure to swap [ec2-18-188-150-201.us-east-2.compute.amazonaws.com] with the host name of the machine it is running.
``` bash
# Run OMS
java -cp gson-2.8.2.jar:sapphire-core.jar:java.rmi.jar:apache.harmony.jar:classes.jar sapphire.oms.OMSServerImpl ec2-18-188-150-201.us-east-2.compute.amazonaws.com 22346 org.openalpr.AlprSapphireStart &

# Run Sapphire kernel
java -Djava.rmi.server.useCodebaseOnly=false -Djava.security.policy=./client.policy -cp gson-2.8.2.jar:sapphire-core.jar:java.rmi.jar:apache.harmony.jar:classes.jar sapphire.kernel.server.KernelServerImpl ec2-18-188-150-201.us-east-2.compute.amazonaws.com 31111 ec2-18-188-150-201.us-east-2.compute.amazonaws.com 22346 SERVER&

# You can create a simple script to run above with sleep time of 10 seconds in between.
```
