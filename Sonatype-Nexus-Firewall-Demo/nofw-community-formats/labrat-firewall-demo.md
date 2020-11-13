# Introduction

Labrat is a template project, which does not have any features implemented. 

See the community docs at 
[https://github.com/sonatype-nexus-community/nexus-repository-labrat](https://github.com/sonatype-nexus-community/nexus-repository-labrat)

# Table of Contents

* [Prerequisites](#prerequisites)
* [Step 1. Create a new Proxy Repository in NXRM](#step1)
* [Step 2. Enable Firewall for the New Proxy Repo](#step2)

# Prerequisites

* IQ Server installed and running
* NXRM 3 installed and running and configured with the IQ Server
* Docker for Mac installed and running

<a name="step1" />

# Step 1. Create a new Proxy Repository in NXRM

Use any URL as the Remote URL. The fetching is not implemented, so it won't work anyways.
Accept default values for the remainder of the settings.

[[images/labrat-fw-demo-1-create-repo.png]]


<a name="step2" />

# Step 2. Enable Firewall for the New Proxy Repo

[[images/labrat-fw-demo-2-enable-firewall.png]]

