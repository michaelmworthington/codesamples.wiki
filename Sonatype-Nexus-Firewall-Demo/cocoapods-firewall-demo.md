# Introduction

This page walks through the steps to set up NXRM and a Docker container 
to test Cocoapods Firewall using [https://cdn.cocoapods.org](https://cdn.cocoapods.org/)

| CocoaPods support in NXRM3 was added in 3.19. |
| --- |

See the official docs at 
[https://help.sonatype.com/repomanager3/formats/cocoapods-repositories](https://help.sonatype.com/repomanager3/formats/cocoapods-repositories)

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

Use [https://cdn.cocoapods.org](https://cdn.cocoapods.org/) as the Remote URL. 
Accept default values for the remainder of the settings.

[[images/cocoapods-fw-demo-1-create-repo.png]]


<a name="step2" />

# Step 2. Enable Firewall for the New Proxy Repo

[[images/cocoapods-fw-demo-2-enable-firewall.png]]

<a name="step3" />

# Step 3. Run the Docker Image in Interactive Mode

## First, set up a local project

Cocoapods relies on the host xcode, and is not fully featured when running 
from docker. To make things easier for this demo, just git clone a Swift project
to your laptop and bind mount it to the docker container

    git clone https://github.com/jose-ibanez/CocoaPodsExample
    
Make the **Podfile** look like 
https://help.sonatype.com/repomanager3/formats/cocoapods-repositories#CocoaPodsRepositories-ConfigureCocoaPodsclient. 
Optionally, find and add more Pods  

## Now, Start Docker

This will create a shell (you need the -it) running in a container 
named "go-proxy-demo" based on the default [golang](https://hub.docker.com/_/golang) 
image from Docker Hub. When you exit the shell, the container will be removed (--rm)

    docker run -it --rm -v `pwd`:/project gaetan/cocoapods:1.7.2


<a name="step4" />

# Step 4. Set Podfile so that Cocoapods will download dependencies from NXRM

Ensre this line is in your **Podfile**

    source 'https://host.docker.internal:8413/repository/cocoapods.org-proxy/'

<a name="step5" />

# Step 5. Use Pod to install some packages

First, you need to set HTTPS. 
> CocoaPods requires HTTPS. If you are using a self signed certificate in NXRM, you may need to set curl to ignore SSL validation

    echo "--insecure" > ~/.curlrc

Then run **pod install**

    cd /project
    pod install

[[images/cocoapods-fw-demo-5-console-output.png]]


<a name="step6" />

# Step 6. Browse the Proxy Repo

[[images/cocoapods-fw-demo-6-browse-repo.png]]

<a name="step7" />

# Step 7. Go to the Firewall Report

Repo List

[[images/cocoapods-fw-demo-7a-repo-list.png]]
  
IQ Server Report

| CocoaPods Firewall added in IQ Server [Release 91](https://help.sonatype.com/iqserver/product-information/release-notes#ReleaseNotes-Release91(May2020): |
| ----- |
| NOTE: as part of the "Standard" OSS Index support, only components with Security vulnerabilities will be counted as identified components. All others will return coordinate information, but are not identified by Sonatype, and do not have a Package URL. |
  
[[images/cocoapods-fw-demo-7b-iq-report.png]]  


<a name="step8" />

# Step 8. Test Quarantine

> libpng has [CVE-2018-14550](http://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-14550) (cvss 8.8),
> so you'll need to have Quarantine enabled in the capability you created in step 2 and Proxy=Fail 
> in your **Security-High** policy in IQ Server

Add the following dependency to your **Podfile**

    pod 'libpng', '~>1.6.35'
    
rerun **pod install**

    pod install
    
[[images/cocoapods-fw-demo-8a-console-output1.png]]

Repo List
  
[[images/cocoapods-fw-demo-8b-repo-list.png]]  
  
IQ Server Report
  
[[images/cocoapods-fw-demo-8c-iq-report.png]]  
  
<a name="step9" />

# Step 9. Notes

## The NXRM Tree View shows the Quarantined component:

You can reproduce the 403 - Quarantined error by clicking on the "Path" link:
[https://host.docker.internal:8413/repository/cocoapods.org-proxy/pods/libpng/1.6.35/v1.6.35.tar.gz](https://host.docker.internal:8413/repository/cocoapods.org-proxy/pods/libpng/1.6.35/v1.6.35.tar.gz)
  
[[images/cocoapods-fw-demo-9a-tree-view.png]]  
  
[[images/cocoapods-fw-demo-9b-quarantine.png]]  

## As of 3.28, the CIP is not supported in NXRM for Cocoapods

| Not supported |
| --- |

[[images/cocoapods-fw-demo-9c-tree-view-cip.png]]  
  
