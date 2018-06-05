# Dockerfiles

The Dockerfiles in the repository will be used by Origami to provide the user with some predefined set of dependencies in the form of Dockerfile configuration. Now each time a user gets to register a  demo on the Origami website he will be provided to choose from a bunch of configuration which will include 
* Operating System (Ubuntu 14.04, Ubuntu 16.04, Debian:jessie etc.)
* Python version (Python 2.6, Python 3.5, Python 3.6 etc.)
* Cuda version (Cuda 8.0, Cuda 9.0 etc)

On the basis of his requirements, the user will be provided with a Dockerfile.
This dockerfile will be retrieved from this repository. 

All the Dockerfiles will be published to docker hub so that anyone can use it as a base image and add his own dependencies above it.

## Convention for storing Dockerfiles on Github

The convention to store the repository on Github will be in the form of a directory structure with the following hierarchy

**{OS}/{Python_Version}/{Cuda_Version}/Dockerfile**

_For eg._ ubuntu14.04/python3/cuda8.0/Dockerfile

## Convention for Docker Hub

For the docker hub we will have this directory structure as a tag which will be truncated so as the limit the tag length.
**origami/base:{tag}**

**tag** will be of the form : _{OS}-{python_version}-{cuda_version}_

All these prefixes will be truncated, so we can provide more option to the user in the future.

_For eg._ ub14.04-py3.5-cu8.0

All this will be done mostly on the lines of https://hub.docker.com/r/nvidia/cuda/