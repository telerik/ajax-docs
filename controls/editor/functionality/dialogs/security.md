---
title: Security
page_title: Security - RadEditor
description: Check our Web Forms article about Apply security in RadEditor and enforce information encryption to prevent attacks.
slug: editor/security
components: ["editor"]
previous_url: editor-security
tags: security
published: True
position: 1
---

# Security

This article explains how to ensure information about the RadEditor configuration is secure and non-readable. Its transmission between the client and the server must be encrypted and impossible to decode, so the data cannot be used by a malicious entity in an attack against the server.

Configuration information includes dialog settings and upload configuration.

For **2026.2.708 and later**, configure these `appSettings` keys as applicable:

* set a custom `Telerik.Web.UI.DialogParametersEncryptionKey`.

* set a custom `Telerik.AsyncUpload.ConfigurationEncryptionKey`

For earlier releases, especially v2026.2.514 and earlier, follow the mitigation in the [CVE-2026-13188 advisory]({%slug kb-security-dialoghandler-parameters-tampering-cve-2026-13188%}) before adding, removing, or changing custom keys.

Additionally, you can use `Telerik.Web.UI.FileBrowserAllowedPaths` to enforce containment of the folders that the file browser dialogs (and `RadFileExplorer`) can access on the server—see the [FileBrowserAllowedPaths](#filebrowserallowedpaths) section below.

>important The custom-key recommendations on this page apply to **2026.2.708 and later**. For earlier versions, especially v2026.2.514 and earlier, follow the mitigation in the [CVE-2026-13188 advisory]({%slug kb-security-dialoghandler-parameters-tampering-cve-2026-13188%}) before changing custom keys.
>
>note To generate strong values for the custom keys, follow the steps in the [Generating Keys]({%slug general-information/web-config-settings-overview%}#generating-keys) section. When the `machineKey` is used, configure identical explicit settings on every node in a web farm, as described in the [machineKey]({%slug general-information/web-config-settings-overview%}#machinekey) section.

>tip To add a layer of security on the user actions from the file browser dialogs (such as Image Manager), follow the [RadFileExplorer Security](https://docs.telerik.com/devtools/aspnet-ajax/controls/fileexplorer/security) article. To attach to the `ItemCommand` event, you must use the `FileBrowser` and `MobileImageManager` dialogs as [external dialogs](https://docs.telerik.com/devtools/aspnet-ajax/controls/editor/functionality/dialogs/externaldialogspath-property) and add the file with the event handler and business logic to them. You can find an example in the [item-command-in-external-dialogs.zip](item-command-in-external-dialogs.zip) archive.

>tip You can [encrypt the appSettings section in the web.config](https://www.telerik.com/support/kb/aspnet-ajax/details/how-to-encrypt-the-telerik-appsettings-keys).

## DialogParametersEncryptionKey

For **2026.2.708 and later**, set a custom encryption key for **Telerik.Web.UI.DialogParametersEncryptionKey**:

````XML
<appSettings>
	<add key="Telerik.Web.UI.DialogParametersEncryptionKey" value="YOUR-THIRD-UNIQUE-STRONG-RANDOM-VALUE-UNIQUE-TO-YOUR-APP" />
</appSettings>
````

## ConfigurationEncryptionKey

For **2026.2.708 and later**, set a custom encryption key for **Telerik.AsyncUpload.ConfigurationEncryptionKey**:

````XML
<appSettings>
	<add key="Telerik.AsyncUpload.ConfigurationEncryptionKey" value="YOUR-FIRST-UNIQUE-STRONG-RANDOM-VALUE-UNIQUE-TO-YOUR-APP" />
</appSettings>
````



## ConfigurationHashKey

`Telerik.Upload.ConfigurationHashKey` is no longer read in **2026.2.708 and later** and can be removed from `web.config`. For earlier releases, especially v2026.2.514 and earlier, follow the mitigation in the [CVE-2026-13188 advisory]({%slug kb-security-dialoghandler-parameters-tampering-cve-2026-13188%}) before changing custom keys.

## FileBrowserAllowedPaths

Enforce server-side path containment for the `RadEditor` file browser dialogs (Image Manager, Document Manager, and so on) and `RadFileExplorer` by setting the `Telerik.Web.UI.FileBrowserAllowedPaths` key in the `appSettings` section of `web.config`.

Its value is a semicolon-separated list of virtual path roots. Before any file system access (view, upload, or delete), the server verifies that the resolved path falls within one of these roots. Paths that do not match are discarded before the file system is accessed.

This restriction is independent of the `ViewPaths`, `UploadPaths`, and `DeletePaths` configured on each control. Those properties define the default locations for browsing and uploading. `FileBrowserAllowedPaths` is a separate, server-enforced allowlist that applies regardless of what the control properties specify.

>note This setting is optional (opt-in). When it is not set, all controls behave exactly as before - there is no change for existing applications.

````XML
<appSettings>
	<add key="Telerik.Web.UI.FileBrowserAllowedPaths" value="~/Upload/;~/Images/" />
</appSettings>
````

## Prevent Cross-site Scripting (XSS)

Please check out the dedicated [Prevent Cross-site Scripting (XSS)](https://docs.telerik.com/devtools/aspnet-ajax/controls/editor/managing-content/prevent-cross-site-scripting-(xss)) article to learn how to enable the anti-XSS mechanism of RadEditor.

## See Also

* [web.config Settings Overview]({%slug general-information/web-config-settings-overview%})

* [Prevent Cross-site Scripting (XSS)](https://docs.telerik.com/devtools/aspnet-ajax/controls/editor/managing-content/prevent-cross-site-scripting-(xss))

* [RadAsyncUpload Client-State Decrypt-vs-Parse Oracle Vulnerability (CVE-2026-13182)]({%slug kb-security-rau-padding-oracle-cve-2026-13182%})
