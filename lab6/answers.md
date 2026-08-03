# CCS3308 Lab 06 – Checkpoint Answers

## Task 1.2 – Kubernetes Components

| Observed Pod | Kubernetes Component | Category and Role |
|---|---|---|
| coredns-7d764666f9-rr5hl | CoreDNS | Cluster add-on that provides DNS name resolution |
| etcd-minikube | etcd | Control-plane component that stores cluster data |
| kube-apiserver-minikube | API Server | Control-plane component that receives Kubernetes API requests |
| kube-controller-manager-minikube | Controller Manager | Control-plane component that monitors and reconciles cluster state |
| kube-proxy-bplvb | kube-proxy | Worker-node component that manages network rules and Service traffic |
| kube-scheduler-minikube | Scheduler | Control-plane component that assigns Pods to nodes |
| storage-provisioner | Storage Provisioner | Minikube add-on that provides local persistent storage |

### Components Not Displayed as Pods

The kubelet does not appear as a Pod because it runs as a system service
directly on the Minikube node. It communicates with the control plane and
ensures that the required containers are running.

The container runtime also does not appear as an application Pod. It runs
as a node-level service and is responsible for creating and running
containers.
## Q1 – Difference Between the Control Plane and a Worker Node

The control plane manages the entire Kubernetes cluster. It stores the
desired state of the cluster, schedules Pods, receives API requests and
monitors whether resources are operating correctly.

A worker node provides the CPU, memory, networking and container runtime
required to execute application Pods. The control plane makes management
decisions, while the worker node performs the actual application
workloads.
## Q2 – Ephemeral Pods and IP Addresses

After deleting and recreating the frontend Pod, the Pod may receive a
different IP address. Kubernetes Pods are ephemeral resources. When a Pod
is deleted, the original Pod is permanently removed and a new Pod is
created from the YAML manifest.

The new Pod has a new identity and may receive a new IP address. Therefore,
applications should not depend directly on Pod IP addresses. Kubernetes
Services provide stable access to groups of Pods.
## Q3 – Kubernetes Self-Healing Control Loop

1. The frontend Deployment defined a desired state of three running
   replicas.
2. One of the frontend Pods was manually deleted.
3. The ReplicaSet controller continuously observed the actual cluster
   state.
4. It detected that only two frontend replicas were available.
5. The controller identified a difference between the desired state and
   the actual state.
6. Kubernetes created a replacement Pod to reconcile the difference.
7. The scheduler assigned the new Pod to the Minikube node.
8. The kubelet started the nginx container.
9. The cluster returned to the desired state of three running replicas.

This demonstrates the Kubernetes control loop: desired state, observation,
gap detection and reconciliation.
## Q4 – Independent Scaling of Application Tiers

The frontend and database tiers are created as separate Kubernetes
workloads. The frontend is managed by its own Deployment, while the
database will be managed by a StatefulSet.

Changing the replica count of the frontend Deployment affects only the
frontend Pods. It does not change the PostgreSQL StatefulSet or its
storage. Therefore, Kubernetes allows each service in a multi-tier
application to scale independently based on its own workload and resource
requirements.
## Q5 – Port Forwarding and Kubernetes Services

Port forwarding creates a temporary connection from the local computer
to one specific Pod. The connection works only while the
kubectl port-forward command is running.

A Kubernetes Service provides a stable network address and DNS name for
a group of Pods. It uses labels to identify the correct Pods and can
distribute traffic between multiple replicas.

Services are important because Pods are ephemeral. When a Pod is deleted
and recreated, it may receive a new IP address. The Service address
remains stable even when the underlying Pod IP addresses change.
## Q6 – Rolling Updates and Rollbacks

Kubernetes performs a rolling update by gradually replacing old Pods with
new Pods that use the updated container image. During this process,
Kubernetes attempts to keep the application available and maintains the
required number of replicas.

Kubernetes also stores Deployment revision history, allowing the
application to be rolled back to a previous working version.

Docker Compose does not provide the same built-in controller-based rolling
update, automatic replica reconciliation and revision rollback features.
With Docker Compose, these operations would require more manual work and
could cause downtime or inconsistent application versions.
## Q7 – Deployment and StatefulSet Selection

The frontend and API tiers use Deployments because they are stateless
application components. Their Pods do not require permanent identities or
dedicated persistent storage. Kubernetes can replace, scale and update
these Pods freely.

The PostgreSQL database uses a StatefulSet because it stores persistent
data and requires a stable identity. The StatefulSet creates a predictable
Pod name, postgres-0, and maintains ordered creation and replacement.

The PostgreSQL StatefulSet also uses a PersistentVolumeClaim. When the
postgres-0 Pod is deleted and recreated, the replacement Pod mounts the
same persistent volume. This allows the database data to survive the Pod
lifecycle.
## Q8 – PostgreSQL Data Persistence

The database row remained available after the postgres-0 Pod was deleted
and automatically recreated. This happened because the PostgreSQL
StatefulSet used a PersistentVolumeClaim.

The database files were stored on the persistent volume rather than only
inside the temporary container filesystem. When the replacement
postgres-0 Pod started, it mounted the same persistent volume and accessed
the existing database data.

If PostgreSQL had been deployed as a plain Deployment without a
PersistentVolumeClaim, data stored only inside the container filesystem
would normally be lost when the Pod was deleted and replaced.
The broken Pod initially displayed the status `ErrImagePull` and later
changed to `ImagePullBackOff`.

This does not exactly match the main Pod statuses listed in the lecture,
such as Running, Pending, CrashLoopBackOff and OOMKilled. However, it is a
related and more specific container image error.

`ErrImagePull` means Kubernetes attempted to download the container image
but failed because the specified image tag did not exist.

`ImagePullBackOff` means Kubernetes continues retrying the image download,
but waits for progressively longer intervals between each attempt. The
container never started, so this is not a `CrashLoopBackOff` error.
