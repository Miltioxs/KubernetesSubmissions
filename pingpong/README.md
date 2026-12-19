## Ping-pong app

Create cluster `k3d cluster create --port 8082:30080@agent:0 -p 8081:80@loadbalancer --agents 2`

Deploy with `kubectl apply -f manifests`

Enter to ../log_output/ directory and run `kubectl apply -f manifests` 

Go to the Browser and type `http://localhost:8081/pingpong`

### Inspect stored data in postgres 

Execute a temporal pod with psql `kubectl run -it -n exercises --rm --restart=Never --image postgres psql-for-debugging sh`

Connect to postgres db `psql postgres://postgres:<pwd>@postgres-svc:5432/postgres`

`\l              -- list databases`
`\dt             -- list tables`
`\d table_name   -- show a table's columns`
`\q              -- quit`

select table `SELECT * FROM pingpong_counter;`

## Deploy Ping-pong application into GKE. 3.1

1. Create namespace exercises `kubectl create namespace exercises`
2. Deploy manifest `kubectl apply -f manifests`
3. Wait a moment, and then verify all is installed `kubectl get po -nexercises` `kubectl get svc -nexercises`
4. Use the IP of loadbalancer to check de aplication is response as expected `http://<replace with loadbalance-ip>/pingpong`

## 3.4. Rewritten routing - 

### pre instalations required
1. Create cluster `gcloud container clusters create dwk-cluster --zone=europe-north1-b --cluster-version=1.36 --disk-size=32 --num-nodes=4 --machine-type=e2-small`
2. Enable gateway `gcloud container clusters update dwk-cluster --location=europe-north1-b --gateway-api=standard`
3. Create namespace `kubectl create namespace exercises`

### Deploy pingpong app

1. Deploy gateway from /log_output/manifest `kubectl apply -f gateway.yaml`
2. Deploy pigpong app from /pinpgong/ `kubectl apply -f /manifest/`
3. Test from browser http://<gateway-ip>/pingpong 

### Deploy pingpong app with kustomize

- Goto deployapps/logoutput-pingpong and read the instructions