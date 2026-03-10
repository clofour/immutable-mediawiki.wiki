Kubernetes is an open-source system for deploying and managing containerized applications.

# Cluster
A Kubernetes cluster has two main components:
* The **control plane** manages the worker nodes and the Pods in a cluster. The following applications run on it:
  * **kube-apiserver**: Core component server which exposes the Kubernetes HTTP API.
  * **etcd**: Key-value store for API server data.
  * **kube-scheduler**: Scheduler which assigns unbound Pods to nodes.
  * **kube-controller-manager**: Manager for controllers, which implement Kubernetes API behaviour.
  * **cloud-controller-manager**: Integration for underlying cloud providers.
* The **worker nodes** run containerized applications.
  * **kubelet**: Manager for Pods and containers on a node.
  * **kube-proxy**: Maintainer for network rules on nodes to implement Services.
  * **Container runtime**: Software responsible for running containers.
<img width="1352" height="649" alt="image" src="https://github.com/user-attachments/assets/20caa139-fa39-4f65-87da-695d4b8633ee" />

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