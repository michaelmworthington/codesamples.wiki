# TEMPLATE

Find and Replace TODO



# Introduction

This page walks through the steps to set up NXRM and a CentOS Docker container 
to test YUM Firewall using [http://mirror.pnl.gov/epel/7Server/x86_64/](http://mirror.pnl.gov/epel/7Server/x86_64/)

See the official docs at 
[https://help.sonatype.com/repomanager3/formats/yum-repositories](https://help.sonatype.com/repomanager3/formats/yum-repositories)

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

Use [http://mirror.pnl.gov/epel/7Server/x86_64/](http://mirror.pnl.gov/epel/7Server/x86_64/) as the Remote URL.
Accept default values for the remainder of the settings.

[[images/yum-fw-demo-1-create-repo.png]]


<a name="step2" />

# Step 2. Enable Firewall for the New Proxy Repo

[[images/yum-fw-demo-2-enable-firewall.png]]

<a name="step3" />

# Step 3. Run the Docker Image in Interactive Mode

    docker run -it --rm centos

<a name="step4" />

# Step 4. Set up the repo sources

> /etc/yum.repos.d/nexus.repo

    [nexus]
    name=Nexus Repository
    baseurl=http://host.docker.internal:8083/nexus/repository/yum-epel/
    enabled=1
    gpgcheck=0
    metadata_expire=30s
    autorefresh=1
    priority=1

<a name="step5" />

# Step 5. Use yum to Install a package

    yum install nginx

[[images/yum-fw-demo-5-install-package.png]]

<a name="step6" />

# Step 6. Browse the Proxy Repo

[[images/yum-fw-demo-6-browse-repo.png]]

<a name="step7" />

# Step 7. Go to the Firewall Report

Repo List

[[images/yum-fw-demo-7a-repo-list.png]]
  
IQ Server Report
  
[[images/yum-fw-demo-7b-iq-report.png]]  


<a name="step8" />

# Step 8. Test Quarantine

TODO (use case)
> Nagios 4.3 has [CVE-2017-14312](http://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-14312) 
> with CVSS 7.8, so you'll need to have Quarantine enabled in the capability you created in 
> step 2 and Proxy=Fail in your **Security-High** policy in IQ Server

    yum install nagios

Console Output
  
[[images/yum-fw-demo-8a-console-output.png]]  
  
Repo List
  
[[images/yum-fw-demo-8b-repo-list.png]]  
  
IQ Server Report
  
[[images/yum-fw-demo-8c-iq-report.png]]  
  
<a name="step9" />

# Step 9. Notes

## The NXRM Tree View shows the Quarantined component:

You can reproduce the 403 - Quarantined error by clicking on the "Path" 
link: [http://host.docker.internal:8083/nexus/repository/yum-epel/Packages/n/nagios-4.3.4-3.el7.x86_64.rpm](http://host.docker.internal:8083/nexus/repository/yum-epel/Packages/n/nagios-4.3.4-3.el7.x86_64.rpm)
  
[[images/yum-fw-demo-9a-tree-view.png]]  
  
[[images/yum-fw-demo-9b-quarantine.png]]  

## You can view the component information panel (CIP) right in NXRM

[[images/yum-fw-demo-9c-tree-view-cip.png]]  
  
