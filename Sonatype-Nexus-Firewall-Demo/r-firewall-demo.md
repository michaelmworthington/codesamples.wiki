# Introduction

This page walks through the steps to set up NXRM and a Docker container 
to test R Firewall using [https://cran.r-project.org/](https://cran.r-project.org/)

| R support in NXRM3 was added in 3.20. |
| --- |

See the official docs at 
[https://help.sonatype.com/repomanager3/formats/r-repositories](https://help.sonatype.com/repomanager3/formats/r-repositories)

# Table of Contents

* [Prerequisites](#prerequisites)
* [Step 1. Create a new Proxy Repository in NXRM](#step1)
* [Step 2. Enable Firewall for the New Proxy Repo](#step2)
* [Step 3. Run Docker Image for the Dependency Manager](#step3)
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

Use [https://cran.r-project.org/](https://cran.r-project.org/) as the Remote URL.
Accept default values for the remainder of the settings.

[[images/r-fw-demo-1-create-repo.png]]


<a name="step2" />

# Step 2. Enable Firewall for the New Proxy Repo

[[images/r-fw-demo-2-enable-firewall.png]]

<a name="step3" />

# Step 3. Run the Docker Image in Interactive Mode

    docker run -it --rm r-base

<a name="step5" />

# Step 5. Use R to Install a package

    install.packages(c("devtools", "roxygen2", "testthat", "knitr"), repos="http://host.docker.internal:8083/nexus/repository/r-group/")

[[images/r-fw-demo-5-install-package.png]]

<a name="step6" />

# Step 6. Browse the Proxy Repo

[[images/r-fw-demo-6-browse-repo.png]]

<a name="step7" />

# Step 7. Go to the Firewall Report

Repo List

[[images/r-fw-demo-7a-repo-list.png]]
  
IQ Server Report
  
[[images/r-fw-demo-7b-iq-report.png]]  


<a name="step8" />

# Step 8. Test Quarantine

// install.packages(c("widgetframe"), c('0.3.0'), repos="http://host.docker.internal:8083/nexus/repository/r-group/")
// https://cran.r-project.org/src/contrib/
// https://cran.r-project.org/src/contrib/Archive/widgetframe/


| LQA Support - TODO: find example |
| --- |





> readxl 1.0.0 has [CVE-2017-12110](http://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-12110) with CVSS 7.8,
> so you'll need to have Quarantine enabled in the capability you created in step 2 and Proxy=Fail 
> in your **Security-High** policy in IQ Server

    install.packages(c("readxl"), repos="http://host.docker.internal:8083/nexus/repository/r-group/")

Repo List
  
[[images/r-fw-demo-8b-repo-list.png]]  
  
IQ Server Report
  
[[images/r-fw-demo-8c-iq-report.png]]  

  
<a name="step9" />

# Step 9. Notes

## The NXRM Tree View shows the Quarantined component:

You can reproduce the 403 - Quarantined error by clicking on the "Path" link:
[http://host.docker.internal:8083/nexus/repository/r-group/src/contrib/Archive/readxl/readxl_1.0.0.tar.gz](http://host.docker.internal:8083/nexus/repository/r-group/src/contrib/Archive/readxl/readxl_1.0.0.tar.gz)
  
[[images/r-fw-demo-9a-tree-view.png]]  
  
[[images/r-fw-demo-9b-quarantine.png]] 

## You can view the component information panel (CIP) right in NXRM

| Not Supported |
| --- |

[[images/r-fw-demo-9c-tree-view-cip.png]]  
  
