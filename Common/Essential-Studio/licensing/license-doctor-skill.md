---
layout: post
title: Troubleshoot Licensing Issues with License Doctor | Syncfusion
description: Learn how to install and use the Syncfusion License Doctor skill to troubleshoot licensing banners, watermarks, and license key registration issues.
platform: common
control: Essential Studio
documentation: ug
---

# Troubleshoot Syncfusion Licensing Issues with the License Doctor Skill

The Syncfusion License Doctor skill (`syncfusion-license-doctor`) helps an AI coding agent diagnose Syncfusion<sup style="font-size:70%">&reg;</sup> licensing errors, trial banners, and watermarks in your project. It checks whether the problem comes from the license key itself or from how the project registers and loads Syncfusion packages.

## Prerequisites

* **Node.js 18 or later**: Required to run the offline project scanner and JavaScript/ASP.NET Core/ASP.NET MVC key checks.
* **.NET 8 SDK or later**: Required to validate keys for Blazor, .NET MAUI, UWP, WinForms, WPF, WinUI, and the Document and Viewer SDKs (PDF, Word, Excel, PowerPoint, PDF Viewer, Spreadsheet Editor, Document Editor).

## Install the skill

Run the following command in your project workspace to add the skill:

{% tabs %}
{% highlight bash tabtitle="bash" %}
npx skills add https://github.com/syncfusion/license-doctor-skill.git
{% endhighlight %}
{% endtabs %}

After installation, describe the licensing issue to your agent in plain text:

{% promptcards %}
{% promptcard Troubleshoot Syncfusion License Issues %}
My Syncfusion PDF Viewer shows a license banner even though I registered the key.
{% endpromptcard %}
{% endpromptcards %}

## How the skill diagnoses issues

Most failed licensing fixes change the wrong layer. A new key does not fix a banner caused by a duplicate `ej2-base` package, a demo service URL, or registration that runs after components render. The skill follows a fixed order so it confirms the root cause before changing any files:

1. **Capture the message**: Runs your application, opens pages that render Syncfusion components, and reads the exact banner or watermark text.
2. **Scan the project**:  Inspects your repository for known causes such as duplicate ej2-base copies, late registration, registration in the wrong file, demo service URLs, or global key overrides.
3. **Validate the key**: Checks your license key and reports whether it is valid, expired, invalid, or for a different version. If the key itself is the problem, it stops so you can generate the correct key in your Syncfusion account.
4. **Report and fix**:  When the key is valid, lists each finding in order of severity and proposes fixes. Edits your files only after you approve, then re-checks the project.
5. **Verify the fix**: Re-runs the application to confirm the original banner or watermark no longer appears.
6. **Support handover**: If the issue persists after a full pass, generates a key-free support bundle you can send to Syncfusion support.

## Supported platforms

The skill supports:

* **Web**: React, Angular, Vue, JavaScript/CDN
* **.NET Web**: Blazor, ASP.NET Core, ASP.NET MVC
* **Desktop and Mobile**: WPF, WinForms, WinUI, UWP, .NET MAUI, Xamarin, Flutter
* **Document and Viewer SDKs**: Java, Document SDKs, PDF Viewer SDK

> Flutter 18.3 and later and `Syncfusion.Maui.Toolkit` do not require a license key.

## Key handling and privacy

* The agent never asks you to paste a license key in chat, and it never prints, stores, or commits a key.
* For validation, it creates an empty `.sf-license-check/syncfusion-license.txt` file where you paste your key, and deletes `.sf-license-check/` immediately after the check.
* Your existing `syncfusion-license.txt` file is never modified or deleted.
* The skill never hides or suppresses licensing banners or watermarks.

## Related skills

The `syncfusion-license-doctor` skill diagnoses existing licensing issues across all platforms. If you are setting up license registration for the first time, use the license registration skill for your platform:

| Platform | License skill |
| -------- | ------------- |
| React | [syncfusion-react-license](https://www.skills.sh/syncfusion/react-ui-components-skills/syncfusion-react-license) skill |
| Angular | [syncfusion-angular-license](https://www.skills.sh/syncfusion/angular-ui-components-skills/syncfusion-angular-license) skill |
| Vue | [syncfusion-vue-license](https://www.skills.sh/syncfusion/vue-ui-components-skills/syncfusion-vue-license) skill |
| JavaScript | [syncfusion-javascript-license](https://www.skills.sh/syncfusion/javascript-ui-controls-skills/syncfusion-javascript-license) skill |
| Blazor | [syncfusion-blazor-license](https://www.skills.sh/syncfusion/blazor-ui-components-skills/syncfusion-blazor-license) skill |
| ASP.NET Core | [syncfusion-aspnetcore-license](https://www.skills.sh/syncfusion/aspnetcore-ui-components-skills/syncfusion-aspnetcore-license) skill |
| ASP.NET MVC | [syncfusion-aspnetmvc-license](https://www.skills.sh/syncfusion/aspnetmvc-ui-components-skills/syncfusion-aspnetmvc-license) skill |
| WPF | [syncfusion-wpf-licensing](https://www.skills.sh/syncfusion/wpf-ui-components-skills/syncfusion-wpf-licensing) skill |
| WinForms | [syncfusion-winforms-licensing](https://www.skills.sh/syncfusion/winforms-ui-components-skills/syncfusion-winforms-licensing) skill |
| .NET MAUI | [syncfusion-maui-licensing](https://www.skills.sh/syncfusion/maui-ui-components-skills/syncfusion-maui-licensing) skill |
