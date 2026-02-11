# k8s RBAC basics

## Goal

Learn `RBAC` on a small cluster.

## Prerequisites

A `k8s` cluster.

## What we have

For the beginning, let's add 2 testing applications in our cluster. For the first one, the deployment could look like:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: testapp
  namespace: testapp
spec:
  replicas: 1
  selector:
    matchLabels:
      app: testapp
  template:
    metadata:
      labels:
        app: testapp
    spec:
      containers:
        - name: testapp
          image: hashicorp/http-echo:latest
          args:
            - "-text=Test App is Working!"
          ports:
            - name: http
              containerPort: 5678
```
, the service could look like:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: testapp-service
  namespace: testapp
  labels:
    app: testapp
spec:
  type: LoadBalancer
  selector:
    app: testapp
  ports:
    - name: http
      port: 80
      targetPort: 5678
```
, and the namespace would be:
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: testapp
```
If they are all found in a directory named *testapp*, we can add all of them to the cluster with the following command:
```sh
kubectl apply -f testapp
```

For the second application, the deployment could look like:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: testapp2
  namespace: testapp2
spec:
  replicas: 1
  selector:
    matchLabels:
      app: testapp2
  template:
    metadata:
      labels:
        app: testapp2
    spec:
      containers:
        - name: testapp2
          image: hashicorp/http-echo:latest
          args:
            - "-text=Test App2 is Working!"
          ports:
            - name: http
              containerPort: 5678
```
, the service could look like:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: testapp2-service
  namespace: testapp2
  labels:
    app: testapp2
spec:
  type: LoadBalancer
  selector:
    app: testapp2
  ports:
    - name: http
      port: 80
      targetPort: 5678
```
, and the namespace would be:
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: testapp2
```
If they are all found in a directory named *testapp2*, we can add all of them to the cluster with the following command:
```sh
kubectl apply -f testapp2
```

## What we want

We want to create some restrictions for the following use cases:
-full rights for the first application
-full rights for the second application
-reading rights for the whole cluster
-full rights for the whole cluster

## How this works

`RBAC` (Role-Based Access Control) in `k8s` uses three main components to manage permissions:

### ServiceAccounts
These are identities for workloads (pods) or users that need to interact with the Kubernetes API. For each use case you would need a different `ServiceAccount`.

### Roles and ClusterRoles

These define what actions can be performed:
`Role` is namespaced and defines permissions within a specific namespace.
`ClusterRole` is cluster-wide and defines permissions across the entire cluster.

### RoleBindings and ClusterRoleBindings

These define who gets the permissions by linking `ServiceAccounts` to `Roles`/`ClusterRoles`:
`RoleBinding` is namespaced and grants permissions within a namespace.
`ClusterRoleBinding` is cluster-wide and grants permissions across all namespaces.

Note that there are 2 different resources that deal with specific namespaces or the whole cluster. Instead of some configuration, `k8s` API went for 2 different resources with 2 different names. The same was used for roles.

So basically for each use case you create a bunch of these `k8s` resources and configure them correspondingly. 

## Rights for the first and second application

Let's start with the roles. The `Role` for the first application can look like:
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: testapp
  name: testapp-namespace-full-access
rules:
- apiGroups: ["*"]
  resources: ["*"]
  verbs: ["*"]
```
This role must reside in the *testapp* namespace, and grants access to everything. Similarly, for the second application we have:
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: testapp2
  name: testapp2-namespace-full-access
rules:
- apiGroups: ["*"]
  resources: ["*"]
  verbs: ["*"]
```

The next step is to create 2 service accounts. For the first application we have:
```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: testapp-sa
  namespace: testapp
  labels:
    app: testapp
```
, and for the second application we have:
```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: testapp2-sa
  namespace: testapp2
  labels:
    app: testapp2
```

Now we can create the role bindings. For the first application this would look like:
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  namespace: testapp
  name: testapp-full-access-role-binding
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: testapp-namespace-full-access
subjects:
- kind: ServiceAccount
  name: testapp-sa
  namespace: testapp
```
, and similarly for the second application this would look like:
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  namespace: testapp2
  name: testapp2-full-access-role-binding
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: testapp2-namespace-full-access
subjects:
- kind: ServiceAccount
  name: testapp2-sa
  namespace: testapp2
```
If all of these resources are found in a *rbac* directory, we can apply them with the following command:
```sh
kubectl apply -f rbac
```

