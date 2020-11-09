# Introduction

This page walks through the steps to set up NXRM and a Docker container 
to test Conda Firewall using [https://repo.continuum.io/pkgs/](https://repo.continuum.io/pkgs/)

| Conda support in NXRM3 was added in 3.19. |
| --- |

See the official docs at 
[https://help.sonatype.com/repomanager3/formats/conda-repositories](https://help.sonatype.com/repomanager3/formats/conda-repositories)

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

Use [https://repo.continuum.io/pkgs/](https://repo.continuum.io/pkgs/) as the Remote URL.
Accept default values for the remainder of the settings.

[[images/conda-fw-demo-1-create-repo.png]]


<a name="step2" />

# Step 2. Enable Firewall for the New Proxy Repo

[[images/conda-fw-demo-2-enable-firewall.png]]

<a name="step3" />

# Step 3. Run the Docker Image in Interactive Mode

| Old Version of Conda |
| --- |

    docker run -it --rm conda/miniconda3

NOTE: old version (<4.7) uses tar.bz2 files which are not identified with Nexus Firewall


| New Version of Conda |
| --- |

    docker run -it --rm continuumio/miniconda3
    
NOTE: new version (4.7+) uses .conda files which are identified with Nexus Firewall

| Tip: With 4.7+, you can switch between the formats using (true or false) |
| --- |
| conda config --set use_only_tar_bz2 True |

  
<a name="step4" />

# Step 4. Use the conda command line to set up the repo sources

    conda config --remove channels defaults
    conda config --add channels http://host.docker.internal:8083/nexus/repository/conda-continuum.io-proxy/main

<a name="step5" />

# Step 5. Use conda to Install a package

    conda install numpydoc

Tips:
* Use the additional arguments ```-c http://host.docker.internal:8083/nexus/repository/conda-continuum.io-proxy/main --override-channels``` in case the channels configuration is different
* Add ```-vvv``` to the ```conda install``` to see more information.
* run ```conda list``` to seee the currently installed packages, and if not default, the URL, a.k.a. "channel", where they came from

[[images/conda-fw-demo-5-install-package.png]]

<a name="step6" />

# Step 6. Browse the Proxy Repo

[[images/conda-fw-demo-6-browse-repo.png]]

<a name="step7" />

# Step 7. Go to the Firewall Report

Repo List

[[images/conda-fw-demo-7a-repo-list.png]]
  
IQ Server Report
  
[[images/conda-fw-demo-7b-iq-report.png]]  


<a name="step8" />

# Step 8. Test Quarantine

TODO (use case)
> sqlite 3.30 has [CVE-2019-19317](http://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-CVE-2019-19317) with CVSS 9.8,
> so you'll need to have Quarantine enabled in the capability you created in step 2 and Proxy=Fail 
> in your **Security-Critical** policy in IQ Server

    conda install sqlite=3.30

Console Output
  
[[images/conda-fw-demo-8a-console-output.png]]  
  
Repo List
  
[[images/conda-fw-demo-8b-repo-list.png]]  
  
IQ Server Report
  
[[images/conda-fw-demo-8c-iq-report.png]]  
  
<a name="step9" />

# Step 9. Notes

## The NXRM Tree View shows the Quarantined component:

You can reproduce the 403 - Quarantined error by clicking on the "Path" 
link: [http://host.docker.internal:8000/nexus/repository/conda-continuum.io-proxy//main/linux-64/sqlite-3.26.0-h7b6447c_0.conda](http://host.docker.internal:8000/nexus/repository/conda-continuum.io-proxy//main/linux-64/sqlite-3.26.0-h7b6447c_0.conda)
  
[[images/conda-fw-demo-9a-tree-view.png]]  
  
[[images/conda-fw-demo-9b-quarantine.png]]  

## You can view the component information panel (CIP) right in NXRM

| Not Supported |
| --- |

[[images/conda-fw-demo-9c-tree-view-cip.png]]  
  
