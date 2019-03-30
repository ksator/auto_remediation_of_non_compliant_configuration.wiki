## clone the repository
```
git clone https://github.com/ksator/auto_remediation_of_non_compliant_configuration.git
cd auto_remediation_of_non_compliant_configuration
```

## Update the variables.yml file 

The [variables.yml](https://github.com/ksator/auto_remediation_of_non_compliant_configuration/blob/master/variables.yml) file defines devices ip address, credentials, .... 
```
vi variables.yml
```
## Use the Makefile to start the setup

There is a [Makefile](https://github.com/ksator/auto_remediation_of_non_compliant_configuration/blob/master/Makefile) at the root of the repository 

Run this command to generate SaltStack files, instantiate a docker network and docker containers (Request Tracker, SaltStack master, SaltStack minion), start SaltStack services (master, minion) and daemons (one proxy for each Junos device)   
```
make up
```
Run these commands to verify 
```
docker-compose ps
docker ps
docker images
```
Run this commands to validate master <-> proxies <-> junos devices communication
```
docker exec -it master salt -G 'os_family:junos' junos.cli "show version"
```

## Configure the Junos devices 

Run this command to configure the Junos devices with the host-name and the syslog server indicated in the [variables.yml](https://github.com/ksator/auto_remediation_of_non_compliant_configuration/blob/master/variables.yml) file  

```
docker exec -it master salt -G 'os_family:junos' state.apply syslog
```
Run these command to verify
```
docker exec -it master salt -G 'os_family:junos' junos.cli "show configuration system host-name"
docker exec -it master salt -G 'os_family:junos' junos.cli "show configuration system syslog"
```

## Run the demo

## Use the Makefile to start a shell session in a container

To start a shell session in a container, run one of these commands:
```
make master-cli
```
```
make minion-cli
```

## Use the Makefile tp stop the setup

Run this command to stop docker containers, remove docker containers, remove docker network
```
make down
```
Verify
```
docker-compose ps
docker ps
docker ps -a
docker images
```

