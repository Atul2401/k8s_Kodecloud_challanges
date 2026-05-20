to solve this we have two approach either we can create it in declarative or imperative ;

1) declarative approach : 

 we will crate this yml and then run kubectl apply -f filename.yml

 apiVersion: v1
kind: Pod
metadata:
  name: pod-httpd
  labels:
    app: httpd_app

spec:
  containers:
    - name: httpd-container
      image: httpd:latest


2) imperative approach : 
 kubectl run pod-httpd \
  --image=httpd:latest \
  --labels="app=httpd_app" \
  --restart=Never \
  --overrides='
{
  "spec": {
    "containers": [
      {
        "name": "httpd-container",
        "image": "httpd:latest"
      }
    ]
  }
}'

------
after this you can run kubect describe pod command to check 
