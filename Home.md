# Architectural Overview

Cloudlets represent an architecture of federated cloud that have a CMP+Automation+PaaS+CloudOS bundle as described
in the [CAADE](https://github.com/CAADE/Caade/blob/master/design/README.md) architecture. The architecture targets cloud operations
managers and should be as transparent to the end user and developer as possible.

## [Users](Actors)

 * [Application Developer](Actor-ApplicationDeveloper)
 * [Stack Developer](Actor-OperationsManager)
 * [Operations Engineer](Actor-StackDeveloper)

## High level Use Cases

* [Register Cloudlet to Cloud](Scenarios/Add Cloudlet/README.md) - Register a Cloudlet to Cloud helps setup the federation of clouds.
* [Update Local Policies](Scenarios/Update%20Local%20Policies/README.md) - update policies that only apply to the local cloud not the whole federation.
* [Update Federated Policies](Scenarios/Update%20Federated%20Policies/README.md) - update policies that propigate to all or part of the clouds in the federation
* [Use Service](Scenarios/Use%20Service/README.md) - Use a service in the federation. This could use a service in the local or one of the remote clouds.
* [Register Service](Scenarios/Register%20Service/README.md) - Register a service in the cloud federation.
* [Request Infrastructure](Scenarios/Request%20Infrastructure/README.md) - Request Infrastructure (Compute, Storage, or network) in the cloud federation.

![Image](UseCases/UseCases.png)


## Logical Architecture

The Cloudlet Architecture contains a small set of services that establishes a federation of cloud by standardizing on a
common CMP layer from the [CAADE](https://github.com/CAADE/Caade/blob/master/design/README.md) architecture. Each Cloud will
a CloudletManager Service running that will help establish the federations between the clouds. Coordination between the
Clouds in the Federation will be handled by a set of services that give the federation connectivity.

![Image](Systems/System Architecture.png)

* [Cloudlet Manager](SubSystem-Cloudlet%20Manager) -  Each Cloud Has a Cloudlet manager that becomes part of the Federation
* [Federated Orchestrated Cloud](SubSystem-Federated%20Orchestrated%20Cloud) - Federated Orchestrated to schedule service requests acrosss multiple clouds
* [Data Coordinator](SubSystem-Data%20Coordinator) - Coordinates data between Clouds
* [Identity Management](SubSystem-Identity%20Management) - Manages Identity across multiple clouds
* [CIT](SubSystem-CIT) - Manages Securee keys in TPMs across multiple data centers.
* [CMP](SubSystem-CMP) - Cloud Management Platform

## Process Architecture

![Image](./Solution/Processs.png)

## Deployment model

The goal of the architecture is to connect multiple clouds together that are scattered across an organization.
This could be physically as well as logically. There is the concept of a base Cloud that could offer multiple
clouds and remote clouds named cloudlets.

![Image](HighLevelComponent.png)


## Trusted Cloudlets

Trusted Cloudlets give the ability to set up a trusted federation of cloud and to segment that federation 
with geo fencing technology using CIT.

In this example Each cloud has a geo fenced data set that can be shared with other clouds but not all of the clouds.

![Image](Trusted%20Cloudlet.png)

## Physical Architecture

_Description_

![Image](./Solution/Physical.png)

_Systems_

