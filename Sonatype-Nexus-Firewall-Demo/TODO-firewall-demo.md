# TEMPLATE

Find and Replace TODO



# Introduction

This page walks through the steps to set up NXRM and a TODO Docker container 
to test TODO Firewall using [https://TODO.org/](https://TODO.org/)

See the official docs at 
[https://help.sonatype.com/repomanager3/TODO-repositories](https://help.sonatype.com/repomanager3/TODO-repositories)

# Table of Contents

* [Prerequisites](#prerequisites)
* [Step 1. Create a new Proxy Repository in NXRM](#step-1)
* [Step 2. Enable Firewall for the New Proxy Repo](#step-2)
* [Step 3. Run Docker Image for the Dependency Manager](#step-3)
* [Step 4. Set the environment to download packages from NXRM](#step-4)
* [Step 5. Install a package](#step-5)
* [Step 6. Browse NXRM to view it](#step-6)
* [Step 7. View the Firewall Report](#step-7)
* [Step 8. Test Quarantine](#step-8)
* [Step 9. Notes](#step-9)

# Prerequisites

* IQ Server installed and running
* NXRM 3 installed and running and configured with the IQ Server
* Docker for Mac installed and running

<a name="step1" />

# Step 1. Create a new Proxy Repository in NXRM

Use [https://TODO.org/](https://TODO.org/) as the Remote URL

<div align="center">

[[images/TODO-fw-demo-1-create-repo.png|342x266, 25%]]

</div>

<a name="step2" />

# Step 2. Enable Firewall for the New Proxy Repo

[[images/TODO-fw-demo-2-enable-firewall.png]]

<a name="step3" />

# Step 3. Run the Docker Image in Interactive Mode

    docker run -it --rm TODO bash

> unlike the centos image used in the [Yum Firewall Demo](yum-firewall-demo), 
> this image runs the 'TODO' command when starting the container, rather 
> than plain 'bash'. since i want to run a couple TODO commands, 
> force docker to run bash.
  
<a name="step4" />

# Step 4. Use the TODO command line to set up the repo sources

    TODO
    gem sources --add http://host.docker.internal:8083/nexus/repository/rubygems.org-releases/
    gem sources --remove https://rubygems.org/
    gem sources -c

Pro Tip - shortcut to remove the last configured source

    gem sources --remove `gem sources | tail -n 1`

<a name="step5" />

# Step 5. Use TODO to Install a package

    TODO
    gem install rdoc

[[images/TODO-fw-demo-5-install-package.png]]

<a name="step6" />

# Step 6. Browse the Proxy Repo

[[images/TODO-fw-demo-6-browse-repo.png]]

<a name="step7" />

# Step 7. Go to the Firewall Report

Repo List

[[images/TODO-fw-demo-7a-repo-list.png]]
  
IQ Server Report
  
[[images/TODO-fw-demo-7b-iq-report.png]]  


<a name="step8" />

# Step 8. Test Quarantine

TODO (use case)
> rdoc 6.0.2 has [CVE-2014-0026](http://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2014-0026) with CVSS 5.4,
> so you'll need to have Quarantine enabled in the capability you created in step 2 and Proxy=Fail 
> in your **Security-Medium** policy in IQ Server

    gem install rdoc -v 6.0.1

Console Output
  
[[images/TODO-fw-demo-8a-console-output.png]]  
  
Repo List
  
[[images/TODO-fw-demo-8b-repo-list.png]]  
  
IQ Server Report
  
[[images/TODO-fw-demo-8c-iq-report.png]]  
  
<a name="step9" />

# Step 9. Notes

## The NXRM Tree View shows the Quarantined component:

You can reproduce the 403 - Quarantined error by clicking on the "Path" link: [http://host.docker.internal:8081/repository/TODO-proxy/packages/django/1.6/Django-1.6-py2.py3-none-any.whl](http://host.docker.internal:8081/repository/TODO-proxy/packages/django/1.6/Django-1.6-py2.py3-none-any.whl)
  
[[images/TODO-fw-demo-9a-tree-view.png]]  
  
[[images/TODO-fw-demo-9b-quarantine.png]]  

## You can view the component information panel (CIP) right in NXRM

[[images/TODO-fw-demo-9c-tree-view-cip.png]]  
  
