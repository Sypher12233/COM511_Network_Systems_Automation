[Personal Learning Record](../../personal_journal/personal_journal.md) | [Session Notes](../sessions/README.md)

# Session 8

## Topics covered

*What topics were covered in this session*

* Kubernetes basics: running the cluster built into Docker Desktop
* Deployments, ReplicaSets, pods and services, and the basic `kubectl` commands
* How Kubernetes differs from Docker Compose
* Deploying an app from YAML manifests: namespaces, ConfigMaps, scaling, probes and resource limits

## Personal Notes and research following this session

*Which class sessions and personal research refers to technology in this proposal. Link to examples.*

* Session notes: [Session 8 Notes](../../../sessions/session8/docs/sessionNotes.md)
* Beginner tutorial: [k8s-beginner-project](https://github.com/shazforiot/k8s-beginner-project)
* Fuller examples: [learn-kubernetes](https://github.com/tomjosetj31/learn-kubernetes)
* Video used in the lab: [thetips4you Intro to Kubernetes](https://www.youtube.com/watch?v=lluVqhoCChw)

### References for the commands and extra explanations

* [Docker Desktop: Kubernetes](https://docs.docker.com/desktop/use-desktop/kubernetes/): turning on the built-in cluster and choosing kind as the provisioning method
* [kubectl overview](https://kubernetes.io/docs/reference/kubectl/): how `kubectl` finds the cluster through its kubeconfig file, which is why it fell back to `localhost:8080` when there was no cluster
* [`kubectl create deployment`](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_create/kubectl_create_deployment/): makes a Deployment from an image in one command
* [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/): how a Deployment manages a ReplicaSet, which manages the pods
* [ReplicaSet](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/): keeps the set number of pods running, which is why a deleted pod comes back
* [Pods](https://kubernetes.io/docs/concepts/workloads/pods/): the smallest unit Kubernetes runs, one or more containers sharing an IP
* [`kubectl expose`](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_expose/): makes a Service for a Deployment
* [Namespaces](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/): splitting one cluster into separate areas, and why `-n k8s-demo` was needed
* [ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/): config kept outside the image and loaded with `envFrom`
* [`kubectl scale`](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_scale/): changes the number of replicas

## Exercises and results

*What exercises did you complete. What results. Screen shots and notes*

### Exercise 8.1: Kubernetes in Docker Desktop

#### kubectl needs a cluster to talk to

* My first `kubectl create deployment nginx --image=nginx` failed with `dial tcp [::1]:8080: connection refused`. I also tried `docker compose up -d` in the example folder, which failed because there is no compose file there, only a `Dockerfile` and a `k8s` folder of manifests
* I learned that `kubectl` is only a client. It doesn't run anything itself: it sends requests to the cluster's API server. With no cluster set up it has no kubeconfig to read, so it tries `localhost:8080` and nothing is listening. This is like session 2, where `ansible-playbook` was only useful once it had an inventory of machines to reach
* Fix: Docker Desktop > Settings > Kubernetes > **Enable Kubernetes**. It made a one-node cluster called `docker-desktop` using kind, which runs the Kubernetes node itself as a Docker container

![Enabling Kubernetes in Docker Desktop](../images/w8-1-enabling-kubernetes-in-docker.png)

#### One command makes three objects

* With the cluster running, `kubectl create deployment nginx --image=nginx` worked, and `kubectl get pods` showed one nginx pod `Running`
* `kubectl get all` showed what that single command actually made: a **Deployment** (`deployment.apps/nginx`), a **ReplicaSet** (`nginx-7f8fbb96d`) and a **pod** (`nginx-7f8fbb96d-7tnvq`). The names build on each other, so you can see which one owns which
* In sessions 5 and 6, `docker run` gave me one container and that was it. Here I asked for a Deployment and Kubernetes made the layers under it. I learned that you describe what you want and Kubernetes works out the steps to get there

![create deployment, get pods, get all and describe pod](../images/w8-1-kubernetes-deployment-1.png)

#### describe shows what Kubernetes did

* `kubectl describe pod` shows the pod got its own IP (`10.244.0.5`), runs on the node `desktop-control-plane`, and is `Controlled By: ReplicaSet/nginx-7f8fbb96d`
* The **Events** list shows each step in order: the scheduler picked a node, the kubelet pulled the `nginx` image, then created and started the container
* The container runtime is `containerd`, not Docker. Kubernetes runs the same images from Docker Hub, but it doesn't need Docker to run them
* This felt like the healthchecks in session 7: Kubernetes has its own conditions (`Initialized`, `ContainersReady`, `Ready`), and a pod only counts as ready once they are all `True`

![describe pod: conditions and events](../images/w8-1-kubernetes-deployment-2.png)

#### Deleting a pod doesn't get rid of it

* I deleted the pod with `kubectl delete pod nginx-7f8fbb96d-7tnvq`. Straight away `kubectl get pods` showed a new pod, `nginx-7f8fbb96d-c45sg`, already `Running`
* The ReplicaSet wants 1 pod. When the number dropped to 0 it made a new one to match. This is the biggest difference from Docker Compose I found: in session 7, when horizon crashed with exit code 137, it stayed down until I started it again. Kubernetes keeps checking that what is running matches what I asked for and fixes it itself
* The new pod has a different name and would get a new IP, so I learned pods should be treated as disposable. Nothing should rely on one particular pod

#### Services and the browser

* My first `kubectl expose` failed because I typed `--type=loadbalancer`
* `kubectl expose deployment nginx --port=80 --type=LoadBalancer` worked (`service/nginx exposed`)
* Because pods get new IPs when they are replaced, the Service gives one stable address in front of them and sends traffic to whichever pods match the `app=nginx` label. That is why the Service still worked after I deleted the pod

![LoadBalancer typo, expose, then deleting a pod](../images/w8-1-kubectl-pod-autogenerate.png)

* Opening `http://localhost` in the browser showed the **Welcome to nginx!** page, served from inside the cluster

![nginx welcome page](../images/w8-1-nginx-running.png)

#### Kubernetes vs Docker Compose

* **Docker Compose** (sessions 5 to 7): one machine, one YAML file, `up` starts the containers once. If a container dies it stays dead unless a restart policy is set
* **Kubernetes**: built for many machines (nodes). You give it the state you want and its controllers keep checking and fixing the cluster to match. It adds ReplicaSets for self-healing, Services for stable networking and a scheduler to choose where pods run
* For a small lab, Compose is simpler. Kubernetes makes more sense when an app has to stay up across several servers

### Exercise 8.2: Deploying the demo app from manifest files

* This is the fuller example in `sessions/session8/kubernetes-example1`, simplified from the [k8s-beginner-project](https://github.com/shazforiot/k8s-beginner-project). Instead of typing `kubectl` commands, the app is described in YAML files in the `k8s` folder (namespace, configmap, deployment, service and more), and they are applied with `kubectl apply -f`

#### Build and test with Docker first

* `docker build -t k8s-demo-app:latest .` built the Node.js app from the `Dockerfile`, then `docker run -p 3000:3000 k8s-demo-app:latest` ran it, and `http://localhost:3000` showed the **K8s Demo App** page
* This is the same build and run I did in sessions 5 and 6. I learned it is worth checking the image works as a single container first: if it breaks later in Kubernetes, I know the problem is in the manifests and not the app
* The app prints `/health` and `/ready` URLs when it starts. I didn't think much of these until I read `deployment.yaml` (see below)
* The Dockerfile makes a `nodejs` user with ID `1001` and runs the app as that user, not root

![Building and running the demo app with Docker](../images/w8-2-building-the-demo-app-docker.png)

#### Applying the manifests

* My first three `kubectl apply` attempts failed with `the path ... does not exist`. I had typed `namespace.yml`, but the file is `namespace.yaml`, and I was already inside the `k8s` folder, so `k8s/namespace.yml` was wrong twice over. `kubectl` needs the exact file name, relative to the folder you're in
* `namespace.yaml`, `deployment.yaml` and `service.yaml` then applied fine, and `kubectl get all -n k8s-demo` showed the Deployment, its ReplicaSet, 3 pods and a `LoadBalancer` service
* Later, `kubectl get pods` said `No resources found in default namespace`. The app is in its own namespace, `k8s-demo`, so every command needs `-n k8s-demo`. In 8.1 nginx went into `default`. I learned namespaces keep apps apart in one cluster, a bit like each Compose project getting its own network in session 7

#### Pods stuck on CreateContainerConfigError

* All 3 pods showed `0/1` and `CreateContainerConfigError`, and the Deployment showed `0/3` available
* `deployment.yaml` loads the app's environment variables from a ConfigMap called `app-config` (`envFrom: configMapRef`). I skipped `configmap.yaml`, so the ConfigMap didn't exist and Kubernetes refused to create the containers. The image was fine (it ran in Docker), so it was the setup around it that was missing
* I learned the manifests depend on each other and the README lists them in order for a reason. Applying the whole folder with `kubectl apply -f .` would avoid missing one. The folder also has `kustomization.yaml`, which lists the files to apply together with `kubectl apply -k .`
* This is like Docker Compose secrets in session 7: config is kept apart from the image, so the same image can run with different settings, but it has to be there before the container starts
* Fix: `kubectl apply -f configmap.yaml`, after which the ReplicaSet should create the containers without needing anything else. I did not apply it in the lab, so the pods are not shown running

![Applying the manifests and pods stuck on CreateContainerConfigError](../images/w8-2-deploying-the-to-kubernets.png)

#### Scaling copies the problem

* `kubectl scale deployment k8s-demo-app -n k8s-demo --replicas=5` worked straight away: `kubectl get pods -n k8s-demo -o wide` showed 5 pods, each with its own IP on `desktop-control-plane`
* But the 2 new pods had the same `CreateContainerConfigError`. Scaling just makes more copies of the pod template, so a broken template gives more broken pods
* In 8.1, the ReplicaSet bringing back a deleted pod looked like it fixes everything. Here I learned it only keeps the **number** of pods I asked for. It can't fix a mistake in the config. That's down to me

#### EXTERNAL-IP stuck on pending

* `kubectl get svc -n k8s-demo` kept showing `EXTERNAL-IP <pending>`, even though the comment in the README said to use the external IP on port 80
* A `LoadBalancer` service asks the platform to give it an external load balancer. On a cloud provider that happens automatically, but a local one-node cluster has nothing to hand out an IP, so it stays pending. The `80:31842/TCP` shows Kubernetes also opened a NodePort, but that is on the node container, not on my PC
* Even with an IP, the service only sends traffic to pods that pass their readiness check, and none were ready

![Scaling to 5 replicas and the pending EXTERNAL-IP](../images/w8-2-kubectl-scalling.png)

#### What the deployment file taught me

* `replicas: 3` is why 3 pods started without me asking, so the file sets the starting state that `kubectl scale` changed
* **Probes**: a `livenessProbe` calls `/health` and restarts the container if it fails, and a `readinessProbe` calls `/ready` and keeps the pod out of the service until it passes. These are the URLs the app printed in Docker. It's the same idea as the Compose healthcheck in session 7, but Kubernetes acts on it too (restarting or removing pods) instead of just showing `unhealthy`
* **Resources**: each container asks for a small amount of memory and CPU and is limited to 128Mi. After horizon was killed with exit code 137 in session 7, I can see why the file comments call these limits important: they stop one app from using up the node
* **Security**: `runAsNonRoot` and `runAsUser: 1001` match the user made in the Dockerfile, so Kubernetes checks the container isn't running as root
* **Rolling updates**: `maxUnavailable: 0` and `maxSurge: 1` mean a new version starts one pod at a time and doesn't take an old pod away until the new one is ready, so the app stays up during an update

## Summary of learning

*What did you learn through these exercises*

* `kubectl` is just a client for the cluster's API. With no cluster it fails trying to connect to `localhost:8080`
* Docker Desktop can run a one-node Kubernetes cluster using kind
* A Deployment manages a ReplicaSet, and the ReplicaSet manages the pods. One `create deployment` command makes all three
* `kubectl get all` shows the layers, and `kubectl describe` shows the events behind each object
* Kubernetes is declarative: if a pod is deleted, the ReplicaSet makes a new one straight away
* Pods are disposable and get new names and IPs, so a Service gives them one stable address
* Service types are case sensitive (`LoadBalancer`, not `loadbalancer`)
* Compose starts containers once on one host. Kubernetes keeps checking and fixing the system across many hosts
* Check the image works with plain Docker before deploying it, so problems can be narrowed down to the app or to the manifests
* Manifest files depend on each other: a missing ConfigMap stops the containers being created at all (`CreateContainerConfigError`)
* Apps can sit in their own namespace, so commands need `-n` or they look in `default`
* Scaling copies the pod template, so it multiplies mistakes as well as capacity
* A `LoadBalancer` service needs a platform that hands out external IPs; on a local cluster it stays `<pending>`
* A deployment file can hold the whole running setup: replica count, health probes, resource limits, the non-root user and how updates roll out
