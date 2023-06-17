# Installing Microk8s from my Ansible playbook

<pre lang=bash>philiprodgers@Philips-M2-MacBook-Pro ansible % ansible-playbook -i labservers --extra-vars 'ansible_become_pass=$mypassword' install_microk8s.yml

PLAY [all] ************************************************************************************************************************************

TASK [Gathering Facts] ************************************************************************************************************************
ok: [mini1]
ok: [mini3]
ok: [mini2]

TASK [Snap install MicroK8s.] *****************************************************************************************************************
[DEPRECATION WARNING]: The DependencyMixin is being deprecated. Modules should use community.general.plugins.module_utils.deps instead. This
feature will be removed from community.general in version 9.0.0. Deprecation warnings can be disabled by setting deprecation_warnings=False in
 ansible.cfg.
changed: [mini1]
changed: [mini2]
changed: [mini3]

TASK [Add user to microk8s group] *************************************************************************************************************
changed: [mini1]
changed: [mini3]
changed: [mini2]

TASK [Make kube directory] ********************************************************************************************************************
changed: [mini1]
changed: [mini2]
changed: [mini3]

PLAY RECAP ************************************************************************************************************************************
mini1                      : ok=4    changed=3    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
mini2                      : ok=4    changed=3    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
mini3                      : ok=4    changed=3    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0

philiprodgers@Philips-M2-MacBook-Pro ansible %</pre>

Log out of any shells and log back in and run:

<pre lang=bash>microk8s kubectl describe node</pre>

That should give you a description of all the nodes similar to this:

<pre>Name:               mini3
Roles:              <none>
Labels:             beta.kubernetes.io/arch=amd64
                    beta.kubernetes.io/os=linux
                    kubernetes.io/arch=amd64
                    kubernetes.io/hostname=mini3
                    kubernetes.io/os=linux
                    microk8s.io/cluster=true
                    node.kubernetes.io/microk8s-controlplane=microk8s-controlplane
Annotations:        node.alpha.kubernetes.io/ttl: 0
                    projectcalico.org/IPv4Address: 10.0.0.124/24
                    projectcalico.org/IPv4VXLANTunnelAddr: 10.1.211.0
                    volumes.kubernetes.io/controller-managed-attach-detach: true
CreationTimestamp:  Sat, 17 Jun 2023 16:43:01 +0000
Taints:             <none>
Unschedulable:      false
Lease:
  HolderIdentity:  mini3
  AcquireTime:     <unset>
  RenewTime:       Sat, 17 Jun 2023 16:58:41 +0000
Conditions:
  Type                 Status  LastHeartbeatTime                 LastTransitionTime                Reason                       Message
  ----                 ------  -----------------                 ------------------                ------                       -------
  NetworkUnavailable   False   Sat, 17 Jun 2023 16:43:58 +0000   Sat, 17 Jun 2023 16:43:58 +0000   CalicoIsUp                   Calico is running on this node
  MemoryPressure       False   Sat, 17 Jun 2023 16:54:49 +0000   Sat, 17 Jun 2023 16:43:01 +0000   KubeletHasSufficientMemory   kubelet has sufficient memory available
  DiskPressure         False   Sat, 17 Jun 2023 16:54:49 +0000   Sat, 17 Jun 2023 16:43:01 +0000   KubeletHasNoDiskPressure     kubelet has no disk pressure
  PIDPressure          False   Sat, 17 Jun 2023 16:54:49 +0000   Sat, 17 Jun 2023 16:43:01 +0000   KubeletHasSufficientPID      kubelet has sufficient PID available
  Ready                True    Sat, 17 Jun 2023 16:54:49 +0000   Sat, 17 Jun 2023 16:43:45 +0000   KubeletReady                 kubelet is posting ready status. AppArmor enabled
Addresses:
  InternalIP:  10.0.0.124
  Hostname:    mini3
Capacity:
  cpu:                4
  ephemeral-storage:  959218776Ki
  hugepages-1Gi:      0
  hugepages-2Mi:      0
  memory:             8013980Ki
  pods:               110
Allocatable:
  cpu:                4
  ephemeral-storage:  958170200Ki
  hugepages-1Gi:      0
  hugepages-2Mi:      0
  memory:             7911580Ki
  pods:               110
System Info:
  Machine ID:                 4dd5ea8b61974907b452cbb6b7c87632
  System UUID:                0830fbde-2d74-9b55-b754-ae0eca3462ed
  Boot ID:                    6c2ca805-8493-4e24-b334-4e4e9fbbaf7a
  Kernel Version:             5.15.0-73-generic
  OS Image:                   Ubuntu 22.04.2 LTS
  Operating System:           linux
  Architecture:               amd64
  Container Runtime Version:  containerd://1.6.15
  Kubelet Version:            v1.27.2
  Kube-Proxy Version:         v1.27.2
Non-terminated Pods:          (3 in total)
  Namespace                   Name                                        CPU Requests  CPU Limits  Memory Requests  Memory Limits  Age
  ---------                   ----                                        ------------  ----------  ---------------  -------------  ---
  kube-system                 calico-node-dlkjd                           250m (6%)     0 (0%)      0 (0%)           0 (0%)         15m
  kube-system                 calico-kube-controllers-6c99c8747f-wsdzf    0 (0%)        0 (0%)      0 (0%)           0 (0%)         15m
  kube-system                 coredns-7745f9f87f-t2lnz                    100m (2%)     0 (0%)      70Mi (0%)        170Mi (2%)     15m
Allocated resources:
  (Total limits may be over 100 percent, i.e., overcommitted.)
  Resource           Requests   Limits
  --------           --------   ------
  cpu                350m (8%)  0 (0%)
  memory             70Mi (0%)  170Mi (2%)
  ephemeral-storage  0 (0%)     0 (0%)
  hugepages-1Gi      0 (0%)     0 (0%)
  hugepages-2Mi      0 (0%)     0 (0%)
Events:              <none></pre>


on the controller node (Mini1) run the command:
<pre lang=bash>microk8s add-node</pre>

the response will be similar to this:

<pre>prodgers@mini1:~$ microk8s add-node
From the node you wish to join to this cluster, run the following:
microk8s join 10.0.0.118:25000/7f3a3316a288f4a7e163d3adeaaf2209/0e9f48a7fcf4

Use the '--worker' flag to join a node as a worker not running the control plane, eg:
microk8s join 10.0.0.118:25000/7f3a3316a288f4a7e163d3adeaaf2209/0e9f48a7fcf4 --worker

If the node you are adding is not reachable through the default interface you can use one of the following:
microk8s join 10.0.0.118:25000/7f3a3316a288f4a7e163d3adeaaf2209/0e9f48a7fcf4
microk8s join 2601:282:177f:3d40::febf:25000/7f3a3316a288f4a7e163d3adeaaf2209/0e9f48a7fcf4
microk8s join 2601:282:177f:3d40:8e85:90ff:fef1:7c0a:25000/7f3a3316a288f4a7e163d3adeaaf2209/0e9f48a7fcf4</pre>

follow the directions in the output on each of the other nodes.  I had to re-run the add-node before each node and it generated separate tokens.  I originally tried to use the same join command on both nodes and it worked on the first and generated a 500 error on the second with an invalid token error.

Once they were added I ran the status command on the controller (Mini1)

<pre>prodgers@mini1:~$ microk8s status
microk8s is running
high-availability: yes
  datastore master nodes: 10.0.0.118:19001 10.0.0.233:19001 10.0.0.124:19001
  datastore standby nodes: none
addons:
  enabled:
    dns                  # (core) CoreDNS
    ha-cluster           # (core) Configure high availability on the current node
    helm                 # (core) Helm - the package manager for Kubernetes
    helm3                # (core) Helm 3 - the package manager for Kubernetes
  disabled:
    cert-manager         # (core) Cloud native certificate management
    community            # (core) The community addons repository
    dashboard            # (core) The Kubernetes dashboard
    gpu                  # (core) Automatic enablement of Nvidia CUDA
    host-access          # (core) Allow Pods connecting to Host services smoothly
    hostpath-storage     # (core) Storage class; allocates storage from host directory
    ingress              # (core) Ingress controller for external access
    kube-ovn             # (core) An advanced network fabric for Kubernetes
    mayastor             # (core) OpenEBS MayaStor
    metallb              # (core) Loadbalancer for your Kubernetes cluster
    metrics-server       # (core) K8s Metrics Server for API access to service metrics
    minio                # (core) MinIO object storage
    observability        # (core) A lightweight observability stack for logs, traces and metrics
    prometheus           # (core) Prometheus operator for monitoring and logging
    rbac                 # (core) Role-Based Access Control for authorisation
    registry             # (core) Private image registry exposed on localhost:32000
    storage              # (core) Alias to hostpath-storage add-on, deprecated
prodgers@mini1:~$</pre>