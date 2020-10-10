# Introduction

This page walks through the steps to set up NXRM and a CentOS Docker container 
to test PyPi Firewall using [https://pypi.python.org/](https://pypi.python.org/)

See the official docs at 
[https://help.sonatype.com/repomanager3/pypi-repositories](https://help.sonatype.com/repomanager3/pypi-repositories)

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

# Step 1. Create a new PyPi Proxy Repository in NXRM

Use [https://pypi.python.org/](https://pypi.python.org/) as the Remote URL

<div align="center">

[[images/pypi-fw-demo-1-create-repo.png|342x266, 25%]]

</div>

<a name="step2" />

# Step 2. Enable Firewall for the New Proxy Repo

[[images/pypi-fw-demo-2-enable-firewall.png]]

<a name="step3" />

# Step 3. Run the Docker Image in Interactive Mode

This will create a shell (you need the -it) running in a container 
named "pypi-proxy-demo" based on the default [python](https://hub.docker.com/_/python) image from Docker Hub. 
When you exit the shell, the container will be removed (--rm)

    docker run -it --rm python bash

> unlike the centos image used in the [Yum Firewall Demo](yum-firewall-demo), 
> the python image runs the 'python3' command when starting the container, rather 
> than plain 'bash'. since i just want to run a couple pip commands from bash, 
> force docker to run bash.
  
<a name="step4" />

# Step 4. Use vi to Add a PyPi Repos Config for NXRM

    ###### TODO #####
    #   this didn't work out of the box with python3.6/pip10.0.1 in the latest docker image
    #   for now, i'll just specify it on the pip install command line 
    
    # pip config set index http://host.docker.internal:8083/nexus/repository/pypi-python.org-proxy

<a name="step5" />

# Step 5. Use PyPi to Install selenium

    pip install -v --trusted-host host.docker.internal --index-url http://host.docker.internal:8081/repository/pypi.python.org-proxy/simple selenium

<a name="step6" />

# Step 6. Browse the PyPi Proxy Repo

[[images/pypi-fw-demo-6-browse-repo.png]]

<a name="step7" />

# Step 7. Go to the Firewall Report

Repo List

[[images/pypi-fw-demo-7a-repo-list.png]]
  
IQ Server Report
  
[[images/pypi-fw-demo-7b-iq-report.png]]  


<a name="step8" />

# Step 8. Test Quarantine

> DJango 1.6 has [CVE-2014-0474](http://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2014-0474),
> so you'll need to have Quarantine enabled in the capability you created in step 2 and Proxy=Fail 
> in your **Security-Critical** policy in IQ Server

    pip install -v --trusted-host host.docker.internal --index-url http://host.docker.internal:8081/repository/pypi.python.org-proxy/simple django==1.6

Console Output
  
[[images/pypi-fw-demo-8a-console-output.png]]  
  
Repo List
  
[[images/pypi-fw-demo-8b-repo-list.png]]  
  
IQ Server Report
  
[[images/pypi-fw-demo-8c-iq-report.png]]  
  
<a name="step9" />

# Step 9. Notes

## The NXRM Tree View shows the Quarantined component:

You can reproduce the 403 - Quarantined error by clicking on the "Path" link: [http://host.docker.internal:8081/repository/pypi.python.org-proxy/packages/django/1.6/Django-1.6-py2.py3-none-any.whl](http://host.docker.internal:8081/repository/pypi.python.org-proxy/packages/django/1.6/Django-1.6-py2.py3-none-any.whl)
  
[[images/pypi-fw-demo-9a-tree-view.png]]  
  
[[images/pypi-fw-demo-9b-quarantine.png]]  

## You can view the component information panel (CIP) right in NXRM

[[images/pypi-fw-demo-9c-tree-view-cip.png]]  
  
