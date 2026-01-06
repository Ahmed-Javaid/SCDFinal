kubectl create namespace i222530-mern-app
Creates the namespace for isolating MERN app resources

kubectl apply -f namespace.yml
Applies the namespace manifest

kubectl apply -f mongodb-pvc.yml
Creates persistent volume claim for MongoDB data storage

kubectl apply -f mongodb-deployment.yml
Deploys MongoDB with persistent storage and ClusterIP service

kubectl apply -f backend-deployment.yml
Deploys backend with 2 replicas and NodePort service on port 30300

kubectl apply -f frontend-deployment.yml
Deploys frontend with 2 replicas and NodePort service on port 30173

kubectl get all -n i222530-mern-app
Lists all resources in the namespace

kubectl get pvc -n i222530-mern-app
Shows persistent volume claim status for MongoDB

kubectl create namespace i222530-mern-app
kubectl apply -f namespace.yml
kubectl apply -f mongodb-pvc.yml
kubectl apply -f mongodb-deployment.yml
kubectl apply -f backend-deployment.yml
kubectl apply -f frontend-deployment.yml