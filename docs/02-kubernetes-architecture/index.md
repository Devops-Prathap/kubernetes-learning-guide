# Chapter 2: Kubernetes Architecture

## 2.1 Introduction to Kubernetes Architecture

Kubernetes follows a distributed architecture in which multiple machines work together to manage and run containerized applications.

A group of machines configured to run Kubernetes is called a **Kubernetes Cluster**.

A Kubernetes cluster consists of two major types of nodes:

1. **Control Plane Nodes (Master Nodes)**
2. **Worker Nodes**

The Control Plane manages the overall state of the cluster, while Worker Nodes execute application workloads.

> **Note:** Master Node is the older commonly used term. Kubernetes documentation now generally uses Control Plane.

## 2.2 Kubernetes Cluster Architecture

A Kubernetes cluster consists of the following major components:

- Control Plane
- Worker Nodes
- Pods
- Containers
- Container Runtime
- Kubernetes Networking

### 2.2.1 High-Level Architecture Diagram

The following diagram illustrates a simplified Kubernetes cluster.

```mermaid
flowchart TB
    U["Administrator / Developer"]
    CLI["kubectl"]

    subgraph CP["Control Plane"]
        API["kube-apiserver"]
        ETCD[("etcd")]
        SCH["kube-scheduler"]
        CM["kube-controller-manager"]
    end

    subgraph W1["Worker Node 1"]
        K1["kubelet"]
        KP1["kube-proxy"]
        CR1["Container Runtime"]
        P1["Pod 1"]
        P2["Pod 2"]
    end

    subgraph W2["Worker Node 2"]
        K2["kubelet"]
        KP2["kube-proxy"]
        CR2["Container Runtime"]
        P3["Pod 3"]
        P4["Pod 4"]
    end

    U --> CLI
    CLI --> API
    API <--> ETCD
    API <--> SCH
    API <--> CM
    API <--> K1
    API <--> K2
    K1 --> CR1
    K2 --> CR2
    CR1 --> P1
    CR1 --> P2
    CR2 --> P3
    CR2 --> P4
```

## 2.3 Control Plane Architecture

The Control Plane is responsible for managing and controlling the Kubernetes cluster.

It manages Worker Nodes and ensures that the desired state of applications is maintained.

For example, when we request Kubernetes to run an application with three replicas, the Control Plane ensures that the required Pods are scheduled and maintained.

### 2.3.1 Control Plane Architecture Diagram

The following diagram illustrates the major components of the Control Plane and their communication through the API Server.

```mermaid
flowchart TB
    USER["Administrator / kubectl"]

    subgraph CP["Kubernetes Control Plane"]
        API["kube-apiserver"]
        ETCD[("etcd")]
        SCH["kube-scheduler"]
        CM["kube-controller-manager"]
    end

    USER --> API
    API <--> ETCD
    SCH --> API
    CM --> API
```

### 2.3.2 Control Plane Components

The major Control Plane components are:

1. kube-apiserver
2. kube-scheduler
3. kube-controller-manager
4. etcd

### 2.3.3 What is kube-apiserver?

The kube-apiserver is the front end of the Kubernetes Control Plane.

Kubernetes provides several resources and objects, including:

1. Pods
2. ReplicationControllers
3. ReplicaSets
4. DaemonSets
5. Deployments
6. Services
7. PersistentVolumes
8. ConfigMaps
9. Secrets

These resources are managed through the Kubernetes API.

Kubernetes components are primarily implemented using the Go programming language. However, developers and administrators do not need to learn Go to interact with Kubernetes resources.

Kubernetes provides the API Server to communicate with the cluster.

**Responsibilities of kube-apiserver:**

- Accepts API requests from kubectl, applications and other Kubernetes components.
- Authenticates and authorizes requests.
- Validates resource definitions.
- Processes admission control policies.
- Reads and updates cluster state in etcd.
- Provides the Kubernetes API through which components communicate.

**Example:**

When we execute the following command:

```bash
kubectl create deployment nginx --image=nginx
```

The following simplified operations take place:

1. kubectl sends an API request to kube-apiserver.
2. The API Server authenticates and authorizes the request.
3. The API Server validates the requested Deployment.
4. The Deployment information is stored in etcd.
5. Kubernetes controllers work to create the required ReplicaSet and Pods.

