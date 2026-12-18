---
layout: post
title: Syncfusion CLI | Syncfusion
description: Learn how to install, configure, and use the Syncfusion CLI to streamline development across supported JavaScript and .NET platforms.
platform: common
control: Essential Studio
documentation: ug
keywords: Syncfusion CLI, sf, sfdotnet, project creation, React, Angular, Vue, TypeScript, .NET MAUI, Blazor, WPF, WinForms, WinUI
---

# Syncfusion® CLI Overview

The **Syncfusion<sup style="font-size:70%">&reg;</sup> CLI** is a command-line toolset for creating, configuring, and managing applications with Syncfusion<sup style="font-size:70%">&reg;</sup> components. Users can scaffold projects, add components or packages, and apply themes. They can also configure AI tools and manage licenses from the terminal.

## Key Benefits

- **Project Scaffolding** - Create new projects with Syncfusion<sup style="font-size:70%">&reg;</sup> components and a recommended structure
- **Component & Package Management** - Add Syncfusion<sup style="font-size:70%">&reg;</sup> components or NuGet packages to existing projects
- **Theme Configuration** - Apply built-in Syncfusion<sup style="font-size:70%">&reg;</sup> themes where supported
- **AI & Skills Integration** - Configure Syncfusion<sup style="font-size:70%">&reg;</sup> MCP servers and install component Skills for AI-assisted development
- **License Management** - Sign in, download, and activate Syncfusion<sup style="font-size:70%">&reg;</sup> licenses from the terminal

## Supported Platforms

Syncfusion<sup style="font-size:70%">&reg;</sup> CLI supports the following platforms:

| Platform | CLI Tool | Documentation |
| --- | --- | --- |
| React | `sf` | [Syncfusion CLI in React](https://ej2.syncfusion.com/react/documentation/common/syncfusion-cli) |
| Angular | `sf` | [Syncfusion CLI in Angular](https://ej2.syncfusion.com/angular/documentation/common/syncfusion-cli) |
| Vue | `sf` | [Syncfusion CLI in Vue](https://ej2.syncfusion.com/vue/documentation/common/syncfusion-cli) |
| TypeScript | `sf` | [Syncfusion CLI in TypeScript](https://ej2.syncfusion.com/documentation/syncfusion-cli) |
| .NET MAUI | `sfdotnet` | [Syncfusion CLI in .NET MAUI](https://help.syncfusion.com/maui/dotnet-cli/overview) |
| Blazor | `sfdotnet` | [Syncfusion CLI in Blazor](https://blazor.syncfusion.com/documentation/dotnet-cli/overview) |
| WPF | `sfdotnet` | [Syncfusion CLI in WPF](https://help.syncfusion.com/wpf/dotnet-cli/overview) |
| Windows Forms | `sfdotnet` | [Syncfusion CLI in Windows Forms](https://help.syncfusion.com/windowsforms/dotnet-cli/overview) |
| WinUI 3 | `sfdotnet` | [Syncfusion CLI in WinUI 3](https://help.syncfusion.com/winui/dotnet-cli/overview) |

## Prerequisites

Before installing the Syncfusion<sup style="font-size:70%">&reg;</sup> CLI, ensure the following prerequisites are met:

- **For JavaScript platforms (`sf`)**: [Node.js](https://nodejs.org/en) 22.12 or later (Node.js 24 LTS recommended) and npm
- **For .NET platforms (`sfdotnet`)**: A [.NET SDK](https://dotnet.microsoft.com/en-us/download) compatible with the target project and the required platform workloads

## Installation

Install the CLI tool that matches the target platform:

### JavaScript Platforms (`sf`)

Use `sf` for React, Angular, Vue, and standalone TypeScript projects:

```bash
npm install -g @syncfusion/syncfusion-cli
```

Verify the installation:

```bash
sf --version
```

### .NET Platforms (`sfdotnet`)

Use `sfdotnet` for .NET MAUI, Blazor, WPF, Windows Forms, and WinUI 3 projects:

```bash
dotnet tool install -g Syncfusion.DotNet.Cli
```

Verify the installation:

```bash
sfdotnet --version
```

## See Also

- [Syncfusion Licensing Overview](https://help.syncfusion.com/common/essential-studio/licensing/overview)
- [Syncfusion License Key Registration](https://help.syncfusion.com/common/essential-studio/licensing/how-to-register-in-an-application)
