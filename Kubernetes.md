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
<img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/20caa139-fa39-4f65-87da-695d4b8633ee" />

# Resources
Resources define the desired state of objects in a cluster. These are the most commonly used resources:
* **Pods** are the smallest deployable unit and can contain one or more containers.
* **ReplicaSets** ensure a specified number of identical Pods are running at all times.
* **Deployments** manage Pods and ReplicaSets.
* **Services** are used for exposing a group of Pods over a network.
* **Namespaces** are logical partitions within a cluster for isolating resources.
* **ConfigMaps** are used to store non-sensitive configuration data.
* **Secrets** are used to store sensitive data securely.
* **PersistentVolumes** provide persistent storage.
* **PersistentVolumeClaims** provide access to storage in PersistentVolumes.
* **StorageClasses** is a type of storage, which can be used in conjunction with a PersistentVolumeClaim to dynamically create a PersistentVolume.
* **Ingress** manages external access to services within the cluster.
<img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/903d9f43-69f3-4f0c-a45b-2b2e92b7240c" />

# Configuration
A Kubernetes cluster can be configured with **manifests**, which are YAML or JSON files which describe a resource. **kubectl** can be used to interact with a cluster and apply manifests. **Helm charts** are collections of manifests, and allow for templating.

# Tips and Tricks
* PersistentVolumes are created automatically when PersistentVolumeClaims and StorageClasses are used in conjunction with eachother.