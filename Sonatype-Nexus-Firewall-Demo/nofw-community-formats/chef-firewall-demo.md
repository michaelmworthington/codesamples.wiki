# Introduction

This page walks through the steps to set up NXRM and a Chef Docker container 
to test Chef Firewall using [https://supermarket.chef.io/](https://supermarket.chef.io/)

See the community docs at 
[https://github.com/sonatype-nexus-community/nexus-repository-chef](https://github.com/sonatype-nexus-community/nexus-repository-chef)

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

Use [https://supermarket.chef.io/](https://supermarket.chef.io/) as the Remote URL.
Accept default values for the remainder of the settings.

[[images/chef-fw-demo-1-create-repo.png]]


<a name="step2" />

# Step 2. Enable Firewall for the New Proxy Repo

[[images/chef-fw-demo-2-enable-firewall.png]]

<a name="step3" />

# Step 3. Run the Docker Image in Interactive Mode

    docker run -it --rm chef/chefdk

<a name="step4" />

# Step 4. Use the knife command line to set up the repo sources

Then create `~/.chef/knife.rb` to

    knife[:supermarket_site] = 'http://host.docker.internal:8081/repository/chef-supermarket-proxy/'
       
<a name="step5" />

# Step 5. Use cabal to Install a package

    knife supermarket download mysql


[[images/chef-fw-demo-5-install-package.png]]

Observe the inbound requests to NXRM in the **request.log** file:

    172.17.0.1 - - [13/Nov/2020:03:29:40 +0000] "GET /repository/chef-supermarket-proxy//api/v1/cookbooks/mysql HTTP/1.1" 200 - 9165 2804 "Chef Infra Client Knife/15.12.22 (ruby-2.6.6-p146; ohai-15.12.0; x86_64-linux; +https://chef.io)"
    172.17.0.1 - - [13/Nov/2020:03:29:41 +0000] "GET /repository/chef-supermarket-proxy/api/v1/cookbooks/mysql/versions/8.7.4 HTTP/1.1" 200 - 1272 1251 "Chef Infra Client Knife/15.12.22 (ruby-2.6.6-p146; ohai-15.12.0; x86_64-linux; +https://chef.io)"
    172.17.0.1 - - [13/Nov/2020:03:29:43 +0000] "GET /repository/chef-supermarket-proxy/api/v1/cookbooks/mysql/versions/8.7.4/download HTTP/1.1" 200 - 25121 1560 "Chef Infra Client Knife/15.12.22 (ruby-2.6.6-p146; ohai-15.12.0; x86_64-linux; +https://chef.io)"

<a name="step6" />

# Step 6. Browse the Proxy Repo

[[images/chef-fw-demo-6-browse-repo.png]]

<a name="step7" />

# Step 7. Go to the Firewall Report

Repo List

[[images/chef-fw-demo-7a-repo-list.png]]
  
IQ Server Report
  
[[images/chef-fw-demo-7b-iq-report.png]]  


<a name="step8" />

# Step 8. Test Quarantine

| Not Supported |
| --- |

  
<a name="step9" />

# Step 9. Notes

## You can view the component information panel (CIP) right in NXRM

| Not Supported |
| --- |  
