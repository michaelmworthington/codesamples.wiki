# Introduction - MD

This page walks through the steps to set up NXRM and a CentOS Docker container 
to test PyPi Firewall using [https://pypi.python.org/](https://pypi.python.org/)

See the official docs at 
[https://help.sonatype.com/repomanager3/pypi-repositories](https://help.sonatype.com/repomanager3/pypi-repositories)

# Table of Contents

* [Prerequisites](#prerequisites)
* [Step 1. Create a new Proxy Repository in NXRM](#step-1)
* [Step 2. Enable Firewall for the New Proxy Repo](#step-2.-enable-firewall-for-the-new-proxy-repo)
* ...    

# Prerequisites

* IQ Server installed and running
* NXRM 3 installed and running and configured with the IQ Server
* Docker for Mac installed and running

# Step 1. Create a new PyPi Proxy Repository in NXRM

Use [https://pypi.python.org/](https://pypi.python.org/) as the Remote URL

<div align="center">

![create-repo|640x456, 50%][pypi-fw-demo-1-create-repo]

</div>

# Step 2. Enable Firewall for the New Proxy Repo

[[/images/pypi-fw-demo-2-enable-firewall.png]]
    image2018-5-17_8-50-20.png

# Step 3. Run the CentOS Docker Image in Interactive Mode

interactive terminal and remove on exit

    docker run -it --rm python bash

> unlike the centos image used in the [Yum Firewall Demo](yum-firewall-demo.md), 
> the python image runs the 'python3' command when starting the container, rather than plain 'bash'.
> since i just want to run a couple pip commands from bash, force docker to run bash.
  
# Step 4. Use vi to Add a PyPi Repos Config for NXRM

    ###### TODO #####
    #   this didn't work out of the box with python3.6/pip10.0.1 in the latest docker image
    #   for now, i'll just specify it on the pip install command line 
    
    # pip config set index http://host.docker.internal:8083/nexus/repository/pypi-python.org-proxy

# Step 5. Use PyPi to Install selenium

    pip install -v --trusted-host host.docker.internal --index-url http://host.docker.internal:8083/nexus/repository/pypi-python.org-proxy/simple selenium

# Step 6. Browse the PyPi Proxy Repo

    image2018-5-17_10-12-34.png

# Step 7. Go to the Firewall Report

Repo List
  
    image2018-5-17_10-13-4.png

IQ Server Report
  
    image2018-5-17_10-14-1.png
  

# Step 8. Test Quarantine

> DJango 1.6 has [CVE-2014-0474](http://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2014-0474), 
> so you'll need to have Quarantine enabled in the capability you created in step 2 and Proxy=Fail 
> in your **Security-Critical** policy in IQ Server

    pip install -v --trusted-host host.docker.internal --index-url http://host.docker.internal:8083/nexus/repository/pypi-python.org-proxy/simple django==1.6

Console Output
  
    image2018-5-17_10-18-47.png
  
Repo List
  
    image2018-5-17_10-19-31.png
  
IQ Server Report
  
    image2018-5-17_10-20-2.png
  
# Notes:

#### The NXRM Tree View shows the Quarantined component:

You can reproduce the 403 - Quarantined error by clicking on the "Path" link: 
[http://localhost:8083/nexus/repository/pypi-python.org-proxy/packages/f1/dd/271a9fa17b95a980ac66c44848fef72d29d904d3e141b219f6e91d1904ec/Django-1.6-py2.py3-none-any.whl](http://localhost:8083/nexus/repository/pypi-python.org-proxy/packages/f1/dd/271a9fa17b95a980ac66c44848fef72d29d904d3e141b219f6e91d1904ec/Django-1.6-py2.py3-none-any.whl)

  
    image2018-5-17_10-22-14.png
  

#### The NXRM CIP in 3.11 + IQ 1.47 is currently broken:

  
    image2018-5-17_10-20-54.png
  
