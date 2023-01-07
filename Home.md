## Introduction
* Kubernetes is an orchestration tool for managing Containerized applications.
* It's open-source and built by Google.
* It can manage, on-premise, cloud, and hybrid servers for deployment.
* Because of Microservices, containerization usage has increased.

## Features:
* High Availability or no downtime
* Scalability or high performance
* Disaster recovery - back and restore

## Master Server 
* It hosts the 
* API Server 
* Controller Manager
* Scheduler
* etcd = Kubernetes backing store.
* Virtual Network with which nodes communicate: Worker nodes are a higher workload, much bigger, and more resources.

` We should have a backup node for the Master in the production. As its critical node, that manages other nodes. `

## Worker Node:
The containers are actually deployed on these nodes and are managed by the Master server.

## Kubernetes components:

### Pod
* Its abstraction over Container, where actually the containers are deployed. Each pod should run only one container, which is recommended. But we can run small units of containers if it has to run along with the main container.
* Each pod gets its own unique IP address on creation. On each recreation of the Pod, Pod gets a new IP address.
	
### Service: 
* A service is attached to the Pod, that helps to keep the communication between the Pod does not lose if the pod is re-created.
* Each pod is associated with the Service, and if the Pod is re-created then it gets the same service.
* Each service has its own IP address and Port.
* Service also acts as a Load balancer.

### Ingress:
It acts as a proxy, with which services are consumed in the browser. We can map the service IP address to the meaningful domain name.

### Secrete and Config:
The __config__ is used to store the properties like DB UR. The config is stored in the Master node. 

The __secret__ is used to set the sensitive information like DB credentials. By default, _secrete_ values are base64 encoded, and they are not encrypted. A third-party plugin can be associated with Kubernetes to encrypt the values.

### Volumes
The _storage_ is attached to the _Pod_, to retain the state of the application. The storage can be _local_ or _remote_ machine. For example, _DB_ Pod.

### Deployment
This component helps to replicate the pods without much effort, we just have to provide the configuration like how many pods to replicate.

### STATEFULSET
This service is meant for the State's full applications, like databases. Elastic, MySQL and MongoDB are deployed using the _STATEFULSET_ component. But Deploying StatefulSet is not easy. DB is often hosted outside of the Kubernetes cluster.






