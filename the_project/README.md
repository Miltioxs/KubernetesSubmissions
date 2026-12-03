## TODO app

Create cluster `k3d cluster create --port 8082:30080@agent:0 -p 8081:80@loadbalancer --agents 2`

Deploy with `kubectl apply -f manifests`

### Deploy 

Deploy project namespace `kubectl apply -f ../namespaces/manifests`

Deploy pvc and pv `kubectl apply -f ../local_storage/manifests`

Deploy todo-app ingress `kubectl apply -f manifests`

Deploy todo app `kubectl apply -f todo-app/manifests`

Deploy todo backend `kubectl apply -f todo-backend/manifests`

Go to the Browser and type `http://localhost:8081/`

## 3.5. The project, step 14

### required pre instalations 
1. Create cluster `gcloud container clusters create dwk-cluster --zone=europe-north1-b --cluster-version=1.36 --disk-size=32 --num-nodes=4 --machine-type=e2-small`
2. Enable gateway `gcloud container clusters update dwk-cluster --location=europe-north1-b --gateway-api=standard`

### Deploy todo app using Kustomize
1. apply from /the_project `kubectl apply -k .`