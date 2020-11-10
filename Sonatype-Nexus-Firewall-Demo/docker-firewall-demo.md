# Introduction

This page walks through the steps to set up NXRM 
to test Docker Firewall using [https://registry-1.docker.io](https://registry-1.docker.io)

See the official docs at 
[https://help.sonatype.com/repomanager3/formats/docker-registry](https://help.sonatype.com/repomanager3/formats/docker-registry)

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

Use [https://registry-1.docker.io](https://registry-1.docker.io) as the Remote URL.
Accept default values for the remainder of the settings.

[[images/docker-fw-demo-1-create-repo.png]]


<a name="step2" />

# Step 2. Enable Firewall for the New Proxy Repo

[[images/docker-fw-demo-2-enable-firewall.png]]

# Step 5. Use docker for mac to pull an image

    docker pull host.docker.internal:19443/ubuntu

[[images/docker-fw-demo-5-install-package.png]]

Observe the inbound requests to NXRM in the **request.log** file:

    172.18.0.1 - - [10/Nov/2020:16:38:52 -0500] "GET /nexus/repository/docker-group/v2/ HTTP/1.1" 401 - 113 12 "docker/19.03.13 go/go1.13.15 git-commit/4484c46d9d kernel/5.4.39-linuxkit os/linux arch/amd64 UpstreamClient(Docker-Client/19.03.13 \(darwin\))" [qtp15707558-344] host=host.docker.internal:19443 forwarded-proto=- forwarded-host=- forwarded-port=- forwarded-server=- "new-forwarded=-" "RUT=-" "foo=-"
    172.18.0.1 - michaelmworthingon-docker [10/Nov/2020:16:38:54 -0500] "GET /nexus/repository/docker-group/v2/ubuntu/manifests/latest HTTP/1.1" 200 - 1201 2262 "docker/19.03.13 go/go1.13.15 git-commit/4484c46d9d kernel/5.4.39-linuxkit os/linux arch/amd64 UpstreamClient(Docker-Client/19.03.13 \(darwin\))" [qtp15707558-344] host=host.docker.internal:19443 forwarded-proto=- forwarded-host=- forwarded-port=- forwarded-server=- "new-forwarded=-" "RUT=-" "foo=-"
    172.18.0.1 - michaelmworthingon-docker [10/Nov/2020:16:38:56 -0500] "GET /nexus/repository/docker-group/v2/ubuntu/manifests/sha256:1d7b639619bdca2d008eca2d5293e3c43ff84cbee597ff76de3b7a7de3e84956 HTTP/1.1" 200 - 943 1886 "docker/19.03.13 go/go1.13.15 git-commit/4484c46d9d kernel/5.4.39-linuxkit os/linux arch/amd64 UpstreamClient(Docker-Client/19.03.13 \(darwin\))" [qtp15707558-382] host=host.docker.internal:19443 forwarded-proto=- forwarded-host=- forwarded-port=- forwarded-server=- "new-forwarded=-" "RUT=-" "foo=-"
    172.18.0.1 - michaelmworthingon-docker [10/Nov/2020:16:39:00 -0500] "GET /nexus/repository/docker-group/v2/ubuntu/blobs/sha256:a254829d9e55168306fd80a49e02eb015551facee9c444d9dce3b26d19238b82 HTTP/1.1" 200 - 162 3276 "docker/19.03.13 go/go1.13.15 git-commit/4484c46d9d kernel/5.4.39-linuxkit os/linux arch/amd64 UpstreamClient(Docker-Client/19.03.13 \(darwin\))" [qtp15707558-383] host=host.docker.internal:19443 forwarded-proto=- forwarded-host=- forwarded-port=- forwarded-server=- "new-forwarded=-" "RUT=-" "foo=-"
    172.18.0.1 - michaelmworthingon-docker [10/Nov/2020:16:39:00 -0500] "GET /nexus/repository/docker-group/v2/ubuntu/blobs/sha256:d70eaf7277eada08fca944de400e7e4dd97b1262c06ed2b1011500caa4decaf1 HTTP/1.1" 200 - 3352 3321 "docker/19.03.13 go/go1.13.15 git-commit/4484c46d9d kernel/5.4.39-linuxkit os/linux arch/amd64 UpstreamClient(Docker-Client/19.03.13 \(darwin\))" [qtp15707558-357] host=host.docker.internal:19443 forwarded-proto=- forwarded-host=- forwarded-port=- forwarded-server=- "new-forwarded=-" "RUT=-" "foo=-"
    172.18.0.1 - michaelmworthingon-docker [10/Nov/2020:16:39:00 -0500] "GET /nexus/repository/docker-group/v2/ubuntu/blobs/sha256:ba13d3bc422b493440f97a8f148d245e1999cb616cb05876edc3ef29e79852f2 HTTP/1.1" 200 - 847 3792 "docker/19.03.13 go/go1.13.15 git-commit/4484c46d9d kernel/5.4.39-linuxkit os/linux arch/amd64 UpstreamClient(Docker-Client/19.03.13 \(darwin\))" [qtp15707558-389] host=host.docker.internal:19443 forwarded-proto=- forwarded-host=- forwarded-port=- forwarded-server=- "new-forwarded=-" "RUT=-" "foo=-"
    172.18.0.1 - michaelmworthingon-docker [10/Nov/2020:16:39:03 -0500] "GET /nexus/repository/docker-group/v2/ubuntu/blobs/sha256:6a5697faee43339ef8e33e3839060252392ad99325a48f7c9d7e93c22db4d4cf HTTP/1.1" 200 - 28558714 6588 "docker/19.03.13 go/go1.13.15 git-commit/4484c46d9d kernel/5.4.39-linuxkit os/linux arch/amd64 UpstreamClient(Docker-Client/19.03.13 \(darwin\))" [qtp15707558-372] host=host.docker.internal:19443 forwarded-proto=- forwarded-host=- forwarded-port=- forwarded-server=- "new-forwarded=-" "RUT=-" "foo=-"

<a name="step6" />

# Step 6. Browse the Proxy Repo

[[images/docker-fw-demo-6-browse-repo.png]]

<a name="step7" />

# Step 7. Go to the Firewall Report

Repo List

[[images/docker-fw-demo-7a-repo-list.png]]
  
IQ Server Report
  
[[images/docker-fw-demo-7b-iq-report.png]]  


<a name="step8" />

# Step 8. Test Quarantine

| Not Supported |
| --- |
  
<a name="step9" />

# Step 9. Notes

## The NXRM Tree View shows the Quarantined component:

You can reproduce the 403 - Quarantined error by clicking on the "Path" link: [http://host.docker.internal:8081/repository/TODO-proxy/packages/django/1.6/Django-1.6-py2.py3-none-any.whl](http://host.docker.internal:8081/repository/TODO-proxy/packages/django/1.6/Django-1.6-py2.py3-none-any.whl)
  
[[images/docker-fw-demo-9a-tree-view.png]]  
  
[[images/docker-fw-demo-9b-quarantine.png]]  

## You can view the component information panel (CIP) right in NXRM

[[images/docker-fw-demo-9c-tree-view-cip.png]]  
  
