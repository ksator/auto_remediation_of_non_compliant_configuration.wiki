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
## Use the Makefile 

### Start the demo

There is a [Makefile](https://github.com/ksator/auto_remediation_of_non_compliant_configuration/blob/master/Makefile) at the root of the repository 

Run this command to generate SaltStack files, instantiate a docker network and docker containers (Request Tracker, SaltStack master, SaltStack minion), start SaltStack services (master, minion) and daemons (one proxy for each Junos device)   
```
make up
```
Verify
```
```
### containers cli

To start a shell session in a container, run one of these commands:
```
$ make master-cli
```
```
$ make minion-cli
```

### Stop the demo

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

