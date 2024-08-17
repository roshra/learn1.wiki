# Deploy the Kubernetes Dashboard

## Deploy k8s Dashboard
<pre><code>kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.7.0/aio/deploy/recommended.yaml</code></pre>

## Create Service Account and ClusterRoleBinding file "dashboard-adminuser.yaml"
<pre><code>
apiVersion: v1
kind: ServiceAccount
metadata:
  name: admin-user
  namespace: kubernetes-dashboard
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: admin-user
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-admin
subjects:
  - kind: ServiceAccount
    name: admin-user
    namespace: kubernetes-dashboard
</code></pre>

## Apply Configuration
<pre><code>kubectl apply -f dashboard-adminuser.yaml</code></pre>

## Obtain Access Token
<pre><code>kubectl -n kubernetes-dashboard create token admin-user</code></pre>


## Access the Dashboard via Proxy
<pre><code>kubectl proxy</code></pre>


## Dashboard URL 
<pre><code>http://localhost:8001/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard:/proxy/</code></pre>

