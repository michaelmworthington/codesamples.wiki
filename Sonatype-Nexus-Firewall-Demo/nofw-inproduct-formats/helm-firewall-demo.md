# Introduction

This page walks through the steps to set up NXRM and a TODO Docker container 
to test TODO Firewall using [https://kubernetes-charts.storage.googleapis.com/](https://kubernetes-charts.storage.googleapis.com/)

See the official docs at 
[https://help.sonatype.com/repomanager3/formats/helm-repositories](https://help.sonatype.com/repomanager3/formats/helm-repositories)

# Table of Contents

* [Prerequisites](#prerequisites)
* [Step 1. Create a new Proxy Repository in NXRM](#step1)
* [Step 2. Enable Firewall for the New Proxy Repo](#step2)
* [Step 3. Run Docker Image for the Dependency Manager](#step3)
* [Step 4. Set the environment to download packages from NXRM](#step4)
* [Step 5. Install a package](#step5)
* [Step 6. Browse NXRM to view it](#step6)
* [Step 7. View the Firewall Report](#step7)
* [Step 8. Test Quarantine](#step8)
* [Step 9. Notes](#step9)

# Prerequisites

* IQ Server installed and running
* NXRM 3 installed and running and configured with the IQ Server
* Docker for Mac installed and running

<a name="step1" />

# Step 1. Create a new Proxy Repository in NXRM

Use [https://kubernetes-charts.storage.googleapis.com/](https://kubernetes-charts.storage.googleapis.com/) as the Remote URL.
Accept default values for the remainder of the settings.

[[images/helm-fw-demo-1-create-repo.png]]


<a name="step2" />

# Step 2. Enable Firewall for the New Proxy Repo

[[images/helm-fw-demo-2-enable-firewall.png]]

<a name="step3" />

# Step 3. Run the Docker Image in Interactive Mode

    docker run -it --rm dtzar/helm-kubectl

> unlike the centos image used in the [Yum Firewall Demo](yum-firewall-demo), 
> this image runs the 'TODO' command when starting the container, rather 
> than plain 'bash'. since i want to run a couple TODO commands, 
> force docker to run bash.
  
<a name="step4" />

# Step 4. Use the helm command line to set up the repo sources

    helm repo add nexusrepo http://host.docker.internal:8083/nexus/repository/helm-kubernetes-charts.storage.googleapis.com/ --username admin --password admin123

<a name="step5" />

# Step 5. Use helm to Install a package

    helm fetch nexusrepo/mysql

Observe the inbound requests to NXRM in the **request.log** file:

    172.19.0.1 - admin [13/Nov/2020:00:58:09 -0500] "GET /nexus/repository/helm-kubernetes-charts.storage.googleapis.com/index.yaml HTTP/1.1" 200 - 8370715 9620 "Helm/3.4.0" [qtp493982847-365] host=host.docker.internal:8083 forwarded-proto=- forwarded-host=- forwarded-port=- forwarded-server=- "new-forwarded=-" "RUT=-" "foo=-"
    172.19.0.1 - admin [13/Nov/2020:00:59:41 -0500] "GET /nexus/repository/helm-kubernetes-charts.storage.googleapis.com/mysql-1.6.8.tgz HTTP/1.1" 200 - 11597 10463 "Helm/3.4.0" [qtp493982847-292] host=host.docker.internal:8083 forwarded-proto=- forwarded-host=- forwarded-port=- forwarded-server=- "new-forwarded=-" "RUT=-" "foo=-"

<a name="step6" />

# Step 6. Browse the Proxy Repo

[[images/helm-fw-demo-6-browse-repo.png]]

<a name="step7" />

# Step 7. Go to the Firewall Report

Repo List

[[images/helm-fw-demo-7a-repo-list.png]]
  
IQ Server Report
  
[[images/helm-fw-demo-7b-iq-report.png]]  


<a name="step8" />

# Step 8. Test Quarantine

| Not Supported |
| --- |
  
<a name="step9" />

# Step 9. Notes

## The NXRM Tree View shows the Quarantined component:

| Not Supported |
| --- |

## You can view the component information panel (CIP) right in NXRM

| Not supported |
| --- |

[[images/helm-fw-demo-9c-tree-view-cip.png]]  
  
