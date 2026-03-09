Kubernetes is an open-source system for deploying and managing containerized applications.

# Cluster


# Configuration
## Manifest
A Kubernetes manifest is a declarative YAML file which described the desired state of objects in a cluster. It can be used to define the following:
* **Pods** are the smallest deployable unit and can contain one or more containers.
* **ReplicaSets** ensure a specified number of identical Pods are running at all times.
* **Deployments** manage Pods and ReplicaSets.
* **Services** are used for exposing a group of Pods over a network.
* **Namespaces** are logical partitions within a cluster for isolating resources.
* **ConfigMaps** are used to store non-sensitive configuration data.
* **Secrets** are used to store sensitive data securely.
* **PersistentVolumes** provide persistent storage.
* **PersistentVolumeClaims** provide access to storage in PersistentVolumes.
* **Ingress** manages external access to services within the cluster.

## Helm

## Kubectl