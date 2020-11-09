# Introduction

This page walks through the steps to set up NXRM and a Ubuntu Docker container 
to test Apt Firewall using [http://archive.ubuntu.com/ubuntu/](http://archive.ubuntu.com/ubuntu/)

See the official docs at 
[https://help.sonatype.com/repomanager3/formats/apt-repositories](https://help.sonatype.com/repomanager3/formats/apt-repositories)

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

Use [http://archive.ubuntu.com/ubuntu/](http://archive.ubuntu.com/ubuntu/) as the Remote URL.
Set the distribution to "bionic"

[[images/apt-fw-demo-1-create-repo.png]]


<a name="step2" />

# Step 2. Enable Firewall for the New Proxy Repo

[[images/apt-fw-demo-2-enable-firewall.png]]

<a name="step3" />

# Step 3. Run the Docker Image in Interactive Mode

    docker run -it --rm ubuntu:bionic

<a name="step4" />

# Step 4. Clear the default Apt sources and add the apt repo for NXRM

    rm /etc/apt/sources.list
    rm -f /var/lib/apt/lists/*
    echo deb http://host.docker.internal:8083/nexus/repository/apt-ubuntu.com-proxy/ bionic main > /etc/apt/sources.list
    apt-get update

<a name="step5" />

# Step 5. Use apt-get to Install a package

    apt-get instal vim

[[images/apt-fw-demo-5-install-package.png]]

<a name="step6" />

# Step 6. Browse the Proxy Repo

[[images/apt-fw-demo-6-browse-repo.png]]

<a name="step7" />

# Step 7. Go to the Firewall Report

Repo List

[[images/apt-fw-demo-7a-repo-list.png]]
  
IQ Server Report

| Not Supported |
| --- |
  
[[images/apt-fw-demo-7b-iq-report.png]]  


<a name="step8" />

# Step 8. Test Quarantine

| Not Supported |
| --- |

<a name="step9" />

# Step 9. Notes

## You can view the component information panel (CIP) right in NXRM

[[images/apt-fw-demo-9c-tree-view-cip.png]]  
  
