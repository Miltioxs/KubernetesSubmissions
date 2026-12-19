## This directory is the main control to deploy apps with kustomize in local k3d cluster. 

### Deploy logoutput and pingpong apps

1. Create cluster if not exists `k3d cluster create --agents 2 -p 8081:80@loadbalancer --port 8082:30080@agent:0 --k3s-arg '--disable=traefik@server:0'`
2. Enter in logoutput-pingpong directory 
3. Run this command `kubectl apply -k .`
