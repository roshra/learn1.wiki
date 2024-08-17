# Deploy the Kubernetes Dashboard

## Deploy the Kubernetes Dashboard
`kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.7.0/aio/deploy/recommended.yaml`

## Create a Service Account and ClusterRoleBinding file "dashboard-adminuser.yaml"
`apiVersion: v1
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
`

## Apply Configuration
`kubectl apply -f dashboard-adminuser.yaml` 

## Obtain Access Token
`kubectl -n kubernetes-dashboard create token admin-user`

## Access the Dashboard via Proxy
`kubectl proxy`

## Dashboard URL 
`http://localhost:8001/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard:/proxy/`