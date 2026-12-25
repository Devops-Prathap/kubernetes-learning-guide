
# Chapter 1: Introduction to Kubernetes

## 1.1 What is Kubernetes?

Kubernetes is an open-source container orchestration platform used to automate the deployment, scaling, management, and operation of containerized applications.

Kubernetes is commonly abbreviated as **K8s**. The number 8 represents the eight letters between 'K' and 's' in Kubernetes.

![Kubernetes Architecture](images/kubernetes-architecture.svg)

### Key Points About Kubernetes

- Kubernetes is an open-source container orchestration platform.
- It automates application deployment, scaling, and management.
- It supports self-healing and automated workload management.
- It is not a replacement for Docker.
- It can work with container runtimes such as containerd and CRI-O.
- Kubernetes is primarily developed using the Go programming language.
- Kubernetes was originally developed at Google, inspired by Google's internal Borg system.
- Kubernetes was announced in 2014.
- Kubernetes version 1.0 was released in July 2015.
- Kubernetes was donated to the Cloud Native Computing Foundation (CNCF) in 2016.

### Is Kubernetes a Replacement for Docker?

No. Kubernetes is not a replacement for Docker.

Docker is a platform and ecosystem used to build, package, and run containers.

Kubernetes is a container orchestration platform used to manage containerized applications across multiple machines.

Kubernetes can run containers using supported container runtimes such as:

- containerd
- CRI-O

Docker-built images can also run in Kubernetes because they follow compatible container image standards.

### Kubernetes and Docker Swarm

Kubernetes and Docker Swarm are both container orchestration platforms. They help manage containerized applications across multiple machines.

However, they differ in architecture, features, scalability, and ecosystem.

| Feature | Docker Swarm | Kubernetes |
|---|---|---|
| Installation | Relatively simple | More components and configuration |
| Architecture | Manager and Worker nodes | Control Plane and Worker nodes |
| Scaling | Manual service scaling | Manual and automated scaling |
| Autoscaling | No native HPA equivalent | Supports Horizontal Pod Autoscaler |
| Self-healing | Maintains desired service tasks | Restarts and replaces failed Pods |
| Load Balancing | Built-in service load balancing | Services and other networking solutions |
| Networking | Built-in overlay networking | Supports multiple networking plugins |
| Community | Smaller ecosystem | Large and active ecosystem |
| Production adoption | Used in containerized environments | Widely adopted for large-scale workloads |

### Summary

Kubernetes is a powerful container orchestration platform designed to manage applications across distributed environments.

It provides features such as automated deployment, scaling, self-healing, service discovery, and workload management.

Kubernetes is widely used in modern DevOps and cloud-native environments.

## 1.2 Why Do We Need Kubernetes?

Consider an application running inside a container on a single server.

Initially, managing one container may be simple. However, as application traffic increases, the application may need multiple instances running across multiple servers.

Managing these containers manually becomes difficult.

Some common challenges include:

- Application availability when a container crashes.
- Scaling application instances based on traffic.
- Distributing traffic across multiple application instances.
- Managing application configurations and secrets.
- Deploying new application versions without unnecessary downtime.
- Managing containers across multiple servers.
- Monitoring application health and resource utilization.

Kubernetes helps address these challenges by providing a platform for managing containerized applications.

### Example: Without Kubernetes

Suppose an application has five container instances running on different servers.

If one container crashes, an administrator may need to identify the failure and restart the container manually.

If application traffic increases, additional instances may need to be created manually.

### Example: With Kubernetes

Kubernetes continuously monitors the desired state of the application.

If a container managed by a Pod fails, Kubernetes can restart it. If a Pod disappears, a controller such as a Deployment can create a replacement.

Kubernetes can also increase or decrease the number of application replicas when configured with autoscaling.

---

## 1.3 Evolution of Application Deployment

Application deployment has evolved through several stages.

### 1.3.1 Traditional Deployment

In traditional deployment, applications were installed directly on physical servers.

Each application used the operating system and hardware resources of the server.

**Challenges:**

- Applications could conflict with each other's dependencies.
- Hardware resources were not always utilized efficiently.
- Scaling required additional physical infrastructure.
- Application isolation was limited.