Now let's test all of this. First of all, let's create some environment variables that we can use for later commands:
```sh
CLUSTER_NAME=$(kubectl config view --minify -o jsonpath='{.clusters[0].name}')
API_SERVER=$(kubectl config view --minify -o jsonpath='{.clusters[0].cluster.server}')
TOKEN=$(kubectl create token testapp-sa -n testapp --duration=8760h)
```
Note that the token is generated on the spot with a one year duration. You will have to change this to a different value according to what rotation processes you have in place.

While these environment variables are enough, humans usually prefer kubeconfig files. Let's create one:
```sh
cat > testapp-kubeconfig.yaml <<EOF
apiVersion: v1
kind: Config
current-context: testapp
clusters:
- cluster:
    server: $API_SERVER
    insecure-skip-tls-verify: true
  name: $CLUSTER_NAME
contexts:
- context:
    cluster: $CLUSTER_NAME
    user: testapp-sa
  name: testapp
users:
- name: testapp-sa
  user:
    token: $TOKEN
EOF
```

To test access with the kubeconfig file, we can run:
```sh
kubectl --kubeconfig=testapp-kubeconfig.yaml get pods -n testapp
```
, where we expect a result like:
```sh
NAME                      READY   STATUS    RESTARTS   AGE
testapp-f7679c884-nqvgq   1/1     Running   0          1h
```

Let's test access to another namespace, where we should not have access, by running:
```sh
kubectl --kubeconfig=testapp-kubeconfig.yaml get pods -n testapp2
```
This returns:
```sh
Error from server (Forbidden): pods is forbidden: User "system:serviceaccount:testapp:testapp-sa" cannot list resource "pods" in API group "" in the namespace "testapp2"
```
In a similar way, we expect other commands related to the cluster, to also fail. For example:
```sh
kubectl --kubeconfig=testapp-kubeconfig.yaml get nodes
kubectl --kubeconfig=testapp-kubeconfig.yaml get namespaces
kubectl --kubeconfig=testapp-kubeconfig.yaml create clusterrole test-role --verb=get --resource=pods
```
, will all fail because they are related to the cluster, and we have access only to the *testapp* namespace.

There are also some *can-i* commands, from which mostly return *yes* or *no*. For example the following commands return *yes*:
```sh
kubectl --kubeconfig=testapp-kubeconfig.yaml auth can-i get pods -n testapp
```
,which is expected. The following commands return *no*:
```sh
kubectl --kubeconfig=testapp-kubeconfig.yaml auth can-i get pods -n testapp2
kubectl --kubeconfig=testapp-kubeconfig.yaml auth can-i get pods -n default
kubectl --kubeconfig=testapp-kubeconfig.yaml auth can-i get pods -n kube-system
```
because they do not target the namespace *testapp*:

Instead of using the kubeconfig parameter(*--kubeconfig=testapp-kubeconfig.yaml*), we can instead use the token and server parameters:
```sh
kubectl --token="$TOKEN" --server="$API_SERVER" get pods -n testapp
```
, returns:
```sh
NAME                      READY   STATUS    RESTARTS   AGE
testapp-f7679c884-nqvgq   1/1     Running   0          1h
```
These parameters are usually used when you run *kubectl* in a programatic way.

## Cluster wide rights

Our 3rd and 4th scenarios are:
-reading rights for the whole cluster
-full rights for the whole cluster

As before, let's start with the roles. The `Role` for the reading rights can look like:
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: cluster-read-only
rules:
- apiGroups: ["*"]
  resources: ["*"]
  verbs: ["get", "list", "watch"]
- nonResourceURLs: ["*"]
  verbs: ["get", "list", "watch"]
```
Similarly, let's create the second `Role` with full rights:
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: cluster-full-access
rules:
- apiGroups: ["*"]
  resources: ["*"]
  verbs: ["*"]
- nonResourceURLs: ["*"]
  verbs: ["*"]
```

The next step is to create 2 service accounts. The service accounts must reside in a namespace, but it is a bad idea to reuse *testapp* or *testapp2*, since they do nor refer specifically to any of them. Therefore, let's create a dedicated namespace first:
```sh
apiVersion: v1
kind: Namespace
metadata:
  name: rbac
```

