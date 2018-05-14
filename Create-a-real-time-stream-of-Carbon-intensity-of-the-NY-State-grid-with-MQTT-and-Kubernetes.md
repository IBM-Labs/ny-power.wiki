# Short Name

Create a real time stream of Carbon intensity of the NY State grid with MQTT and Kubernetes

(suggestions on better titles recommended)

# Short Description

Learn about MQTT for streaming realtime data.

# Offering Type

Cloud

# Introduction

MQTT is a real time publish subscribe protocol that's really well suited for efficient distribution of data. Using a series of microservices we can convert existing open data about the NY state power grid into an open real time streaming service.

# Author

By Sean Dague

# Code

* https://github.com/IBM/ny-power/

# Demo

* link to demo video

# Video

* link to youtube video

# Overview

The ny-power project uses a set of microservices to consume the open data about the performance of the NY State grid, and computes an approximate carbon intensity. This computed data is served in a real time MQTT stream, making it easy to consume in other applications. It also shows how to manage a set of data processing in Kubernetes with Helm.

When the reader has completed this code pattern, they will understand how to:

* Use MQTT in applications where streaming access to data is needed
* Use Helm to deploy a Kubernetes application
* Host a non cloud native service, like MQTT, in Kubernetes
* Use Kubernetes microservices to process data in a loosely coupled way

![Architecture Diagram](https://github.com/IBM/ny-power/blob/master/web/images/arch-diagram.png)

1. The user accesses the website
2. The web browser directly accesses the MQTT service
3. The applications data pump polls NY ISO every minute looking for
   new data.
4. Data is pushed to MQTT service
5. The archiver is subscribed to the MQTT service sends all new data
   to Influx DB
6. On any new data it computes current CO<sub>2</sub> / kWh, and
   publishes both it, and the recent time series to the MQTT service.

## Included components

* IBM Cloud Container Service

## Featured technologies

* [Kubernetes](https://kubernetes.io/): container orchestration
* [Helm](https://docs.helm.sh/): application packaging and deployment
  for Kubernetes
* [MQTT](http://mqtt.org/): light weight publish / subscribe protocol
* [Mosquitto](https://mosquitto.org/): open source MQTT broker
* [Influxdb](https://www.influxdata.com/): time series database
* [Python](https://www.python.org/): main programming language used for all logic

# Blog

## Blog Title

## Blog Author

## Blog Content

# Links
* **Container Orchestration Code Patterns**: Enjoyed this Code Pattern? Check out our other [Container Orchestration Code Patterns](https://developer.ibm.com/code/technologies/container-orchestration/).
* **Kubernetes on IBM Cloud**: Deliver your apps with the combined power of [Kubernetes and Docker on IBM Cloud](https://www.ibm.com/cloud-computing/bluemix/containers)
