# Architectural Overview

_Description_

## [Users](Actors)

 * [Application Developer](Actor-ApplicationDeveloper)
 * [Operations Manager](Actor-OperationsManager)
 * [Stack Developer](Actor-StackDeveloper)

## High level Use Cases

* _UseCases_
## High level Use Cases

* [Register Cloudlet to Cloud](UseCases-Add-Cloudlet) - Register a Cloudlet to Cloud helps setup the federation of clouds.
* [Update Local Policies](UseCases-Manage-Policies) - update policies that only apply to the local cloud not the whole federation.
* [Update Federated Policies](UseCases-Manage-Policies) - update policies that propigate to all or part of the clouds in the federation
* [Use Service](UseCases-Manage-Services) - Use a service in the federation. This could use a service in the local or one of the remote clouds.
* [Register Service](UseCases-Manage-Services) - Register a service in the cloud federation.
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

_Systems_

## Process Architecture

![Image](Solution/Processs.png)

## Deployment model

_Description_

![Image](Solution/Deployment.png)

## Physical Architecture

_Description_

![Image](Solution/Physical.png)

_Systems_

