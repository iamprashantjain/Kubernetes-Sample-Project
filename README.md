1. Create a simple flask app and test it on local

2. Build a docker image of that flask app
    - `docker build -t kubernetes-test-app:latest .`
    - `docker run -p 5000:5000 kubernetes-test-app:latest`

3. Create deployment.yaml file which is a **instructions file for kubernetes**

3. Install minikube
    - `winget install Kubernetes.minikube`
    - `minikube version`
4. start minikube
    - `minikube start or minikube start --embed-certs`

5. Check minikube status
    - `minikube status`
    - minikube is not production grade -- use it only for testing

6. Verify Kubernetes resources
    - `kubectl get all -A`
    - `kubectl get pods -A`  ---> It will show all components like etcd, scheduler, api etc -- All these components run as microservices
    - Kubernetes runs on multiple docker services
    - `kubectl get nodes -A` --> It will show only control plane
    
7. All images inside cluster
    - `minikube image list`
    - `docker images`

8. Push Docker image to Kubernetes cluster (minikube cluster here)
    - Manually push: `minikube image load kubernetes-test-app:latest`
    - test if loaded: `minikube image list`
    - Usually in CI/CD pipeline, we push docker image to cloud repo like ECR which can be adusted in deployment.yaml whether docker image lives locally or to pull from cloud repo



9. create `deployment.yaml` which will have cluster configuration detailsss

10. To deploy this kubernetes cluster
    - `kubectl apply -f deployment.yaml`
    - It will return 2 messages like below:
        - deployment.apps/kubernetes-test-app created
        - service/kubernetes-test-app created

11. To delete previous kubernetes deployment (in case when we want to update the app version)
    - kubectl delete deployment `kubernetes-test-app`
    - This will only delete deployment, image remains inside the cluster

12. Check which pod this deployment goes into
    - `kubectl get pods -A`
        - It will show 2 deployment of same image bcoz we mentioned 2 replca in the deployment.yaml file
    - `kubectl get nodes -A`

13. If the health of any 1 pod is not good means it stopped working or resources are less then another will be up and running which can be tested by manually deleting 1 pod
    - `kubectl delete pod kubernetes-test-app-74c895fccf-gtsnl`
    - It will immideately spin off a new pod

    ![alt text](image.png)


14. Now, Since our app is deployed in 2 pods inside kubernetes we can use it
    - `minikube service kubernetes-test-app`
    - It will launch the app automatically from inside the pod
    - `minikube dashboard` --> this will open a dashboard in a new pod which shows information of all running instances where we can monitor everything

    ![alt text](image-1.png)



15. To find endpoint details of pods
    - `kubectl get endpoints` & `kubectl get service`
    - ingress: if we want to inject some data that gateway is ingress
    - egress: if we want some output that gateway is egress


16. **How Load Balancing actually happens in Kubernetes?**
    - `kubectl get pods` --> get pods id
    - `kubectl logs -f <pod_id>` --> to check logs
    
    ![alt text](image-2.png)

    - Load is getting balanced between the 2 pods


17. Stop the cluster
    - `minikube stop`