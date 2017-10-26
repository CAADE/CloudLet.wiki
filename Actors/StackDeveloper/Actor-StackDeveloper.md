# Stack Developer
The Stack Developer is responsible for developing Application Stacks and Service Templates
This includes developing the configurations of services and applications for multiple environments and clouds.

This is the same Stack Developer in the [C3 Architecture](https://github.com/CAADE/C3/wiki).
Click here for the [Stack Developer Specification](https://github.com/CAADE/C3/wiki/Actor-StackDeveloper).

## Use Cases

* [Manage Services](UseCase-ManageServices)
* [Use Service](UseCase-UseService)

![Image](Actors/StackDeveloper/UseCases.png)

## Activities

All activities by the stack developer are proxies to the C3 Architecture.
The Stack Developer is not a primary user of the Cloudlet. It is basically a passthru
layer that allows the connection and then propigation of services and stacks to all of the 
Clouds in the cloudlet.

![Image](Actors/StackDeveloper/Activity.png)

## Workflow

As the stack developer makes changes to services and application stacks those changes are propagated to
remote cloudlets or to a centralized repository that all remote cloudlets can access.

![Image](Actors/StackDeveloper/Workflow.png)

## User Interface

TBD

## Command Line Interface

TBD
