# Introduction

This page walks through the steps to set up NXRM and a Alpine Docker container 
to test apk Firewall using [http://dl-cdn.alpinelinux.org/alpine/v3.10/main/](http://dl-cdn.alpinelinux.org/alpine/v3.10/main/)

See the community docs at 
[https://github.com/sonatype-nexus-community/nexus-repository-apk](https://github.com/sonatype-nexus-community/nexus-repository-apk)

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

Use [http://dl-cdn.alpinelinux.org/alpine/v3.10/main/](http://dl-cdn.alpinelinux.org/alpine/v3.10/main/) as the Remote URL.
Accept default values for the remainder of the settings.

[[images/apk-fw-demo-1-create-repo.png]]


<a name="step2" />

# Step 2. Enable Firewall for the New Proxy Repo

[[images/apk-fw-demo-2-enable-firewall.png]]

<a name="step3" />

# Step 3. Run the Docker Image in Interactive Mode

    docker run -it --rm alpine

<a name="step4" />

# Step 4. Use the apk command line to set up the repo sources

    echo "http://host.docker.internal:8083/nexus/repository/apk-alpinelinux.org-3.10-main-proxy/" > /etc/apk/repositories

<a name="step5" />

# Step 5. Use apk to Install a package

    apk add wget

[[images/apk-fw-demo-5-install-package.png]]

Observe the inbound requests to NXRM in the **request.log** file:

    172.18.0.1 - - [11/Nov/2020:22:09:57 -0500] "GET /nexus/repository/apk-alpinelinux.org-3.10-main-proxy/x86_64/APKINDEX.tar.gz HTTP/1.1" 200 - 756322 334 "libfetch/2.0" [qtp398150537-310] host=host.docker.internal:8083 forwarded-proto=- forwarded-host=- forwarded-port=- forwarded-server=- "new-forwarded=-" "RUT=-" "foo=-"
    172.18.0.1 - - [11/Nov/2020:22:10:16 -0500] "GET /nexus/repository/apk-alpinelinux.org-3.10-main-proxy/x86_64/ca-certificates-20191127-r2.apk HTTP/1.1" 200 - 173963 1549 "libfetch/2.0" [qtp398150537-310] host=host.docker.internal:8083 forwarded-proto=- forwarded-host=- forwarded-port=- forwarded-server=- "new-forwarded=-" "RUT=-" "foo=-"
    172.18.0.1 - - [11/Nov/2020:22:10:17 -0500] "GET /nexus/repository/apk-alpinelinux.org-3.10-main-proxy/x86_64/nghttp2-libs-1.39.2-r1.apk HTTP/1.1" 200 - 66391 1229 "libfetch/2.0" [qtp398150537-310] host=host.docker.internal:8083 forwarded-proto=- forwarded-host=- forwarded-port=- forwarded-server=- "new-forwarded=-" "RUT=-" "foo=-"
    172.18.0.1 - - [11/Nov/2020:22:10:18 -0500] "GET /nexus/repository/apk-alpinelinux.org-3.10-main-proxy/x86_64/libcurl-7.66.0-r1.apk HTTP/1.1" 200 - 211874 1228 "libfetch/2.0" [qtp398150537-311] host=host.docker.internal:8083 forwarded-proto=- forwarded-host=- forwarded-port=- forwarded-server=- "new-forwarded=-" "RUT=-" "foo=-"
    172.18.0.1 - - [11/Nov/2020:22:10:19 -0500] "GET /nexus/repository/apk-alpinelinux.org-3.10-main-proxy/x86_64/expat-2.2.8-r0.apk HTTP/1.1" 200 - 65158 1161 "libfetch/2.0" [qtp398150537-310] host=host.docker.internal:8083 forwarded-proto=- forwarded-host=- forwarded-port=- forwarded-server=- "new-forwarded=-" "RUT=-" "foo=-"
    172.18.0.1 - - [11/Nov/2020:22:10:20 -0500] "GET /nexus/repository/apk-alpinelinux.org-3.10-main-proxy/x86_64/pcre2-10.33-r0.apk HTTP/1.1" 200 - 244271 1040 "libfetch/2.0" [qtp398150537-310] host=host.docker.internal:8083 forwarded-proto=- forwarded-host=- forwarded-port=- forwarded-server=- "new-forwarded=-" "RUT=-" "foo=-"
    172.18.0.1 - - [11/Nov/2020:22:10:23 -0500] "GET /nexus/repository/apk-alpinelinux.org-3.10-main-proxy/x86_64/git-2.22.4-r0.apk HTTP/1.1" 403 - 2219 2212 "libfetch/2.0" [qtp398150537-293] host=host.docker.internal:8083 forwarded-proto=- forwarded-host=- forwarded-port=- forwarded-server=- "new-forwarded=-" "RUT=-" "foo=-"


<a name="step6" />

# Step 6. Browse the Proxy Repo

[[images/apk-fw-demo-6-browse-repo.png]]

<a name="step7" />

# Step 7. Go to the Firewall Report

Repo List

[[images/apk-fw-demo-7a-repo-list.png]]
  
IQ Server Report
  
[[images/apk-fw-demo-7b-iq-report.png]]  


<a name="step8" />

# Step 8. Test Quarantine

> git 2.22.4-r0 has [CVE-2018-1000182](http://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-1000182) with CVSS 6.4,
> so you'll need to have Quarantine enabled in the capability you created in step 2 and Proxy=Fail 
> in your **Security-Medium** policy in IQ Server

    apk add git

Console Output
  
[[images/apk-fw-demo-8a-console-output.png]]  
  
Repo List
  
[[images/apk-fw-demo-8b-repo-list.png]]  
  
IQ Server Report
  
[[images/apk-fw-demo-8c-iq-report.png]]  
  
<a name="step9" />

# Step 9. Notes

## The NXRM Tree View shows the Quarantined component:

You can reproduce the 403 - Quarantined error by clicking on the "Path" link:
[http://host.docker.internal:8083/nexus/repository/apk-alpinelinux.org-3.10-main-proxy/x86_64/git-2.22.4-r0.apk](http://host.docker.internal:8083/nexus/repository/apk-alpinelinux.org-3.10-main-proxy/x86_64/git-2.22.4-r0.apk)
  
[[images/apk-fw-demo-9a-tree-view.png]]  
  
[[images/apk-fw-demo-9b-quarantine.png]]  

## You can view the component information panel (CIP) right in NXRM

| Not Supported |
| --- |

[[images/apk-fw-demo-9c-tree-view-cip.png]]  
  