Now we can continue with the creation of the service accounts. The service account for the *cluster-read-only* `Role` is:
```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: cluster-read-only-sa
  namespace: rbac
```
, and the service account for the *cluster-full-access* `Role` is:
```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: cluster-full-access-sa
  namespace: rbac
```

Now we can create the role bindings:
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: cluster-read-only-role-binding
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-read-only
subjects:
- kind: ServiceAccount
  name: cluster-read-only-sa
  namespace: rbac
```
, and similarly:
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: cluster-full-access-role-binding
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-full-access
subjects:
- kind: ServiceAccount
  name: cluster-full-access-sa
  namespace: rbac
```
If all of these resources are found in a *rbac* directory, we can apply them with the following command:
```sh
kubectl apply -f rbac
```

Let's get to testing. Since now we want to test both service accounts separately, it is easier to create 2 kubeconfigs. For the *cluster-read-only-sa* service account we have:
```sh
CLUSTER_NAME=$(kubectl config view --minify -o jsonpath='{.clusters[0].name}')
API_SERVER=$(kubectl config view --minify -o jsonpath='{.clusters[0].cluster.server}')
TOKEN=$(kubectl create token cluster-read-only-sa -n rbac --duration=8760h)

cat > cluster-read-only-kubeconfig.yaml <<EOF
apiVersion: v1
kind: Config
current-context: cluster-read-only
clusters:
- cluster:
    server: $API_SERVER
    insecure-skip-tls-verify: true
  name: $CLUSTER_NAME
contexts:
- context:
    cluster: $CLUSTER_NAME
    user: cluster-read-only-sa
  name: cluster-read-only
users:
- name: cluster-read-only-sa
  user:
    token: $TOKEN
EOF
```
For the *cluster-full-access-sa* service account we have:
```sh
CLUSTER_NAME=$(kubectl config view --minify -o jsonpath='{.clusters[0].name}')
API_SERVER=$(kubectl config view --minify -o jsonpath='{.clusters[0].cluster.server}')
TOKEN=$(kubectl create token cluster-full-access-sa -n rbac --duration=8760h)

cat > cluster-full-access-kubeconfig.yaml <<EOF
apiVersion: v1
kind: Config
current-context: cluster-full-access
clusters:
- cluster:
    server: $API_SERVER
    insecure-skip-tls-verify: true
  name: $CLUSTER_NAME
contexts:
- context:
    cluster: $CLUSTER_NAME
    user: cluster-full-access-sa
  name: cluster-full-access
users:
- name: cluster-full-access-sa
  user:
    token: $TOKEN
EOF
```

Let's test some basic read commands that were not allowed before first:
```sh
kubectl --kubeconfig=cluster-read-only-kubeconfig.yaml auth can-i get pods -n default
kubectl --kubeconfig=cluster-read-only-kubeconfig.yaml auth can-i get pods -n kube-system
```
The result of both of these commands is *yes*, so this is now allowed. We get the same result for the *cluster-full-access-sa* service account:
```sh
kubectl --kubeconfig=cluster-full-access-kubeconfig.yaml auth can-i get pods -n default
kubectl --kubeconfig=cluster-full-access-kubeconfig.yaml auth can-i get pods -n kube-system
```

For the *cluster-read-only-sa* service account it should not be allowed to create `k8s` resources, therefore:
```sh
kubectl --kubeconfig=cluster-read-only-kubeconfig.yaml create clusterrole test-role --verb=get --resource=pods
```
is not allowed:
```sh
Error from server (Forbidden): clusterroles.rbac.authorization.k8s.io is forbidden: User "system:serviceaccount:rbac:cluster-read-only-sa" cannot create resource "clusterroles" in API group "rbac.authorization.k8s.io" at the cluster scope
```

If we run the same for the *cluster-full-access-sa* service account:
```sh
kubectl --kubeconfig=cluster-full-access-kubeconfig.yaml create clusterrole test-role --verb=get --resource=pods
```
, we get:
```sh
clusterrole.rbac.authorization.k8s.io/test-role created
```

## Cleanup

If you followed along, run the commands to clean everything up:
```sh
kubectl delete -f testapp
kubectl delete -f testapp2
kubectl delete namespace rbac
kubectl delete clusterrole cluster-read-only
kubectl delete clusterrole cluster-full-access
kubectl delete clusterrolebinding cluster-read-only-role-binding
kubectl delete clusterrolebinding cluster-full-access-role-binding
kubectl delete clusterrole test-role
```
