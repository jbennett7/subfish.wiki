# Subfish

Subfish is a Infrastructure as code package for AWS services using [botocore](https://github.com/boto/botocore) from the [boto project](https://github.com/boto). The purpose is to generate a simple means of developing reusable environments with minimal effort.

By minimal effort I mean with minimum configuration effort. In fact the project can create an entire VPC environment complete with public and private subnets, public and private route tables, and internet and nat gateways without even specifying one parameter.

The benefits of this method is that the environment can repeatable and predictable be regenerated. The trade offs for this is that there is limited control over the configuration of each of the resources. For instance, although you can specify the cidr block for the VPC (although you don't have to), you cannot specify the cidr blocks for the subnets. In time there may (or may not) be a way to configure the size of the subnets.

## Design decisions

### Subnets
The subnets are associated to an affinity group. An affinity group associates resources together for management. The subnet is automatically assigned to an empty 24 prefix of the VPC's cidr space. The subnet is also assigned to the availability zone that has the least number of subnets associated with the affinity group.

There are three strategies that could be selected from when architecting the VPC environment:
1. __Public only subnets__: All resources in all subnets are accessible from the internet as well as all resources inside the subnets can access the public internet.
2. __Private only subnets__: All resources exist inside subnets that have no access to, or access from, the public internet.
3. __Public / Private subnets__: A public `demarc` set of subnets are set up for resources that are publicly accessible from the internet, while resources in the private subnets can only be indirectly accessed from the internet through resources inside the public `demarc` subnets. There is an option to create a nat gateway so that resources in the private subnets can access the public internet (to access updates and other resources for example).

## Route Tables
Route tables and routes are not directly created, but are handled for you behind the scenes. What happens is that each affinity group of subnets is assigned a route table (the initial route table that has the `Main` association is not used), whenever a gateway is created a route to that gateway could be assigned to that route table depending on different factors:
* If an internet gateway is created, the affinity group it is assigned to is designated as public and all resources, including subnets are configured to access the public internet through the internet gateway, via a default route.
* If a nat gateway is created, two affinity groups are associated with it. One the public affinity group (which will no longer be necessary since there can only be one public affinity group, but still there for now), and the affinity group that will be assigned a default route in order to allow the resources of that affinity group to access the public internet.

## Compute resources
This part is still in flux, but the theory is that there will be a directory that is utilized to hold launch templates that will define the services that will be implemented inside the VPC. For now all resources are instances, but EKS will be in the future as well as EMR and other services in time.