### 1.3.2 Virtual Machine Deployment

Virtualization introduced the ability to run multiple virtual machines on a single physical server.

Each virtual machine has its own operating system and allocated resources.

**Advantages:**

- Better resource utilization.
- Improved isolation between applications.
- Multiple operating systems can run on the same physical server.

**Challenges:**

- Each virtual machine requires its own operating system.
- Virtual machines consume additional CPU, memory, and storage.
- Provisioning and managing virtual machines can take time.

### 1.3.3 Container-Based Deployment

Containers provide a lightweight way to package applications and their dependencies.

Unlike virtual machines, containers share the host operating system kernel.

**Advantages:**

- Lightweight compared with virtual machines.
- Faster application startup.
- Consistent application environments.
- Portable container images.
- Efficient resource utilization.

However, managing hundreds or thousands of containers manually is difficult.

This is where container orchestration platforms such as Kubernetes become useful.

### Deployment Evolution Summary

| Deployment model | Main characteristic |
|---|---|
| Traditional | Applications run directly on physical servers |
| Virtual machines | Multiple isolated operating systems run on a hypervisor |
| Containers | Applications run in isolated containers sharing the host kernel |
| Container orchestration | Containers are managed automatically across a cluster |

---

## 1.4 What Is Container Orchestration?

Container orchestration is the automated management of containerized applications across one or more machines.

It helps administrators manage the complete lifecycle of containers.

Common container orchestration activities include:

- Container deployment.
- Container scheduling.
- Scaling application instances.
- Load balancing and service discovery.
- Health monitoring.
- Recovery of failed workloads.
- Configuration and secret management.
- Rolling application updates.

### Popular Container Orchestration Platforms

| Platform | Description |
|---|---|
| Kubernetes | Open-source container orchestration platform |
| Docker Swarm | Container orchestration functionality integrated with Docker |
| HashiCorp Nomad | Workload orchestration platform |

Kubernetes is one of the most widely adopted container orchestration platforms.

---

## 1.5 Key Features of Kubernetes

Kubernetes provides several important capabilities.

### 1.5.1 Automated Scheduling

Kubernetes schedules Pods onto suitable worker nodes based on resource availability and scheduling requirements.

### 1.5.2 Self-Healing

Kubernetes helps maintain the desired state of applications.

For example:

- A failed container can be restarted.
- A failed Pod can be replaced by its managing controller.
- Unhealthy application instances can be removed from Service endpoints when configured with appropriate health probes.

### 1.5.3 Horizontal Scaling

Kubernetes allows administrators to increase or decrease the number of application replicas.

Example:

```bash
kubectl scale deployment nginx-deployment --replicas=5
```

### 1.5.4 Horizontal Pod Autoscaling

Horizontal Pod Autoscaler (HPA) automatically adjusts the number of Pod replicas based on observed metrics and configured targets.

For example, an HPA can scale an application based on CPU utilization.

### 1.5.5 Service Discovery and Load Balancing

Kubernetes Services provide a stable network endpoint for accessing a group of Pods.

Traffic can be distributed across eligible Service endpoints.

### 1.5.6 Rolling Updates and Rollbacks

Kubernetes Deployments support gradual application updates.

If an update causes problems, administrators can roll back to an earlier revision.

### 1.5.7 Configuration and Secret Management

Kubernetes provides:

- ConfigMaps for non-confidential configuration data.
- Secrets for sensitive configuration data.

Secrets require appropriate access controls and encryption configuration to protect confidential information.

### 1.5.8 Storage Orchestration

Kubernetes supports persistent storage through PersistentVolumes, PersistentVolumeClaims, and StorageClasses.

---

## 1.6 Kubernetes Architecture Overview

A Kubernetes cluster consists of two major components:

1. Control Plane
2. Worker Nodes

### Control Plane

The Control Plane manages the overall state of the Kubernetes cluster.

Its main components include:

| Component | Responsibility |
|---|---|
| kube-apiserver | Exposes the Kubernetes API |
| etcd | Stores cluster state and configuration data |
| kube-scheduler | Selects suitable nodes for newly created Pods |
| kube-controller-manager | Runs controllers that help maintain the desired cluster state |
| cloud-controller-manager | Integrates Kubernetes with supported cloud platforms |

### Worker Node

Worker nodes run application workloads.

Their main components include:

| Component | Responsibility |
|---|---|
| kubelet | Ensures Pods assigned to the node are running as specified |
| kube-proxy | Implements Service networking rules when the selected network implementation uses it |
| Container runtime | Runs containers, for example containerd or CRI-O |

A worker node can run multiple Pods.

The detailed architecture and communication between these components will be covered in Chapter 2.

---

## 1.7 Kubernetes Objects and Resources

Kubernetes uses API objects to represent the desired state of applications and infrastructure-related resources.

Some commonly used Kubernetes objects are:

| Object | Purpose |
|---|---|
| Pod | Smallest deployable unit in Kubernetes |
| ReplicaSet | Maintains a specified number of Pod replicas |
| Deployment | Manages stateless application rollouts and ReplicaSets |
| DaemonSet | Runs a Pod on selected nodes |
| StatefulSet | Manages stateful applications |
| Job | Runs a task to completion |
| CronJob | Runs scheduled Jobs |
| Service | Provides a stable network endpoint for Pods |
| Ingress | Defines HTTP and HTTPS routing rules through an Ingress controller |
| ConfigMap | Stores non-confidential configuration data |
| Secret | Stores sensitive configuration data |
| PersistentVolume | Represents storage available to the cluster |
| PersistentVolumeClaim | Requests storage for a workload |
| Namespace | Provides a logical scope for namespaced resources |

These resources will be explained and demonstrated in their respective chapters.

---

## 1.8 How Kubernetes Works

Kubernetes follows a declarative approach.

Instead of manually specifying every action that the cluster must perform, administrators describe the desired state in a YAML manifest.

Kubernetes controllers continuously compare the actual state with the desired state and take action to reconcile differences.

### Example: Deployment Manifest

The following manifest creates a Deployment with two NGINX replicas.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:1.28
          ports:
            - containerPort: 80
```

Save this manifest as `nginx-deployment.yaml`.

Apply it to the cluster:

```bash
kubectl apply -f nginx-deployment.yaml
```

Check the Deployment:

```bash
kubectl get deployments
```

Check the Pods:

```bash
kubectl get pods
```

Kubernetes creates and manages the requested two replicas.

If a Pod is deleted, the Deployment's controller works through its ReplicaSet to create a replacement and restore the desired replica count.

---

## 1.9 Basic Kubernetes Commands

The `kubectl` command-line tool is used to communicate with the Kubernetes API server.

Some frequently used commands are:

| Command | Description |
|---|---|
| `kubectl version` | Displays client and server version information |
| `kubectl cluster-info` | Displays cluster information |
| `kubectl get nodes` | Lists cluster nodes |
| `kubectl get pods` | Lists Pods |
| `kubectl get deployments` | Lists Deployments |
| `kubectl get services` | Lists Services |
| `kubectl get namespaces` | Lists Namespaces |
| `kubectl describe pod <pod-name>` | Displays detailed Pod information |
| `kubectl logs <pod-name>` | Displays container logs |
| `kubectl apply -f file.yaml` | Creates or updates resources |
| `kubectl delete -f file.yaml` | Deletes resources defined in a manifest |

These commands are useful for everyday Kubernetes administration and troubleshooting.

---

## 1.10 Chapter Summary

In this chapter, we covered the fundamentals of Kubernetes.

We learned:

- What Kubernetes is and why it is used.
- The differences between Docker and Kubernetes.
- The evolution of application deployment.
- The purpose of container orchestration.
- Important Kubernetes features.
- The basic structure of a Kubernetes cluster.
- Common Kubernetes objects and resources.
- How Kubernetes manages applications using declarative YAML manifests.
- Basic `kubectl` commands.

Kubernetes provides a powerful platform for deploying, scaling, and managing containerized applications.

In the next chapter, we will explore Kubernetes architecture in detail, including the Control Plane, Worker Nodes, and the responsibilities of individual components.
