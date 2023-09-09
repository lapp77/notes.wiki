## Cluster Installation and Configuration
### Upgrade cluster components
In control-plane node:
```sh
# list components, get current and target versions
kubeadm upgrade plan

# upgrade kubeadm
apt update
apt install -y kubeadm={version}-00

# upgrade cluster components
kubeadm upgrade apply v{version}
```
### etcd Datastore
In control-plane node:
```sh
# install etcdctl
apt update
apt install -y etcd-client

# set API to version 3
export ETCDCTL_API=3
etcdctl version

# save snapshot
etcdctl snapshot save {snapshot_name} --cacert /etc/kubernetes/pki/etcd/ca.crt --cert /etc/kubernetes/pki/etcd/server.crt --key /etc/kubernetes/pki/etcd/server.key

# snapshot status
etcdctl snapshot status {snapshot_name} --write-out=table

# restore snapshot
etcdctl snapshot restore {snapshot_name} --data-dir /var/lib/etcd-restore

# update etcd configuration (yaml manifest file) - change path for the volume 'etcd-data'
apt install -y vim
vi /etc/kubernetes/manifests/etcd.yaml
```
## Identity and Access Management
### Create User Certificate (PKI)
```sh
# generate key
openssl genrsa -out {user}.key 2048

# create certificate signing request
openssl req -new -key {user}.key -subj "/CN={user_name}/O={group_name}" -out {user}.csr

cat <<EOF | tee csr.yaml
apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
metadata:
  name: {user_name}
spec:
  groups:
  - {group_name}
  request: $(cat {user}.csr | base64 | tr -d "\n")
  signerName: kubernetes.io/kube-apiserver-client
  usages:
  - client auth
EOF

kubectl apply -f csr.yaml

# approve csr and get user's certificate
kubectl certificate approve {csr_name}
kubectl get csr {csr_name} -o jsonpath='{.status.certificate}' | base64 -d > {user}.crt

# update kubeconfig with user's credentials and add context
kubectl config set-credentials {user} --client-key={user}.key --client-certificate={user}.crt --embed-certs
kubectl config set-context {ctx_name} --user={user_name} --cluster={cluster_name}
```
### Create Service Account
```sh
kubectl create sa {sa_name}
```
To disable auto mounting the service account into pods do one of the following:
Service Account Spec:
```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: {sa_name}
automountServiceAccountToken: false
```
Pod Spec:
```yaml
spec:
  serviceAccountName: {sa_name} # omit if using 'default' service account
  automountServiceAccountToken: false
  containers:
    ...
```
### Roles and Role Bindings
Role is a namespaced object; Cluster Role is a system wide object.
```sh
# create role - allowed verbs: get, list, watch, create,update, patch, delete
kubectl create role {role_name} --verb={verbs} --resource={resources}
kubectl create clusterrole {role_name} --verb={verbs} --resource={resources}

# bind role to user
kubectl create rolebinding {role_binding_name} --role={role_name} --user={user_name}

# bind role to group
kubectl create rolebinding {role_binding_name} --role={role_name} --group={group_name}

# bind role to service account
kubectl create rolebinding {role_binding_name} --role={role_name} --serviceaccount={namespace}:{sa_name}

# check authorizations
kubectl auth can-i --list -n {namespace}
```
## Scheduling
Pods can be scheduled to run on a specific node using the `nodeSelector` spec field, or alternatively, the `nodeName` spec field, which is used by daemonSets.
```sh
# apply label to node
kubectl label node {node_name} {key}={value}
kubectl get nodes --show-labels
```
Another scheduling option uses the pod's `affinity` spec field, which can be used to specify more expressive rules.
Example using `nodeAffinity`:
```yaml
spec:
  ...
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: {key}
            operator: In
            values:
            - {value}
      preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 1
        preference:
          matchExpressions:
          - key: {key}
            operator: In
            values:
            - {value}
```
Example using `podAffinity`:
```yaml
spec:
  ...
  affinity:
    podAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
      - labelSelector:
          matchExpressions:
          - key: {key}
            operator: In
            values:
            - {value}
        topologyKey: "kubernetes.io/hostname"
```
### Resource Requests and Limits
```yaml
spec:
  containers:
  - name: {name}
    image: {image}
    resources:
      requests:
        cpu: 100m
        memory: 128Mi
      limits:
        cpu: 2
        memory: 1Gi
```
## Orchestration
### Deployments
```sh
# create deployment
kubectl create deploy {name} --image {image_name}:{image_tag} –-replicas {count}

# scale deployment
kubectl scale deploy {name} --replicas {new_count}

# set new image for deployment
kubectl set image deploy {name} {container_name}={new_image}

# edit deployment
kubectl edit deploy {name}

# rollout history
kubectl rollout history deploy {name}

# rollback
kubectl rollout undo deploy {name}

# rollout status
kubectl rollout status deploy {name} --revision {rev_number}

# expose deployment (create service)
kubectl expose deploy {name} --name {svc_name} --port {svc_port} --type {ClusterIP|LoadBalancer|NodePort}
```
## Application Maintenance
### Nodes
The following commands are used to perform maintenance tasks on nodes:
```sh
# disable node scheduling
kubectl cordon {node_name}

# drain node (evict pods)
kubectl drain {node_name} --ignore-daemonsets # add --force flag to evict non-managed pods

# add/remove taint
kubectl taint node {node_name} {key}(={value})?:{effect}  # use effect 'NoSchedule' to prevent scheduling on node
kubectl taint node {node_name} {key}(={value})?:{effect}- # '-' is used to remove taint

# enable node scheduling
kubectl uncordon {node_name}
```
The following commands are used to add a node to the cluster:
```sh
# in control-plane node: create bootstrap token
kubeadm token create --print-join-command

# in worker node
kubeadm reset    # reset state if node was part of another cluster
kubeadm join ... # join command printed in control plane
```
## Communications
### Configure DNS
To change the CIDR range for new services open a shell in the control plane node and perform the following:
```sh
# edit the CIDR value in the command option 'service-cluster-ip-range'; 
# save the file and wait for the API server to restart
vi /etc/kubernetes/manifests/kube-apiserver.yaml

# edit kubernetes DNS service, and change the value of 'spec.clusterIP' and 'spec.clusterIPs' to match the new CIDR range;
# the changes are store in a temp file after saving
kubectl edit svc kube-dns -n kube-system
kubectl replace -f {path to temp file containing the change} -–force

# update kubelet configuration: change the value of 'clusterDNS' and save
kubectl edit cm kubelet-config -n kube-system

# upgrade node and reload the system service
kubeadm upgrade node phase kubelet-config
systemctl daemon-reload
systemctl restart kubelet
```
### Ingress and Ingress Controller
Install Ingress-Nginx Controller:
```sh
# Helm
helm upgrade --install ingress-nginx ingress-nginx --repo https://kubernetes.github.io/ingress-nginx --namespace ingress-nginx --create-namespace

# Yaml
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.8.1/deploy/static/provider/cloud/deploy.yaml
```
Sample Ingress:
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: hello
spec:
  rules:
    - host: hello.com
      http:
        paths:
          # 'pathType' one of: Exact, Prefix or ImplementationSpecific
          - pathType: ImplementationSpecific
            backend:
              service:
                name: hello-svc
                port:
                  number: 80
    - host: app.hello.com
      http:
        paths:
          - pathType: Exact
            path: "/"
            backend:
              service:
                name: nginx
                port:
                  number: 8080
