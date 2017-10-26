# Operations Manager
The Operation Manager is responsible for managing the operations of the system.
This includes the creation and management of environments, users, and connectivity to the Clouds.

This is the same Operations Manager as defined in the [CAADE Architecture](https://github.com/CAADE/C3/wiki)
Click here to see the base [Operation Manager Specification](https://github.com/CAADE/C3/wikin/Actor-OperationsManager)

## Use Cases

* [Add Cloudlet](UseCase-ManageCloudlet) - Add a Cloudlet to the Federation
* [Manage Cloudlet](UseCase-ManageCloudlet) - Manage Cloudlets in the federation
* [Manage Infrastrcture](UseCase-ManageInfrastructure) - Manage both local and global federated infrastructure
* [Manage Policies](UseCase-ManagePolicies) - Manage both local and global federated policies

![Image](Actors/OperationsManager/UseCases.png)

## Activities

The Operations Manager focuses on the management of the cloudlet federation and the establishment
of the federation through adding cloudlets to the federation, adding policies to the federation,
managing infrastructure and managing the cloudlets.

![Image](Actors/OperationsManager/Activity.png)

## Workflow

Before the Cloudlet can be used the Cloudlet service needs to be installed for the C3 instance.
Once it has been installed the cloudlet is registered with other cloudlets to form the federation.
Once the federation has been formed the Operations Managaer can perform day to day operations,
such as managing infrastructure and policies.

![Image](Actors/OperationsManager/Workflow.png)

## User Interface

TBD

## Command Line Interface

TBD
