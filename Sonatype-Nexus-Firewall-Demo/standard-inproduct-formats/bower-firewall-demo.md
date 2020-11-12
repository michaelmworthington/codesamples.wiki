# Introduction

This page walks through the steps to set up NXRM and a NodeJS Docker container 
to test Bower Firewall using [https://registry.bower.io](https://registry.bower.io)

See the official docs at 
[https://help.sonatype.com/repomanager3/formats/bower-repositories](https://help.sonatype.com/repomanager3/formats/bower-repositories)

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

Use [https://registry.bower.io](https://registry.bower.io) as the Remote URL.
Accept default values for the remainder of the settings.

[[images/bower-fw-demo-1-create-repo.png]]


<a name="step2" />

# Step 2. Enable Firewall for the New Proxy Repo

[[images/bower-fw-demo-2-enable-firewall.png]]

<a name="step3" />

# Step 3. Run the Docker Image in Interactive Mode

    docker run -it --rm node bash

> unlike the centos image used in the [Yum Firewall Demo](yum-firewall-demo), 
> this image runs the 'maven' command when starting the container, rather 
> than plain 'bash'. since i want to run a couple maven commands, 
> force docker to run bash.
  
<a name="step4" />

# Step 4. Use the command line to set up the repo sources

    cd /tmp
    npm install -g bower 
    npm install -g bower-nexus3-resolver

Create ~/.bowerrc with the following contents:

    {
       "registry" : {
        "search" : [ "http://host.docker.internal:8083/nexus/repository/bower-public" ]
       },
       "resolvers" : [ "bower-nexus3-resolver" ]
    }

<a name="step5" />

# Step 5. Use bower to Install a package

    bower --allow-root install jquery

[[images/bower-fw-demo-5-install-package.png]]

Observe the inbound requests to NXRM in the **request.log** file:

    172.18.0.1 - - [10/Nov/2020:16:35:20 -0500] "GET /nexus/repository/bower-public/packages/jquery HTTP/1.1" 200 - 101 326 "node/v15.1.0 linux x64" [qtp15707558-368] host=host.docker.internal:8083 forwarded-proto=- forwarded-host=- forwarded-port=- forwarded-server=- "new-forwarded=-" "RUT=-" "foo=-"
    172.18.0.1 - - [10/Nov/2020:16:35:20 -0500] "GET /nexus/repository/bower-public/jquery/versions.json HTTP/1.1" 200 - 1416 370 "-" [qtp15707558-368] host=host.docker.internal:8083 forwarded-proto=- forwarded-host=- forwarded-port=- forwarded-server=- "new-forwarded=-" "RUT=-" "foo=-"
    172.18.0.1 - - [10/Nov/2020:16:35:23 -0500] "GET /nexus/repository/bower-public/jquery/3.5.1/package.tar.gz HTTP/1.1" 200 - 434402 2248 "-" [qtp15707558-368] host=host.docker.internal:8083 forwarded-proto=- forwarded-host=- forwarded-port=- forwarded-server=- "new-forwarded=-" "RUT=-" "foo=-"

<a name="step6" />

# Step 6. Browse the Proxy Repo

[[images/bower-fw-demo-6-browse-repo.png]]

<a name="step7" />

# Step 7. Go to the Firewall Report

Repo List

[[images/bower-fw-demo-7a-repo-list.png]]
  
IQ Server Report
  
[[images/bower-fw-demo-7b-iq-report.png]]  


<a name="step8" />

# Step 8. Test Quarantine

> jquery 3.0.0-rc1 has [CVE-2016-10707](http://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2016-10707) with CVSS 7.5,
> so you'll need to have Quarantine enabled in the capability you created in step 2 and Proxy=Fail 
> in your **Security-High** policy in IQ Server

    bower --allow-root install jquery#3.0.0-rc1

Console Output
  
[[images/bower-fw-demo-8a-console-output.png]]  
  
Repo List
  
[[images/bower-fw-demo-8b-repo-list.png]]  
  
IQ Server Report
  
[[images/bower-fw-demo-8c-iq-report.png]]  
  
<a name="step9" />

# Step 9. Notes

## The NXRM Tree View shows the Quarantined component:

You can reproduce the 403 - Quarantined error by clicking on the "Path" link:
[http://host.docker.internal:8083/nexus/repository/bower-registry.bower.io-proxy/jquery/3.0.0-rc1/package.tar.gz](http://host.docker.internal:8083/nexus/repository/bower-registry.bower.io-proxy/jquery/3.0.0-rc1/package.tar.gz)
  
[[images/bower-fw-demo-9a-tree-view.png]]  
  
[[images/bower-fw-demo-9b-quarantine.png]]  

## You can view the component information panel (CIP) right in NXRM

| Not supported |
| --- |

[[images/bower-fw-demo-9c-tree-view-cip.png]]  
  
