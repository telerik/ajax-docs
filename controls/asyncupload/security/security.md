---
title: Security
page_title: Security - RadAsyncUpload
description: Check our Web Forms article about Apply security in RadAsyncUpload and enforce information encryption to prevent attacks.
slug: asyncupload-security
components: ["asyncupload"]
tags: security
published: True
position: 14
---

# Security

This article explains how to ensure information about the RadAsyncUpload configuration is secure and non-readable. Its transmission between the client and the server must be encrypted and impossible to decode, so the data cannot be used by a malicious entity in an attack against the server.

Configuration information includes temporary and target folder on the server, allowed file extensions and the type of the file metadata object (by default, a class from the Telerik.Web.UI.dll assembly).

>note As of **Q1 2026**, RadAsyncUpload also includes built-in **CSRF (Cross-Site Request Forgery) protection**. It validates each upload request against a session-based token generated when the control renders, preventing malicious sites from submitting unauthorized uploads on behalf of authenticated users. CSRF protection is enabled by default and requires session state - see [CSRF Protection]({%slug asyncupload-csrf-protection%}) for configuration details and migration notes.

This article contains the following sections:

* [Recommended Settings](#recommended-settings)
* [Configuration Keys Details](#configuration-keys-details)
	* [ConfigurationEncryptionKey](#configurationencryptionkey)
	* [ConfigurationHashKey (obsolete in 2026.2.708+)](#configurationhashkey)
	* [AllowedCustomMetaDataTypes](#allowedcustommetadatatypes)
	* [DisableAsyncUploadHandler](#disableasyncuploadhandler)
* [FAQ](#frequently-asked-questions)


## Recommended Settings

>caution The custom-key recommendations in this article apply to Telerik UI for ASP.NET AJAX **2026.2.708 and later**. For earlier releases, review the [July 2026 Security Bulletin]({%slug kb-security-critical-rce-chain-bulletin-july-2026%}) and follow its version-specific mitigation before adding, removing, or changing custom keys. The bulletin provides specific guidance for v2026.2.514 and earlier.

For **2026.2.708 and later**, set a custom `Telerik.AsyncUpload.ConfigurationEncryptionKey`. If your application uses custom metadata classes, configure `Telerik.Upload.AllowedCustomMetaDataTypes` as described in the [Metadata Type Whitelisting](#allowedcustommetadatatypes) section.

>tip You can use the IIS MachineKey Validation Key generator to get the encryption keys (make sure to avoid the ,IsolateApps portion): ![Generate a strong key](../images/generate-keys-iis.png) You can see the steps of how to generate the security keys in this [YouTube video](https://www.youtube.com/watch?v=J18zDKtiBFE). Do not forget to select the *HMACSHA256* validation method that is the recommended one to generate the keys.

The following `appSettings` example is for **2026.2.708 and later**:

````web.config
<appSettings>
        <add key="Telerik.AsyncUpload.ConfigurationEncryptionKey" value="YOUR-FIRST-UNIQUE-STRONG-RANDOM-VALUE-UNIQUE-TO-YOUR-APP&" />
        <add key="Telerik.Upload.AllowedCustomMetaDataTypes" value="Telerik.Web.UI.AsyncUploadConfiguration" />
</appSettings>
````

>tip You can [encrypt the appSettings section in the web.config](https://www.telerik.com/support/kb/aspnet-ajax/details/how-to-encrypt-the-telerik-appsettings-keys).

>tip In case you do not use RadAsyncUpload, you can **disable file uploads for your application** via the [Telerik.Web.DisableAsyncUploadHandler key](#disableasyncuploadhandler) web.config switch.

## Configuration Keys Details

The information below provides more details on the available keys and their usage.

>important If the application uses `machineKey`, configure the same explicit `machineKey` settings on every node in a web farm.


Available keys:

* [ConfigurationEncryptionKey](#configurationencryptionkey)
* [ConfigurationHashKey (obsolete in 2026.2.708+)](#configurationhashkey)
* [AllowedCustomMetaDataTypes](#allowedcustommetadatatypes)
* [DisableAsyncUploadHandler](#disableasyncuploadhandler)

>caution The appSettings names `Telerik.AsyncUpload.ConfigurationHashKey` and `Telerik.AsyncUpload.EnableSecurity` are not recognized by RadAsyncUpload and are ignored. This article covers security-related settings, not every setting available to RadAsyncUpload.

### ConfigurationEncryptionKey

For **2026.2.708 and later**, set a custom encryption key for `Telerik.AsyncUpload.ConfigurationEncryptionKey`:

````web.config
<appSettings>
	<add key="Telerik.AsyncUpload.ConfigurationEncryptionKey" value="YOUR-FIRST-UNIQUE-STRONG-RANDOM-VALUE-UNIQUE-TO-YOUR-APP&" />
</appSettings>
````

>tip You can [use the IIS MachineKey Validation Key generator to get the encryption keys (make sure to avoid the ,IsolateApps portion)](../images/generate-keys-iis.png).

For earlier releases, follow the version-specific guidance in the [July 2026 Security Bulletin]({%slug kb-security-critical-rce-chain-bulletin-july-2026%}) before adding or changing custom keys.


### ConfigurationHashKey

>important `Telerik.Upload.ConfigurationHashKey` is no longer read in **2026.2.708 and later** and can be removed from `web.config`. For earlier releases, its handling depends on the version and security state. Follow the [July 2026 Security Bulletin]({%slug kb-security-critical-rce-chain-bulletin-july-2026%}) mitigation before changing custom keys.

### AllowedCustomMetaDataTypes

As of **R3 2019 SP1**, the metadata classes (upload configurations) can be whitelisted. That allows the application to use only the metadata classes from a whitelisted collection of configurations.

>important If you add any types, you must add all types that you use, otherwise those that are not whitelisted will throw a *[The cryptographic operation has failed!](https://docs.telerik.com/devtools/aspnet-ajax/knowledge-base/asyncupload-the-cryptographic-operation-has-failed-error-after-upgrade)* error when uploading.

There are several situations when you may be using a custom metadata class, you can read more on the most common cases in the following resources. This can help you determine whether you have such code in your application for any purpose. If you do, read the information after this list to see how to apply whitelisting for them.

* [Sending custom information to and from a custom handler]({%slug asyncupload/how-to/how-to-extend-the-radasyncupload-handler%}#send-custom-information-to-and-from-the-handler)
* [Capturing file upload errors from a custom handler](https://www.telerik.com/support/kb/aspnet-ajax/upload-(async)/details/how-to-capture-file-upload-errors-with-custom-handler)
* [Preserving upload configuration across postbacks]({%slug asyncupload/how-to/how-to-preserve-upload-configuration%})

To whitelist your custom types, add the `Telerik.Upload.AllowedCustomMetaDataTypes` key in the `appSettings` section of the `web.config`. As a value for the key, provide the metadata class full name, including the namespace, in a list delimited by a semicolon (`;`). The built-in type that we use out-of-the-box is always whitelisted. For an easy way to obtain the fully qualified name of the configuration class you need to add, check the example in the following KB article:

* [The cryptographic operation has failed!](https://docs.telerik.com/devtools/aspnet-ajax/knowledge-base/asyncupload-the-cryptographic-operation-has-failed-error-after-upgrade)

>caption Whitelist custom metadata types

````web.config
<appSettings>
    <add key="Telerik.Upload.AllowedCustomMetaDataTypes" value="SomeNameSpace.SampleAsyncUploadConfiguration;SomeOtherNameSpace.OtherAsyncUploadConfiguration" />
</appSettings>
````


>note This is an additional security measure and it does not replace setting the [main custom encryption keys](#recommended-settings).

Failure to deserialize a custom metadata type will also throw a `CryptographicException` on the server and the handler request will fail, resulting in a `The cryptographic operation has failed!` error on the client.

[Custom handlers]({%slug asyncupload/how-to/how-to-extend-the-radasyncupload-handler%}) **are** affected by this feature.


### DisableAsyncUploadHandler

You can disable file uploads through RadAsyncUpload's built-in configuration altogether. This feature is available as of **R2 2017 SP2 (2017.2.711)**.

Setting the `Telerik.Web.DisableAsyncUploadHandler` key to `true` disables the built-in RadAsyncUpload handler that is used for storing files in the temporary folder before they are moved to the target folder.

When you set this key to `true`, no files can be uploaded to the default handler (`Telerik.Web.UI.WebResource.axd`) and async upload requests to it will return a 404 error. You may want to handle the [OnClientFileUploadFailed event]({%slug asyncupload/client-side-programming/onclientfileuploadfailed%}) to prevent the page from throwing JavaScript errors.

[Custom handlers]({%slug asyncupload/how-to/how-to-extend-the-radasyncupload-handler%}) are **not** affected by this feature and you can still use them to upload and save files with the desired level of security.

>caption How to disable (make unavailable) the default Async Upload handler so no files can be uploaded through it.

````web.config
<appSettings>
	<add key="Telerik.Web.DisableAsyncUploadHandler" value="true"/>
</appSettings>
````

## Frequently Asked Questions

* *How to generate the security keys?* - See the [Generate security keys for RadAsyncUpload (Telerik UI for ASP.NET AJAX) video](https://www.youtube.com/watch?v=J18zDKtiBFE).
* *How to find what version of the Telerik the website used?* - see this article [How to find out which is the used version of Telerik.Web.UI in the web application](https://www.telerik.com/products/aspnet-ajax/documentation/knowledge-base/common-assembly-version).
* *Am I supposed to decrypt the RadAsyncUpload settings?* - No. The control handles its configuration automatically. For **2026.2.708 and later**, see [ConfigurationEncryptionKey](#configurationencryptionkey). For earlier releases, follow the version-specific guidance in the [July 2026 Security Bulletin]({%slug kb-security-critical-rce-chain-bulletin-july-2026%}) before changing custom keys.
* *A security scan reports that a POST request to `Telerik.Web.UI.WebResource.axd?type=rau` with a malformed `rauPostData` payload returns "The cryptographic operation has failed!". Does this confirm the application is patched?* - No conclusion about patch status can be drawn from that response alone. It shows only that this request was rejected. Verify the deployed Telerik.Web.UI version and configuration against the [July 2026 Security Bulletin]({%slug kb-security-critical-rce-chain-bulletin-july-2026%}) and the [CVE-2019-18935 advisory](https://www.telerik.com/support/kb/aspnet-ajax/details/allows-javascriptserializer-deserialization). If the response also shows a stack trace, configure `<customErrors mode="On" />` (or `RemoteOnly`) and `<compilation debug="false">` in `web.config`. If the application does not use RadAsyncUpload, you can also [disable the handler](#disableasyncuploadhandler).
* *How to secure the uploaded files?* - The AsyncUpload does not manipulate the files itself. The files need to be secured manually either on a postback as explained in [How to manipulate the uploaded files]({%slug asyncupload/how-to/how-to-manipulate-the-uploaded-files%}) and/or by implementing a [Custom RadAsyncUpload Handler]({%slug asyncupload/how-to/how-to-extend-the-radasyncupload-handler%}).
* *How large (in bits or bytes) should these keys be?* - Use a strong, unique random value for each key. See the key-generation guidance above.
* *Is there a scanner to detect CVE-2019-18935 in my system* - While Progress Telerik does not offer and support a vulnerability detection scanner, there is a [third-party scanner](https://github.com/ThanHuuTuan/Telerik_CVE-2019-18935) that you can try at your own risk.
* *Should I keep using the machine key fallback, or set custom keys?* - For **2026.2.708 and later**, see the custom-key recommendations in this article. For earlier releases, follow the version-specific guidance in the [July 2026 Security Bulletin]({%slug kb-security-critical-rce-chain-bulletin-july-2026%}) before changing keys. If `machineKey` is used in a web farm, configure identical explicit settings on every node.
* *Is RadUpload vulnerable to any known security issues?* - While [RadUpload]({%slug upload/overview%}) does not have known vulnerabilities, it has been discontinued in June 2013 (Q2’13) in favor of RadAsyncUpload and because of that, we do not recommend using it.
* *Where do we find a complete list of the known vulnerabilities?* - The KB articles below discuss all the known vulnerabilities in the Telerik AJAX controls:
    * [RadAsyncUpload AsyncUploadTypeName Type Resolution Vulnerability (CVE-2026-13181)](https://www.telerik.com/products/aspnet-ajax/documentation/knowledge-base/kb-security-rau-asyncuploadtypename-deserialization-cve-2026-13181)
    * [RadAsyncUpload Client-State Decrypt-vs-Parse Oracle Vulnerability (CVE-2026-13182)](https://www.telerik.com/products/aspnet-ajax/documentation/knowledge-base/kb-security-rau-padding-oracle-cve-2026-13182)
    * [RadAsyncUpload Upload Metadata Timing Oracle Vulnerability (CVE-2026-13183)](https://www.telerik.com/products/aspnet-ajax/documentation/knowledge-base/kb-security-rau-timing-oracle-cve-2026-13183)
    * [RadAsyncUpload Default HMAC Key Fallback Vulnerability (CVE-2026-13184)](https://www.telerik.com/products/aspnet-ajax/documentation/knowledge-base/kb-security-rau-unauth-deserialization-chain-cve-2026-13184)
	* [Allows JavaScriptSerializer Deserialization (CVE-2019-18935)](https://www.telerik.com/support/kb/aspnet-ajax/details/allows-javascriptserializer-deserialization)
	* [Blue Mockingbird Vulnerability Picks up Steam—Telerik Guidance blog post (CVE-2019-18935)](https://www.telerik.com/blogs/blue-mockingbird-vulnerability-telerik-guidance)
	* [Unrestricted File Upload (CVE-2014-2217 and CVE-2017-11317)](https://www.telerik.com/support/kb/aspnet-ajax/upload-(async)/details/unrestricted-file-upload)
	* [Cryptographic Weakness (CVE-2017-9248)](https://www.telerik.com/support/kb/aspnet-ajax/details/cryptographic-weakness)
	* [Insecure Direct Object Reference (CVE-2017-11357)](https://www.telerik.com/support/kb/aspnet-ajax/upload-(async)/details/insecure-direct-object-reference)
	* Other places to check for Telerik related vulnerabilities are the CVE databases such as [https://www.cvedetails.com/vulnerability-list/vendor_id-14130/Telerik.html](https://www.cvedetails.com/vulnerability-list/vendor_id-14130/Telerik.html) and [https://nvd.nist.gov/vuln/data-feeds](https://nvd.nist.gov/vuln/data-feeds) as advised by the [First 5 Tips for Building Secure (Web) Apps](https://www.telerik.com/blogs/first-5-tips-for-building-secure-web-apps) blog post.
* *Are there any other Security articles to check* - Yes, please review the following resources:
	* [Mandatory Additions to the web.config]({%slug general-information/web-config-settings-overview%})
	* [RadEditor Security](https://docs.telerik.com/devtools/aspnet-ajax/controls/editor/functionality/dialogs/security)
	* [RadFileExplorer Security](https://docs.telerik.com/devtools/aspnet-ajax/controls/fileexplorer/security).


## See Also

* [Security Overview](https://www.telerik.com/products/aspnet-ajax/documentation/security/security-information)
* [web.config Settings Overview]({%slug general-information/web-config-settings-overview%})
* [Create a Custom Handler for RadAsyncUpload]({%slug asyncupload/how-to/how-to-extend-the-radasyncupload-handler%})
* [The cryptographic operation has failed! error](https://docs.telerik.com/devtools/aspnet-ajax/knowledge-base/asyncupload-the-cryptographic-operation-has-failed-error-after-upgrade)
* [Blue Mockingbird Vulnerability Picks up Steam—Telerik Guidance blog post](https://www.telerik.com/blogs/blue-mockingbird-vulnerability-telerik-guidance)
* [Allows JavaScriptSerializer Deserialization (CVE-2019-18935)](https://www.telerik.com/support/kb/aspnet-ajax/details/allows-javascriptserializer-deserialization)
* [RadAsyncUpload Client-State Decrypt-vs-Parse Oracle Vulnerability (CVE-2026-13182)]({%slug kb-security-rau-padding-oracle-cve-2026-13182%})
* [Progress’ Security Practices for Vulnerability Communications and Remediation](https://www.telerik.com/blogs/progress-security-practices-vulnerability-communications-remediation)
* [Unrestricted File Upload (CVE-2014-2217 and CVE-2017-11317)](https://www.telerik.com/support/kb/aspnet-ajax/upload-(async)/details/unrestricted-file-upload)
* [Cryptographic Weakness (CVE-2017-9248)](https://www.telerik.com/support/kb/aspnet-ajax/details/cryptographic-weakness)
* [Insecure Direct Object Reference (CVE-2017-11357)](https://www.telerik.com/support/kb/aspnet-ajax/upload-(async)/details/insecure-direct-object-reference)
* [RadEditor Security](https://docs.telerik.com/devtools/aspnet-ajax/controls/editor/functionality/dialogs/security)
* [RadFileExplorer Security](https://docs.telerik.com/devtools/aspnet-ajax/controls/fileexplorer/security)
* [First 5 Tips for Building Secure (Web) Apps blog post](https://www.telerik.com/blogs/first-5-tips-for-building-secure-web-apps)
