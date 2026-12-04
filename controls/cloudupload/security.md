---
title: Security
page_title: Security - RadCloudUpload
description: Check our Web Forms article about Apply security in RadCloudUpload and enforce information encryption to prevent attacks.
slug: cloudupload-security
components: ["cloudupload"]
tags: security
published: True
position: 14
---

# Security

This article explains how to ensure information about the RadCloudUpload configuration is secure and non-readable. Its transmission between the client and the server must be encrypted and impossible to decode, so the data cannot be used by a malicious entity in an attack against the server.

Configuration information includes temporary and target folder on the server, and allowed file extensions.

RadCloudUpload protects its configuration with the .NET `MachineKey` API. To ensure information security with file uploads:

* Make sure the application uses a strong, explicitly configured `<machineKey>` in the `web.config`. In a web farm, configure identical `machineKey` settings on every node. If a request is handled by a node with different key settings, the upload configuration may not be readable. For the recommended algorithms, key lengths, and generation steps, see the [machineKey]({%slug general-information/web-config-settings-overview%}#machinekey) section.

>important `Telerik.Upload.ConfigurationHashKey` is no longer read in **2026.2.708 and later**. For earlier releases, especially v2026.2.514 and earlier, review the [July 2026 Security Bulletin]({%slug kb-security-critical-rce-chain-bulletin-july-2026%}) and follow its version-specific mitigation before changing custom keys.

As an added security measure, as of **R2 2017 SP2**, you can **disable file uploads for your application** via the [Telerik.Web.DisableCloudUploadHandler key](#disableclouduploadhandler) web.config switch.

>tip You can [encrypt the `appSettings` section in the `web.config` file](https://www.telerik.com/support/kb/aspnet-ajax/details/how-to-encrypt-the-telerik-appsettings-keys).

## ConfigurationHashKey

`Telerik.Upload.ConfigurationHashKey` is no longer read in **2026.2.708 and later** and can be removed from `web.config`. For earlier releases, its handling depends on the version and security state. Follow the [July 2026 Security Bulletin]({%slug kb-security-critical-rce-chain-bulletin-july-2026%}) mitigation before changing custom keys.

## DisableCloudUploadHandler


Setting the `Telerik.Web.DisableCloudUploadHandler` key to `true` disables the built-in RadCloudUpload handler that is used for sending files to the server before they are moved to the cloud via the provider. This feature is available as of **R2 2017 SP2**.

When you set this key to `true`, no files can be uploaded to the default handler (`Telerik.Web.UI.WebResource.axd`) and cloud upload requests to it will return a 404 error.

Custom handlers are not affected by this feature and you can still use them to upload and save files.

>caption How to disable (make unavailable) the default Cloud Upload handler so no files can be uloaded.

````web.config
<appSettings>
	<add key="Telerik.Web.DisableCloudUploadHandler" value="true"/>
</appSettings>
````


## See Also

* [web.config Settings Overview]({%slug general-information/web-config-settings-overview%})