```
### Cluster Node Networking
Install CNI Plugins
```sh
# do these on both control-plane and worker nodes
wget https://github.com/containernetworking/plugins/releases/download/v1.1.1/cni-plugins-linux-amd64-v1.1.1.tgz
tar -xvf cni-plugins-linux-amd64-v1.1.1.tgz
mv bridge /opt/cni/bin/
```
Install Flannel
```sh
kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml
```
Install Calico
```sh
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.26.1/manifests/tigera-operator.yaml
```
## Storage
### Persistent Volumes / Claims
Sample manifest for creating a *hostPath* persistent volume (PV):
```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: task-pv-volume
  labels:
    type: local
spec:
  storageClassName: manual
  # volumeMode: FileSystem (default) | Block
  # reclaimPolicy: Retain (default) | Recycle (deprecated) | Delete
  capacity:
    storage: 10Gi
  accessModes:
    - ReadWriteOnce
    # - ReadOnlyMany
    # - ReadWriteMany
    # - ReadWriteOncePod
  hostPath:
    path: "/mnt/data"
```
Sample manifest for creating a persistent volume claim (PVC):
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: task-pv-claim
spec:
  storageClassName: manual
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 3Gi
```
Sample manifest for creating a pod that uses a persistent volume claim:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: task-pv-pod
spec:
  volumes:
    - name: task-pv-storage
      persistentVolumeClaim:
        claimName: task-pv-claim
  containers:
    - name: task-pv-container
      image: nginx
      ports:
        - containerPort: 80
          name: "http-server"
      volumeMounts:
        - mountPath: "/usr/share/nginx/html"
          name: task-pv-storage
```