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

* Make sure the application uses a strong, explicitly configured `<machineKey>` in the `web.config`, especially in a web farm. You can [use the IIS MachineKey Validation Key generator to get the keys (make sure to avoid the ,IsolateApps portion)](images/generate-keys-iis.png).

* In versions older than **2026.2.708**, also set a custom [`Telerik.Upload.ConfigurationHashKey`](#configurationhashkey). As of 2026.2.708, this key is no longer read.

>important As of **2026.2.708** (R2 2026 SP1), the integrity of the RadCloudUpload configuration is verified by the `MachineKey` API, and the separate `Telerik.Upload.ConfigurationHashKey` setting is no longer used. It is strongly recommended to upgrade to this version or newer. For more information, refer to the [Critical Security Bulletin - July 2026]({%slug kb-security-critical-rce-chain-bulletin-july-2026%}) article.

As an added security measure, as of **R2 2017 SP2**, you can **disable file uploads for your application** via the [Telerik.Web.DisableCloudUploadHandler key](#disableclouduploadhandler) web.config switch.

>tip You can [encrypt the `appSettings` section in the `web.config` file](https://www.telerik.com/support/kb/aspnet-ajax/details/how-to-encrypt-the-telerik-appsettings-keys).

## ConfigurationHashKey

>important The `Telerik.Upload.ConfigurationHashKey` key applies only to versions older than **2026.2.708**. As of 2026.2.708, it is no longer read, and you can remove it from the `web.config` without any effect on the behavior.

In versions older than 2026.2.708, the additional **Telerik.Upload.ConfigurationHashKey** key is used to hash the encrypted text. The value returned from the client is checked in the upload handler for integrity. If the hashing attempt is incorrect, a `new CryptographicException("The hash is not valid!");` exception will be thrown.

````web.config
<appSettings>
	<add key="Telerik.Upload.ConfigurationHashKey" value="YOUR-SECOND-UNIQUE-STRONG-RANDOM-VALUE-UNIQUE-TO-YOUR-APP&" />
</appSettings>
````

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
