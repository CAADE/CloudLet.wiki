# Architectural Overview

Cloudlets represent an architecture of federated cloud that have a CMP+Automation+PaaS+CloudOS bundle as described
in the [Common Cloud Core](https://github.com/CAADE/C3/wiki) architecture. The architecture targets cloud operations
managers and should be as transparent to the end user and developer as possible.

## [Users](Actors)

 * [Application Developer](Actor-ApplicationDeveloper)
 * [Operations Manager](Actor-OperationsManager)
 * [Stack Developer](Actor-StackDeveloper)

## High level Use Cases

* [Register Cloudlet to Cloud](UseCase-Add-Cloudlet) - Register a Cloudlet to Cloud helps setup the federation of clouds.
* [Update Local Policies](UseCase-Manage-Policies) - update policies that only apply to the local cloud not the whole federation.
* [Update Federated Policies](UseCase-Manage-Policies) - update policies that propigate to all or part of the clouds in the federation
* [Use Service](UseCase-Manage-Services) - Use a service in the federation. This could use a service in the local or one of the remote clouds.
* [Register Service](UseCase-Manage-Services) - Register a service in the cloud federation.
* [Request Infrastructure](UseCase-Manage-Infrastructure) - Request Infrastructure (Compute, Storage, or network) in the cloud federation.

![Image](UseCases/UseCases.png)


## Logical Architecture


What is the smallest size of the data for a cloudlet to:
Authenticate all users in the cloud federation
All other data required to run any job or at least start a job remotely.

This should help answer the storage requirements for the Cloudlet.


Where is data impacted:
1. Data Latency?
1. Does data Gravity have a big play
1. What VMs do you want localized
1. What images are required on the Remote Clouds
1. Updates to Cloudlets.


![Image](Solution/Logical.png)

* [Cloudlet Manager](SubSystem-Cloudlet-Manager) -  Each Cloud Has a Cloudlet manager that becomes part of the Federation
* [Federated Orchestrated Cloud](SubSystem-Federated-Orchestrated-Cloud) - Federated Orchestrated to schedule service requests acrosss multiple clouds
* [Data Coordinator](SubSystem-Data-Coordinator) - Coordinates data between Clouds
* [Identity Management](SubSystem-Identity-Management) - Manages Identity across multiple clouds
* [CIT](SubSystem-CIT) - Manages Securee keys in TPMs across multiple data centers.
* [Common Cloud Core](http://github.com/Caade/C3/wiki) - Common Cloud Core including a Cloud Management Platform

## Process Architecture

![Image](Solution/Processs.png)

## Deployment model

![Image](Solution/Deployment.png)

## Physical Architecture

![Image](Solution/Physical.png)
