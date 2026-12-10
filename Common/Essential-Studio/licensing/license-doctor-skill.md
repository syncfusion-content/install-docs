---
layout: post
title: Diagnose Licensing Issues with Syncfusion License Doctor Skill | Syncfusion
description: Learn how to install and use the syncfusion-license-doctor agent skill to diagnose and fix Syncfusion licensing banners, watermarks, and key registration errors.
platform: common
control: Essential Studio
documentation: ug
---

# Diagnose Licensing Issues with Syncfusion License Doctor

The `syncfusion-license-doctor` skill helps an AI coding agent diagnose Syncfusion<sup style="font-size:70%">&reg;</sup> licensing errors, trial banners, and watermarks in your project. It checks whether the problem comes from the license key itself or from how the project registers and loads Syncfusion packages.

## Prerequisites

* **Node.js 18 or later**: Required to run the offline project scanner and JavaScript/ASP.NET Core/ASP.NET MVC key checks.
* **.NET 8 SDK or later**: Required to validate keys for Blazor, .NET MAUI, UWP, WinForms, WPF, WinUI, and the Document and Viewer SDKs (PDF, Word, Excel, PowerPoint, PDF Viewer, Spreadsheet Editor, Document Editor).

## Install the skill

Run the following command in your project workspace to add the skill:

```bash
npx skills add https://github.com/syncfusion/license-doctor-skill.git
```

After installation, describe the licensing issue to your agent in plain text:

```text
My Syncfusion PDF Viewer shows a license banner even though I registered the key.
```

## How the skill diagnoses issues

Most failed licensing fixes change the wrong layer. A new key does not fix a banner caused by a duplicate `ej2-base` package, a demo service URL, or registration that runs after components render. The skill follows a fixed order so it confirms the root cause before changing any files:

<<<<<<< HEAD
1. **Capture the message**: Runs your application, opens pages that render Syncfusion components, and reads the exact banner or watermark text.
2. **Scan the project**:  Inspects your repository for known causes such as duplicate ej2-base copies, late registration, registration in the wrong file, demo service URLs, or global key overrides.
3. **Validate the key**: Checks your license key and reports whether it is valid, expired, invalid, or for a different version. If the key itself is the problem, it stops so you can generate the correct key in your Syncfusion account.
4. **Report and fix**:  When the key is valid, lists each finding in order of severity and proposes fixes. Edits your files only after you approve, then re-checks the project.
5. **Verify the fix**: Re-runs the application to confirm the original banner or watermark no longer appears.
6. **Support handover**: If the issue persists after a full pass, generates a key-free support bundle you can send to Syncfusion support.
=======
1. **Capture the message**: The skill runs your application, opens pages that render Syncfusion components, and reads the exact banner or watermark text.
2. **Scan the project**: The skill inspects your repository for known causes such as duplicate `ej2-base` copies, late registration, registration in the wrong file, demo service URLs, or global key overrides.
3. **Validate the key**: The skill checks your license key and reports whether it is valid, expired, invalid, or for a different version. If the key itself is the problem, it stops so you can generate the correct key in your Syncfusion account.
4. **Report and fix**: When the key is valid, the skill lists each finding in order of severity and proposes fixes. It edits your files only after you approve, then re-checks the project.
5. **Verify the fix**: The skill re-runs the application to confirm the original banner or watermark no longer appears.
6. **Support handover**: If the issue persists after a full pass, the skill generates a key-free support bundle you can send to Syncfusion support.
>>>>>>> 3f581e762ed4294c74ce8863b1056505c684811c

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

`syncfusion-license-doctor` diagnoses existing licensing issues across all platforms. If you are setting up license registration for the first time, use the platform-specific license registration skill from your platform's skill pack (for example, `syncfusion-react-license` in `react-ui-components-skills`).
