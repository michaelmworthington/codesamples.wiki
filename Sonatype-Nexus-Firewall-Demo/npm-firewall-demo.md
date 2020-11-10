# Introduction

This page walks through the steps to set up NXRM and a NodeJS Docker container 
to test npm Firewall using [https://registry.npmjs.org](https://registry.npmjs.org)

See the official docs at 
[https://help.sonatype.com/repomanager3/formats/npm-registry](https://help.sonatype.com/repomanager3/formats/npm-registry)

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

Use [https://registry.npmjs.org](https://registry.npmjs.org) as the Remote URL.
Accept default values for the remainder of the settings.

[[images/npm-fw-demo-1-create-repo.png]]


<a name="step2" />

# Step 2. Enable Firewall for the New Proxy Repo

[[images/npm-fw-demo-2-enable-firewall.png]]

<a name="step3" />

# Step 3. Run the Docker Image in Interactive Mode

    docker run -it --rm node bash

> unlike the centos image used in the [Yum Firewall Demo](yum-firewall-demo), 
> this image runs the 'maven' command when starting the container, rather 
> than plain 'bash'. since i want to run a couple maven commands, 
> force docker to run bash.
  
<a name="step4" />

# Step 4. Use the command line to set up the repo sources

    npm config set registry http://host.docker.internal:8083/nexus/repository/npm-public/

<a name="step5" />

# Step 5. Use npm to Install a package

    cd /tmp
    npm --loglevel http install lodash

[[images/npm-fw-demo-5-install-package.png]]

Observe the inbound requests to NXRM in the **request.log** file:

    172.18.0.1 - - [10/Nov/2020:15:58:51 -0500] "GET /nexus/repository/npm-public/lodash HTTP/1.1" 200 - 210629 49 "npm/7.0.8 node/v15.1.0 linux x64" [qtp15707558-47] host=host.docker.internal:8083 forwarded-proto=- forwarded-host=- forwarded-port=- forwarded-server=- "new-forwarded=-" "RUT=-" "foo=-"
    172.18.0.1 - - [10/Nov/2020:15:58:51 -0500] "POST /nexus/repository/npm-public/-/npm/v1/security/advisories/bulk HTTP/1.1" 400 42 2064 5 "npm/7.0.8 node/v15.1.0 linux x64" [qtp15707558-281] host=host.docker.internal:8083 forwarded-proto=- forwarded-host=- forwarded-port=- forwarded-server=- "new-forwarded=-" "RUT=-" "foo=-"
    172.18.0.1 - - [10/Nov/2020:15:58:51 -0500] "POST /nexus/repository/npm-public/-/npm/v1/security/audits/quick HTTP/1.1" 200 310 210 8 "npm/7.0.8 node/v15.1.0 linux x64" [qtp15707558-281] host=host.docker.internal:8083 forwarded-proto=- forwarded-host=- forwarded-port=- forwarded-server=- "new-forwarded=-" "RUT=-" "foo=-"
    172.18.0.1 - - [10/Nov/2020:15:58:51 -0500] "GET /nexus/repository/npm-public/lodash/-/lodash-4.17.20.tgz HTTP/1.1" 200 - 316680 27 "npm/7.0.8 node/v15.1.0 linux x64" [qtp15707558-47] host=host.docker.internal:8083 forwarded-proto=- forwarded-host=- forwarded-port=- forwarded-server=- "new-forwarded=-" "RUT=-" "foo=-"

<a name="step6" />

# Step 6. Browse the Proxy Repo

[[images/npm-fw-demo-6-browse-repo.png]]

<a name="step7" />

# Step 7. Go to the Firewall Report

Repo List

[[images/npm-fw-demo-7a-repo-list.png]]
  
IQ Server Report
  
[[images/npm-fw-demo-7b-iq-report.png]]  


<a name="step8" />

# Step 8. Test Quarantine

> execa 1.0.0 has [SONATYPE-2019-0206](https://my.sonatype.com/nexus-intelligence/sonatype-2019-0206) with CVSS 9.8,
> so you'll need to have Quarantine enabled in the capability you created in step 2 and Proxy=Fail 
> in your **Security-Critical** policy in IQ Server

    npm --loglevel http install execa@1.0.0

Console Output
  
[[images/npm-fw-demo-8a-console-output.png]]  
  
Repo List
  
[[images/npm-fw-demo-8b-repo-list.png]]  
  
IQ Server Report
  
[[images/npm-fw-demo-8c-iq-report.png]]  
  
<a name="step9" />

# Step 9. Notes

## The NXRM Tree View shows the Quarantined component:

You can reproduce the 403 - Quarantined error by clicking on the "Path" link: [http://host.docker.internal:8081/repository/TODO-proxy/packages/django/1.6/Django-1.6-py2.py3-none-any.whl](http://host.docker.internal:8081/repository/TODO-proxy/packages/django/1.6/Django-1.6-py2.py3-none-any.whl)
  
[[images/npm-fw-demo-9a-tree-view.png]]  
  
[[images/npm-fw-demo-9b-quarantine.png]]  

## You can view the component information panel (CIP) right in NXRM

[[images/npm-fw-demo-9c-tree-view-cip.png]]  
  
