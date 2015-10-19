# How to prepare release

Docker Hub (http://hub.docker.com) is used to distribute the releases of SemIoT Platform, the simulators and the device drivers.

1. Commit all the changes you want to release
1. Create a release through the Github interface. Set the tag name which follows [Semantic Versioning](semantic versioning) guideline, e.g. v1.0.0
1. Locally switch to the created tag
1. Build the Docker image
1. Push the image to Docker Hub with tag equal to the tag name of the release. E.g.:

```
docker push semiot/semiot-directory-service:v1.0.0
```