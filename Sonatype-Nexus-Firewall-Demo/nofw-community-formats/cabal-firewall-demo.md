# Introduction

This page walks through the steps to set up NXRM and a Haskell Docker container 
to test Cabal Firewall using [http://hackage.haskell.org/](http://hackage.haskell.org/)

See the community docs at 
[https://github.com/sonatype-nexus-community/nexus-repository-cabal](https://github.com/sonatype-nexus-community/nexus-repository-cabal)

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

Use [http://hackage.haskell.org/](http://hackage.haskell.org/) as the Remote URL.
Accept default values for the remainder of the settings.

[[images/cabal-fw-demo-1-create-repo.png]]


<a name="step2" />

# Step 2. Enable Firewall for the New Proxy Repo

[[images/cabal-fw-demo-2-enable-firewall.png]]

<a name="step3" />

# Step 3. Run the Docker Image in Interactive Mode

    docker run -it --rm haskell bash

> unlike the centos image used in the [Yum Firewall Demo](yum-firewall-demo), 
> this image runs the 'maven' command when starting the container, rather 
> than plain 'bash'. since i want to run a couple maven commands, 
> force docker to run bash.

<a name="step4" />

# Step 4. Use the cabal command line to set up the repo sources

First run `cabal user-config update` to create the config file. Then update `~/.cabal/config` to

    repository cabal-hackage.haskell.org-proxy
       url: http://host.docker.internal:8081/repository/cabal-hackage.haskell.org-proxy/
       -- secure: False
       -- root-keys:
       -- key-threshold: 3
       
TIP: if needed, install `vim`

    apt-get update
    apt-get install vim

<a name="step5" />

# Step 5. Use cabal to Install a package

    mkdir testproject 
    cd testproject
    cabal update
    cabal install titlecase

[[images/cabal-fw-demo-5-install-package.png]]

Observe the inbound requests to NXRM in the **request.log** file:

    172.17.0.1 - - [12/Nov/2020:15:49:16 +0000] "GET /repository/cabal-hackage.haskell.org-proxy/00-index.tar.gz HTTP/1.1" 200 - 21342857 3956 "cabal-install/3.2.0.0 (linux; x86_64)" [qtp553156788-50]
    172.17.0.1 - - [12/Nov/2020:15:49:41 +0000] "GET /repository/cabal-hackage.haskell.org-proxy/package/titlecase-1.0.1.tar.gz HTTP/1.1" 200 - 5210 798 "cabal-install/3.2.0.0 (linux; x86_64)" [qtp553156788-50]

<a name="step6" />

# Step 6. Browse the Proxy Repo

[[images/cabal-fw-demo-6-browse-repo.png]]

<a name="step7" />

# Step 7. Go to the Firewall Report

Repo List

[[images/cabal-fw-demo-7a-repo-list.png]]
  
IQ Server Report
  
[[images/cabal-fw-demo-7b-iq-report.png]]  


<a name="step8" />

# Step 8. Test Quarantine

| Not Supported |
| --- |

  
<a name="step9" />

# Step 9. Notes

## You can view the component information panel (CIP) right in NXRM

| Not Supported |
| --- |  
