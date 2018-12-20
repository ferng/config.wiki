# Maven
Most common build tool for Java now days, luckily they're ditching XML now so it might be less clonky.

## Configure environment
* Path
```
M2_HOME = <maven dir>
M2 = %M2_HOME%\bin
add %M2% to path
```

* Maven
```xml
vi ../../bin/apache-maven-3.2.1/conf/settings.xml
  <localRepository>C:/Users/Fernando/Documents/.m2/repository</localRepository>
```

* Eclipse
  * preferences > maven > user settings > C:\Users\Fernando\Documents\bin\apache-maven-3.2.1\conf\settings.xml
  * project properties > build path > deselect : allow output folders for source folders

## New project: a war
```bash
mvn archetype:generate -DgroupId=com.thecrunchycorner.pricebox -DartifactId=pricebox -DarchetypeArtifactId=maven-archetype-webapp -DinteractiveMode=false
```

## Info
```bash
# show dependency tree
mvn dependency:tree
```

## push up to nexus
```bash
# configure maven
vi ../../bin/apache-maven-3.2.1/conf/settings.xml
    <servers>
        <server>
            <id>nexus</id>
            <username>user</username>
            <password>pw</password>
        </server>
    </servers>

#then push up
mvn deploy:deploy-file -Durl=http://repository/content/repositories/releases -DrepositoryId=nexus -DgroupId=crunchy -DartifactId=artifact -Dversion=2.0.0-RC1 -Dpackaging=war -Dfile=web/target/web.war

mvn deploy:deploy-file -Durl=http://repository/content/repositories/releases -DrepositoryId=nexus -DgroupId=crunchy -DartifactId=artifact -Dversion=2.0.0-RC1 -DpomFile=pom.xml -Dfile=tt-web/pom.xml

```

## Goals
```bash
#test a package
mvn test -Dtest=com.thecrunchycorner.lmax.msgstore.*

#run a single test
mvn test -Dtest=com.thecrunchycorner.lmax.msgstore.BufferPutWrappingTest

#don't run tests
mvn install -DskipTests

#don't even compile them!!
mvn install -Dmaven.test.skip=true

#validate the project is correct and all necessary information is available
mvn validate

#compile tests
mvn test-compile

#compile everything and run tests
mvn compile

#create jar
mvn package

#install jar in my local repository
mvn install

#create site
mvn site

#remove target directory and build data
mvn clean

#process and deploy the package if necessary into an environment where integration tests can be run
mvn integration-test

#run any checks to verify the package is valid and meets quality criteria
mvn verify
```

# Ant
Build tool, specially if you want to avoid maven's endless dependencies, more like what maven is begining to be like, more scripty if you know what I mean.

## Installing
* Go to: http://ant.apache.org/bindownload.cgi
* Download: apache-ant-1.9.2-bin.tar.gz
```bash
cd ~/Downloads
tar -zxvf apache-ant-1.9.2-bin.tar.gz
mv apache-ant-1.9.2 ~/bin

#unix environment variables:
vi ~/.profile
PATH=/home/fern/bin/apache-ant-1.9.2/bin:$PATH
export PATH
ANT_HOME=/home/fern/bin/apache-ant-1.9.2
export ANT_HOME

#windows environment variables:
ANT_HOME=C:\Users\gonzalezf\Documents\admin\apache-ant-1.8.2
PATH=C:\Documents\admin\apache-ant-1.8.2\bin
```

## Ant tasks
```bash
#run build.xml in current directory
ant

#run a specific .xml file
ant -f moniDb.xml

#run a specific task
ant -f moniDB.xml doWhat
```

# Jenkins
Yet another build tool, you can never have too many.

## Configuration
* Plugins
  * Extended choice
  * Extensible choice
  * Credentials
  * Git
  * Deploy to container
  * Promoted builds
* Configuration
  * JDK path
  * Git path
  * Maven configuration
    * Default settings prov: point to conf settings.xml
    * Maven path
    * Maven project: ```-Xms256m -Xmx512m -Dmaven.repo.local=<local repo>```

## clean up local repository (jenkins/nexus issues)
```bash
mvn dependency:purge-local-repository
```



# Vagrant and Docker
## Vagrant
* Install Vagrant environment:
  * install virtual box: https://www.virtualbox.org/wiki/Downloads (Windows only)
  * install install-vagrant-on-windows-7: http://www.vagrantup.com/downloads.html (Windows only)

* Configure a new vagrant instance:
```bash
cmd
mkdir vagrant
cd vagrant
vagrant init ubuntu/trusty64
vagrant box add ubuntu/trusty64
vagrant up
vagrant destroy
vagrant up
```
* putty to localhost 2222 using vagrant/vagrant

## Docker
### Installation
* install vagrant if necessary
* install git: http://git-scm.com/downloads (Windows only)
* install docker: git clone https://github.com/dotcloud/docker.git
```bash
sudo apt-get update
sudo apt-key adv --keyserver hkp://p80.pool.sks-keyservers.net:80 --recv-keys 58118E89F3A912897C070ADBF76221572C52609D
sudo vim /etc/apt/sources.list.d/docker.list
deb https://apt.dockerproject.org/repo ubuntu-trusty main
sudo apt-get update
sudo apt-get install docker-engine
mkdir docker
cd docker

#new image
sudo docker pull ubuntu
```

### Docker usage
```bash
# docker commands
sudo docker images		#list images
sudo docker ps			#list containers

# start docker daemon
sudo docker daemon -H tcp://0.0.0.0:2376
sudo docker run -i -t ubuntu /bin/bash #log into docker

# add tomcat
sudo docker pull tomcat
sudo docker run -it --rm -p 8888:8080 tomcat:8.0
```

```bash
#copy / create Dockerfile and run the command:
sudo docker build -t sporting/rabbitmq .
#to create the container we will use from now on as our test instance of rabbitmq.
```

* set up portforward:  vm(vagrant):5672 -> host_running_tests:5672
* set up portforward:  vm(vagrant):15672 -> host_running_tests:15672
* bring up the VM: vagrant up (windows only)
* then manage docker:

```bash
#bring up docker
docker run -d -p 15672:15672 -p 5672:5672 fern/crunchy
  
#run your tests, then shutdown docker
docker stop `docker ps -a|grep "fern/crunchy"|cut -b 1-12`
```

# Java Doc
  * Create documentation
```bash
javadoc -d doc com.thecrunchycorner.sdk
```