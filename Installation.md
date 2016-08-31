First of all, you need to install Docker and Docker Compose, if you didn't do it yet. Read [instructions](https://docs.docker.com/compose/install/).

Then you're ready to pull the images from Docker Hub (it takes several minutes):

```
sudo docker-compose pull
```
If you want to change the default configuration, then you should add `config.properties` file at `/semiot-platform` folder. The default configuration is the following (all the properties are optional):
```
semiot.platform.domain=https://localhost
services.wamp.login=FDSsadsrS
services.wamp.password=fds343cdsb2
services.triplestore.url=http://triplestore:3030/blazegraph/sparql
```
Start up the containers:

```
sudo docker-compose up -d
```

If you want to see the logs of the containers then run:
```
sudo docker-compose logs
```

#### For developers

##### Linux
Run next command from project root:
```
./bin.sh clean-deploy
```