The API Server acts as the primary communication channel between Kubernetes components and users.

### 2.3.4 What is kube-scheduler?

The kube-scheduler is responsible for selecting suitable Worker Nodes for newly created Pods that have not yet been assigned to a node.

When a Deployment requests multiple Pods, Kubernetes needs to determine which Worker Nodes should run them.

The Scheduler selects suitable nodes based on several factors:

- Available CPU resources.
- Available memory resources.
- Node selectors and node affinity.
- Pod affinity and anti-affinity.
- Taints and tolerations.
- Scheduling constraints.

**How Scheduler works:**

1. A Pod is created through the API Server.
2. The Pod remains unscheduled initially.
3. The Scheduler identifies unscheduled Pods.
4. It evaluates available Worker Nodes.
5. It selects a suitable Worker Node.
6. It records the scheduling decision through the API Server.

The kubelet on the selected Worker Node then observes the Pod assignment and starts the required containers.

> **Important:** The Scheduler does not directly communicate with kubelet. Kubernetes components communicate through the API Server.

### 2.3.5 What is kube-controller-manager?

The kube-controller-manager runs multiple controllers in the background.

Controllers continuously monitor the cluster and work to maintain the desired state.

For example:

If we create a Deployment with three replicas, Kubernetes should maintain three running Pods.

If one Pod fails, the relevant controllers work to create a replacement.

**Responsibilities:**

- Monitors cluster resources.
- Maintains the desired state.
- Detects changes in cluster resources.
- Performs cluster-level operations.
- Coordinates resource management through controllers.

Some important controllers include:

1. **Node Controller:** Monitors node health and responds when nodes become unavailable.
2. **Replication Controller:** Maintains the required number of Pod replicas for ReplicationController resources.
3. **EndpointSlice Controller:** Maintains EndpointSlices for Services.
4. **Deployment Controller:** Manages Deployment resources and their ReplicaSets.
5. **Job Controller:** Manages Job resources and their completion.

### 2.3.6 What is etcd?

etcd is a distributed, consistent key-value datastore used by Kubernetes to store cluster state and configuration data.

It acts as the primary datastore for Kubernetes.

**Responsibilities:**

- Stores Kubernetes resource information.
- Maintains cluster configuration.
- Stores desired and observed cluster state.
- Supports consistent data storage.
- Provides the data required by the API Server.

Examples of information stored in etcd include:

- Pod information.
- Deployment information.
- Service information.
- ConfigMap information.
- Secret information.
- Node information.

The API Server is the component that accesses etcd for Kubernetes API operations.

## 2.4 Worker Node Architecture

Worker Nodes are machines where containerized applications run.

The Control Plane manages the cluster, while Worker Nodes execute application workloads.

### 2.4.1 Worker Node Architecture Diagram

The following diagram illustrates the components running on a Worker Node.

```mermaid
flowchart TB
    API["kube-apiserver"]

    subgraph NODE["Kubernetes Worker Node"]
        KL["kubelet"]
        KP["kube-proxy"]
        CR["Container Runtime"]

        subgraph PODS["Application Pods"]
            P1["Pod 1"]
            P2["Pod 2"]
        end
    end

    API <--> KL
    KL --> CR
    CR --> P1
    CR --> P2
    KP --> P1
    KP --> P2
```

**Responsibilities of Worker Nodes:**

- Run application Pods.
- Manage containers through the container runtime.
- Provide networking for application workloads.
- Monitor Pod and container health.
- Report node and Pod status to the API Server.

### 2.4.2 Worker Node Components

The major Worker Node components are:

1. kubelet
2. kube-proxy
3. Container Runtime
4. Pods

### 2.4.3 What is kubelet?

kubelet is an agent that runs on every Worker Node.

It is responsible for ensuring that the containers described in assigned Pod specifications are running and healthy.

**Responsibilities:**

- Communicates with the API Server.
- Watches for Pod assignments to its node.
- Ensures the required containers are running.
- Communicates with the container runtime.
- Monitors container and Pod health.
- Reports node and Pod status to the API Server.

**How kubelet works:**

1. The Scheduler assigns a Pod to a Worker Node through the API Server.
2. The kubelet on that Worker Node observes the Pod assignment.
3. kubelet communicates with the container runtime.
4. The container runtime creates and starts the containers.
5. kubelet monitors the containers and reports their status.

