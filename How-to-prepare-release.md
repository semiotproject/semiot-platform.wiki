Docker Hub (http://hub.docker.com) is used to distribute the releases of SemIoT Platform, the simulators and the device drivers.

## Preparing the source code

1. Commit all the changes you want to release
1. Comment out development settings in docker-compose.yml:
    1. all ports except `80` and `443` ones for the frontend should be commented out
1. Change the image names in [docker-compose.yml](https://github.com/semiotproject/semiot-platform/blob/master/docker-compose.yml) similar to this [commit](https://github.com/semiotproject/semiot-platform/commit/9ec4a74245701cfc631efa3e220d1ac0e877441a).
1. Create a release through the Github interface. Set the tag name which follows [Semantic Versioning](semantic versioning) guideline, e.g. v1.0.0. It's recommended to use the number from [.version](https://github.com/semiotproject/semiot-platform/blob/master/.version) file and append `v` letter at the beginning.

## Preparing the Docker images

### Locally

If you want to build the images on your local machine, then you should do the following steps:

1. Locally switch to the created tag
1. Build the Docker image
1. Push the image to Docker Hub with tag equal to the tag name of the release. E.g.:
    ```
    docker push semiot/semiot-directory-service:v1.0.0
    ```

### With Jenkins CI server

If you want to use the CI server, then do the following steps for each job which produces a required image:

1. go to an appropriate job page,
1. Press "Build with Parameters" and set "Release" parameter and set the tag name from Github to "TAG_NAME".

## Post release steps

1. Revert back the changes made in [docker-compose.yml](https://github.com/semiotproject/semiot-platform/blob/master/docker-compose.yml) file. As it was done in this [commit](https://github.com/semiotproject/semiot-platform/commit/00cd671726515aae637b68bed156e29443b25587).
1. Increment the version number in [.version](https://github.com/semiotproject/semiot-platform/blob/master/.version) file.