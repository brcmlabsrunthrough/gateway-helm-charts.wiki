This release does currently not include cert-manager or Weave Flux (GitOps).

This is a fork of the [Gateway Helm Chart Repository](https://github.com/CAAPIM/gateway-helm-charts) that is pre-configured to run on Minikube. The cluster name is minikube with a sub-domain of test.com. 

# CICD Stack
![](https://raw.githubusercontent.com/CAAPIM/APIM-Gateway-Developer-Tools/master/images/deploy_ci.png)

# Getting Started

1. Start by forking this repository
2. Clone the repo to your local machine
* `git clone https://github.com/brcmlabsrunthrough/gateway-helm-charts.git`
* `cd gateway-helm-charts`
3. Navigate into the minikube folder and run restart.sh - this installs minikube with some pre-configured parameters

>The following will need to be added to your hosts file.
* `minikube ip ==> outputs something like 192.168.99.109`
* `<minikube ip> jenkins.test.com nexus.test.com docker.test.com kibana.test.com grafana.test.com`

4. Install Helm - https://helm.sh/docs/using_helm/#installing-helm

* Create a cluster role    => `kubectl apply -f https://caapimci.s3-eu-west-1.amazonaws.com/clusterrole.yaml`
* Create a service account => `kubectl create serviceaccount -n kube-system tiller`
* Create role binding      => `kubectl create clusterrolebinding tiller-cluster-rule --clusterrole=cluster-admin --serviceaccount=kube-system:tiller`
* Initialize Helm.         => `helm init --service-account tiller --override spec.selector.matchLabels.'name'='tiller',spec.selector.matchLabels.'app'='helm' --output yaml | sed 's@apiVersion: extensions/v1beta1@apiVersion: apps/v1@' | kubectl apply -f -`

4. In a terminal/command prompt navigate into charts and run the following commands to create the CICD run time services

## Jenkins, Nexus
* `helm dep build apim-gw-cicd`
* `helm install apim-gw-cicd --name apim-gw-cicd -f override.yaml`

# Service Metrics Stack
![](https://raw.githubusercontent.com/CAAPIM/APIM-Gateway-Developer-Tools/master/images/logs_metrics_ra.png)

## InfluxDB and Grafana
* `helm dep build apim-service-metrics-runtime`
* `helm install apim-service-metrics-runtime --name apim-service-metrics-runtime -f override.yaml`

## Elasticsearch and Kibana
* `helm dep build apim-logs-runtime`
* `helm install --name apim-logs-runtime-elasticsearch-client elastic/elasticsearch --version 6.6.0-alpha1 --set clusterName=apim-logs-runtime --set nodeGroup=elasticsearch-client --set replicas=1 --set minimumMasterNodes=1 --set resources.requests.memory=1Gi --set volumeClaimTemplate.resources.requests.storage=10Gi`
* `helm install apim-logs-runtime --name=apim-logs-runtime -f override.yaml`

## Filebeat - Forwards logs to Elasticsearch
* `helm dep build apim-logs-shipper`
* `helm install apim-logs-shipper --name=apim-logs-shipper`

# Deploying an Ephemeral Gateway

## Manual Process
* Start by cloning this repository -> 
[https://github.com/CAAPIM/ephemeral-gateway-skeleton-repo](https://github.com/CAAPIM/ephemeral-gateway-skeleton-repo)

* Follow this guid to configure it -> [https://github.com/CAAPIM/gateway-developer-skeleton-repo/wiki/Configure-Gateway-Skeleton-Repo](https://github.com/CAAPIM/gateway-developer-skeleton-repo/wiki/Configure-Gateway-Skeleton-Repo)

## Pre-configured Repository (fork or clone)
* `git clone https://github.com/brcmlabsrunthrough/ephemeral-gateway-skeleton-repo.git`
* `cd ephemeral-gateway-skeleton-repo` or open the folder in and IDE (i.e. VS Code)
* Load a valid API Gateway v9.* called 'license.xml' into /docker

### Configure Jenkins UI
* [https://github.com/CAAPIM/gateway-helm-charts/wiki/Install-Instructions#configure-jenkins-ui](https://github.com/CAAPIM/gateway-helm-charts/wiki/Install-Instructions#configure-jenkins-ui)

## Once you've configured your ephemeral gateway repository and have Jenkins setup then simply deploy the Gateway Helm chart

* `helm dep build gateway`
* `helm install gateway --name=gateway`

## All done!

What you should have is a basic ephemeral environment that isn't automated. You can inspect the status of your deployments using kubectl and helm. Once all is up you can your Gateway services and view logs and metrics via Grafana and Kibana.

This guide may be updated in the future with additional tools included.










