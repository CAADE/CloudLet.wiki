
# Architectural Overview

Cloudlets represent an architecture of federated cloud that have a CMP+Automation+PaaS+CloudOS bundle as described
in the [Common Cloud Core](https://github.com/CAADE/C3/wiki) architecture. The architecture targets cloud operations
managers and should be as transparent to the end user and developer as possible.

## [Users](Actors)

 * [Application Developer](Actor-ApplicationDeveloper)
 * [Stack Developer](Actor-OperationsManager)
 * [Operations Engineer](Actor-StackDeveloper)

## High level Use Cases

* [Register Cloudlet to Cloud](UseCases-Add-Cloudlet) - Register a Cloudlet to Cloud helps setup the federation of clouds.
* [Update Local Policies](UseCases-Manage-Policies) - update policies that only apply to the local cloud not the whole federation.
* [Update Federated Policies](UseCases-Manage-Policies) - update policies that propigate to all or part of the clouds in the federation
* [Use Service](UseCases-Manage-Services) - Use a service in the federation. This could use a service in the local or one of the remote clouds.
* [Register Service](UseCases-Manage-Services) - Register a service in the cloud federation.
* [Request Infrastructure](UseCase-Manage-Infrastructure) - Request Infrastructure (Compute, Storage, or network) in the cloud federation.

![Image](UseCases/UseCases.png)


## Logical Architecture

The Cloudlet Architecture contains a small set of services that establishes a federation of cloud by standardizing on a
common CMP layer from the [Common Cloud Core](https://github.com/CAADE/C3/wiki) architecture. Each Cloud will
a CloudletManager Service running that will help establish the federations between the clouds. Coordination between the
Clouds in the Federation will be handled by a set of services that give the federation connectivity.

![Image](Solution/Logical.png)

* [Cloudlet Manager](SubSystem-Cloudlet-Manager) -  Each Cloud Has a Cloudlet manager that becomes part of the Federation
* [Federated Orchestrated Cloud](SubSystem-Federated-Orchestrated-Cloud) - Federated Orchestrated to schedule service requests acrosss multiple clouds
* [Data Coordinator](SubSystem-Data-Coordinator) - Coordinates data between Clouds
* [Identity Management](SubSystem-Identity-Management) - Manages Identity across multiple clouds
* [CIT](SubSystem-CIT) - Manages Securee keys in TPMs across multiple data centers.
* [Common Cloud Core](http://github.com/Caade/C3/wiki) - Common Cloud Core including a Cloud Management Platform

## Process Architecture

![Image](Solution/Process.png)

## Deployment model

The Cloudlet architecture should be as light weight as possible and should integrate existing
infrastructure and systems with minimal impact on the current system. Existing [C3](http://github.com/Caade/C3/wiki)
installations are used to handle the heavy lifting in the system. The C3 Architecture includes
Cloud Management Platform, Automation Framework & Platform as a Service.
The Cloudlet Architecture has a CloudletManager is that placed as a connectivity layer between the C3 and the 
Federatated Connectivity. The connectivity gives all of the functionality that is needed to federate the different C3
systems together. This let's the C3 operate independently from other C3(s). Allowing for them
to operate in a disconnected or semi-connected state.

![Image](Solution/Deployment.png)

## Trusted Cloudlets
Trusted Cloudlets give the ability to set up a trusted federation of cloud and to segment that federation 
with geo fencing technology using CIT.

In this example Each cloud has a geo fenced data set that can be shared with other clouds but not all of the clouds.

![Image](Trusted-Cloudlet.png)

## Physical Architecture

The goal of the architecture is to connect multiple clouds together that are scattered across an organization.
This could be physically as well as logically. There is the concept of a base Cloud that could offer multiple
clouds and remote clouds named cloudlets.

![Image](Solution/Physical.png)

