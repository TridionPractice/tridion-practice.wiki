#Introduction
When configuring Content Delivery, it is necessary to register the capabilities of the environment with the discovery service. It is useful to be able to read the currently registered capabilities directly from the discovery service. It is possible to do this using the registration tool, but this scripted approach using PowerShell gives an alternative with the potential to be extended into yet more useful tools.

Script#
You can download the script here: [Demo-ContentQueries.ps1](https://github.com/TridionPractice/tridion-practice/blob/master/TridionPowershellScripts/Demo-ContentQueries.ps1)

#Running the script
From the folder where you have downloaded the script, you can call it like this:

`PS > .\Demo-ContentQueries.ps1 -discoveryURL http://cd.local:8082/discovery.svc -client_id cduser -client_secret CDUserP@ssw0rd`

If the client Id and secret are still at their default values, you can omit these parameters.

The output looks like this:

