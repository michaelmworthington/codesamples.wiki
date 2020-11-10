# Introduction

This page walks through the steps to set up NXRM and a DotNet Docker container 
to test NuGet Firewall using [https://api.nuget.org/v3/index.json](https://api.nuget.org/v3/index.json)

See the official docs at 
[https://help.sonatype.com/repomanager3/formats/nuget-repositories](https://help.sonatype.com/repomanager3/formats/nuget-repositories)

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

Use [https://api.nuget.org/v3/index.json](https://api.nuget.org/v3/index.json) as the Remote URL.
Accept default values for the remainder of the settings.

[[images/nuget-fw-demo-1-create-repo.png]]


<a name="step2" />

# Step 2. Enable Firewall for the New Proxy Repo

[[images/nuget-fw-demo-2-enable-firewall.png]]

<a name="step3" />

# Step 3. Run the Docker Image in Interactive Mode

    docker run -it --rm mono

<a name="step5" />

# Step 5. Use nuget to Install a package

    nuget install newtonsoft.json -Source http://host.docker.internal:8083/nexus/repository/nuget.org-v3-proxy/index.json

[[images/nuget-fw-demo-5-install-package.png]]

Observe the inbound requests to NXRM in the **request.log** file:

    172.18.0.1 - - [10/Nov/2020:16:27:44 -0500] "GET /nexus/repository/nuget.org-v3-proxy/index.json HTTP/1.1" 200 - 7969 737 "NuGet Command Line/5.5.0 (Unix 5.4.39.0)" [qtp15707558-357] host=host.docker.internal:8083 forwarded-proto=- forwarded-host=- forwarded-port=- forwarded-server=- "new-forwarded=-" "RUT=-" "foo=-"
    172.18.0.1 - - [10/Nov/2020:16:27:45 -0500] "GET /nexus/repository/nuget.org-v3-proxy/v3/registration/5/newtonsoft.json/index.json HTTP/1.1" 200 - 142185 526 "NuGet Command Line/5.5.0 (Unix 5.4.39.0)" [qtp15707558-324] host=host.docker.internal:8083 forwarded-proto=- forwarded-host=- forwarded-port=- forwarded-server=- "new-forwarded=-" "RUT=-" "foo=-"
    172.18.0.1 - - [10/Nov/2020:16:27:47 -0500] "GET /nexus/repository/nuget.org-v3-proxy/v3/content/0/newtonsoft.json/12.0.3/newtonsoft.json.12.0.3.nupkg HTTP/1.1" 200 - 2596051 1975 "NuGet Command Line/5.5.0 (Unix 5.4.39.0)" [qtp15707558-357] host=host.docker.internal:8083 forwarded-proto=- forwarded-host=- forwarded-port=- forwarded-server=- "new-forwarded=-" "RUT=-" "foo=-"

<a name="step6" />

# Step 6. Browse the Proxy Repo

[[images/nuget-fw-demo-6-browse-repo.png]]

<a name="step7" />

# Step 7. Go to the Firewall Report

Repo List

[[images/nuget-fw-demo-7a-repo-list.png]]
  
IQ Server Report
  
[[images/nuget-fw-demo-7b-iq-report.png]]  


<a name="step8" />

# Step 8. Test Quarantine

> AngularJS.Core 1.5.2 has [CVE-2019-10768](http://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-10768) with CVSS 7.5,
> so you'll need to have Quarantine enabled in the capability you created in step 2 and Proxy=Fail 
> in your **Security-High** policy in IQ Server

    nuget install AngularJS.Core -Version 1.5.2 -Source http://host.docker.internal:8083/nexus/repository/nuget.org-proxy/

Console Output
  
[[images/nuget-fw-demo-8a-console-output.png]]  
  
Repo List
  
[[images/nuget-fw-demo-8b-repo-list.png]]  
  
IQ Server Report
  
[[images/nuget-fw-demo-8c-iq-report.png]]  
  
<a name="step9" />

# Step 9. Notes

## The NXRM Tree View shows the Quarantined component:

You can reproduce the 403 - Quarantined error by clicking on the "Path" link: [http://host.docker.internal:8081/repository/TODO-proxy/packages/django/1.6/Django-1.6-py2.py3-none-any.whl](http://host.docker.internal:8081/repository/TODO-proxy/packages/django/1.6/Django-1.6-py2.py3-none-any.whl)
  
[[images/nuget-fw-demo-9a-tree-view.png]]  
  
[[images/nuget-fw-demo-9b-quarantine.png]]  

## You can view the component information panel (CIP) right in NXRM

[[images/nuget-fw-demo-9c-tree-view-cip.png]]  
  
