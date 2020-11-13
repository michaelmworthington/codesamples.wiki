# Introduction

This page walks through the steps to set up NXRM 
to test Raw Firewall using [https://github.com/sass/node-sass/releases](https://github.com/sass/node-sass/releases)

See the official docs at 
[https://help.sonatype.com/repomanager3/formats/raw-repositories](https://help.sonatype.com/repomanager3/formats/raw-repositories)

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

Use [https://github.com/sass/node-sass/releases](https://github.com/sass/node-sass/releases) as the Remote URL.
Accept default values for the remainder of the settings.

[[images/raw-fw-demo-1-create-repo.png]]


<a name="step2" />

# Step 2. Enable Firewall for the New Proxy Repo

[[images/raw-fw-demo-2-enable-firewall.png]]

<a name="step5" />

# Step 5. Use your browser to download a package

Replace the original root url with the NXRM repo root url

* https://github.com/sass/node-sass/releases/download/v5.0.0/darwin-x64-64_binding.node

with 

* http://host.docker.internal:8000/nexus/repository/raw-github.com-node-sass-releases/download/v5.0.0/darwin-x64-64_binding.node

<a name="step6" />

# Step 6. Browse the Proxy Repo

[[images/raw-fw-demo-6-browse-repo.png]]

<a name="step7" />

# Step 7. Go to the Firewall Report

Repo List

[[images/raw-fw-demo-7a-repo-list.png]]
  
IQ Server Report
  
[[images/raw-fw-demo-7b-iq-report.png]]  


<a name="step8" />

# Step 8. Test Quarantine

| Not Supported |
| --- |
  
<a name="step9" />

# Step 9. Notes

## The NXRM Tree View shows the Quarantined component:

| Not Supported |
| --- |

## You can view the component information panel (CIP) right in NXRM

| Not supported |
| --- |

[[images/raw-fw-demo-9c-tree-view-cip.png]]  
  
