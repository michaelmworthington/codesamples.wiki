# Introduction

This page walks through the steps to set up NXRM and a Docker container 
to test Conan Firewall using [https://conan.bintray.com/](https://conan.bintray.com/)

| Conan support in NXRM3 was added in 3.22. |
| --- |

See the official docs at 
[https://help.sonatype.com/repomanager3/formats/conan-repositories](https://help.sonatype.com/repomanager3/formats/conan-repositories)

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

Use [https://conan.bintray.com/](https://conan.bintray.com/) as the Remote URL.
Accept default values for the remainder of the settings.

[[images/conan-fw-demo-1-create-repo.png]]


<a name="step2" />

# Step 2. Enable Firewall for the New Proxy Repo

[[images/conan-fw-demo-2-enable-firewall.png]]

<a name="step3" />

# Step 3. Run the Docker Image in Interactive Mode

    docker run -it --rm conanio/gcc7

<a name="step4" />

# Step 4. Use the Conan command line to set up the repo sources

4a. List all the remotes

    conan remote list
    
4b. Remove them all

    conan remote remove conan-center
    
4c. Add NXRM

    conan remote add conan-proxy http://host.docker.internal:8083/nexus/repository/conan.bintray.com-proxy/



<a name="step5" />

# Step 5. Use conanfile.txt to Install a package

5a. Create a conanfile.txt

    [requires]
    zlib/1.2.11@conan/stable
    
    [generators]
    cmake

5b. install

    conan install .


[[images/conan-fw-demo-5-install-package.png]]

<a name="step6" />

# Step 6. Browse the Proxy Repo

[[images/conan-fw-demo-6-browse-repo.png]]

<a name="step7" />

# Step 7. Go to the Firewall Report

Repo List

[[images/conan-fw-demo-7a-repo-list.png]]
  
IQ Server Report
  
[[images/conan-fw-demo-7b-iq-report.png]]  


<a name="step8" />

# Step 8. Test Quarantine

Poco depends on a vulnerable version of OpenSSL
> OpenSSL 1.0.2o has [CVE-2018-0737](http://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-0737) with CVSS 5.9,
> so you'll need to have Quarantine enabled in the capability you created in step 2 and Proxy=Fail 
> in your **Security-Medium** policy in IQ Server

conanfile.txt

    [requires]
    Poco/1.9.0@pocoproject/stable
    
    [generators]
    cmake

Console Output - If something gets quarantined, it bounces you to the Bintray Login
                 
[[images/conan-fw-demo-8a-console-output.png]]  
  
Repo List
  
[[images/conan-fw-demo-8b-repo-list.png]]  
  
IQ Server Report
  
[[images/conan-fw-demo-8c-iq-report.png]]  
  
<a name="step9" />

# Step 9. Notes

## The NXRM Tree View shows the Quarantined component:

You can reproduce the 403 - Quarantined error by clicking on the "Path" link:
[http://host.docker.internal:8000/nexus/repository/conan.bintray.com-proxy/conans/conan/OpenSSL/1.0.2o/stable/packages/b781af3f476d0aa5070a0a35b544db7a3c193cc8/conan_package.tgz](http://host.docker.internal:8000/nexus/repository/conan.bintray.com-proxy/conans/conan/OpenSSL/1.0.2o/stable/packages/b781af3f476d0aa5070a0a35b544db7a3c193cc8/conan_package.tgz)
  
[[images/conan-fw-demo-9a-tree-view.png]]  
  
[[images/conan-fw-demo-9b-quarantine.png]]  

## You can view the component information panel (CIP) right in NXRM

| Not supported |
| --- |

[[images/conan-fw-demo-9c-tree-view-cip.png]]  
  
