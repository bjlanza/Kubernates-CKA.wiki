Welcome to the Kubernates-CKA wiki!

### Set

```console
gcloud auth login

gcloud config set compute/region us-west1

gcloud config set compute/zone us-west1-c

gcloud config set project my-project
```


### Create a dedicated Virtual Private Cloud (VPC):

```console
gcloud compute networks create kubernetes-cluster --subnetmode custom
```

### Create a subnet in the kubernetes-cluster VPC:

```console
gcloud compute networks subnets create kubernetes \
 --network kubernetes-cluster \
 --range 10.240.0.0/24
```

### Create firewall rules for internal communications:

```console
gcloud compute firewall-rules create \
 kubernetes-cluster-allow-internal \
 --allow tcp,udp,icmp \
 --network kubernetes-cluster \
 --source-ranges 10.240.0.0/24,10.244.0.0/16
```

### Create firewall rules for external communications:   

```console
gcloud compute firewall-rules create \
 kubernetes-cluster-allow-external \
 --allow tcp:22,tcp:6443,icmp \
 --network kubernetes-cluster \
 --source-ranges 0.0.0.0/0

```


 gcloud compute addresses create kubernetes-controller \
 --region $(gcloud config get-value compute/region)