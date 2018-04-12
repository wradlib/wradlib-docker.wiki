# wradlib-docker

This repo consists of five feature branches:

* base
  + miniconda install
  + based on `centos7`
* min
  + conda wradlib environment 
  + based on `base`
* notebook
  + added notebook to conda environment 
  + based on `min`
* full
  + added missing wradlib build dependencies 
  + based on `notebook`
* training
  + added scientific python packages 
  + based on `full`

These branches contain dockerfiles which are build on [docker hub](https://hub.docker.com/r/wradlib/wradlib-docker/tags/).