### 2.4.4 What is the Container Runtime?

A Container Runtime is responsible for running containers on Worker Nodes.

Kubernetes uses the Container Runtime Interface (CRI) to communicate with compatible container runtimes.

Popular Kubernetes container runtimes include:

1. containerd
2. CRI-O

**Responsibilities:**

- Downloads container images when required.
- Creates containers.
- Starts and stops containers.
- Manages container execution.
- Provides container lifecycle operations.

**Important Note about Docker:**

Earlier Kubernetes versions supported Docker Engine through a component called dockershim.

Dockershim was removed in Kubernetes 1.24.

Modern Kubernetes clusters generally use containerd or CRI-O as their container runtime.

Docker-built images can still be used in Kubernetes because they follow compatible container image standards.

### 2.4.5 What is kube-proxy?

kube-proxy is a network component that runs on Worker Nodes in many Kubernetes cluster configurations.

It helps implement Kubernetes Service networking by maintaining network rules on nodes.

**Responsibilities:**

- Implements Service networking.
- Maintains network rules.
- Helps route traffic to Service backends.
- Supports communication with application Pods through Services.

Kubernetes Services provide a stable way to access application Pods even when individual Pod IP addresses change.

**Note:** Some Kubernetes networking implementations replace kube-proxy with alternative technologies, so it is not mandatory in every cluster.

## 2.5 What is a Pod?

A Pod is the smallest deployable unit in Kubernetes.

A Pod encapsulates one or more containers that share certain resources.

Containers inside the same Pod share:

- Network namespace and IP address.
- Port space.
- Configured shared storage volumes.

Pods can contain:

1. A single application container.
2. Multiple closely related containers.

In most Kubernetes applications, one main application container is deployed per Pod.

Multiple containers are used when containers need to work closely together, such as an application container and a sidecar container.

### 2.5.1 Pod Architecture Diagram

The following diagram illustrates multiple containers sharing networking and storage inside a Pod.

```mermaid
flowchart TB
    subgraph POD["Kubernetes Pod"]
        NET["Shared Network Namespace"]
        VOL[("Shared Storage Volume")]

        C1["Application Container"]
        C2["Sidecar Container"]

        C1 --- NET
        C2 --- NET
        C1 --- VOL
        C2 --- VOL
    end
```

**Example:**

A Pod can contain:

- Nginx application container.
- Logging sidecar container.

Both containers share the Pod's network environment and can communicate using localhost.

## 2.6 Communication Between Kubernetes Components

Kubernetes components communicate through the Kubernetes API Server.

The following simplified workflow explains how an application is deployed.

### 2.6.1 Kubernetes Application Deployment Workflow

The following diagram illustrates how Kubernetes processes an application deployment request, schedules the Pod, starts its containers, and reports the Pod status.

```mermaid
flowchart TD
    A["Developer runs kubectl command"]
    B["kube-apiserver validates request"]
    C[("etcd stores desired state")]
    D["Deployment Controller creates ReplicaSet"]
    E["ReplicaSet Controller creates Pod"]
    F["kube-scheduler selects Worker Node"]
    G["kubelet observes Pod assignment"]
    H["Container Runtime starts containers"]
    I["Pod becomes Running"]
    J["kubelet reports Pod status"]

    A --> B
    B --> C
    B --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
    I --> J
```

**Workflow explanation:**

1. **Developer:** Submits a deployment request using `kubectl`.
2. **API Server:** Validates the request and processes the API operation.
3. **etcd:** Stores the desired cluster state.
4. **Deployment Controller:** Creates a ReplicaSet to maintain the required number of Pods.
5. **ReplicaSet Controller:** Creates the required Pods.
6. **Scheduler:** Selects a suitable Worker Node for each unscheduled Pod.
7. **kubelet:** Observes the Pod assignment on its Worker Node.
8. **Container Runtime:** Pulls the required image if necessary and starts the containers.
9. **Pod:** Transitions to the Running phase when its containers are running.
10. **kubelet:** Reports Pod status back to the API Server.

**Note:** This diagram represents a simplified logical workflow. Kubernetes components communicate asynchronously, and the actual process involves additional API updates and reconciliation.