---
layout: post
title: Syncfusion CLI | Syncfusion
description: Learn how to install and use the Syncfusion CLI and Syncfusion .NET CLI for supported web and .NET platforms.
platform: common
control: Essential Studio
documentation: ug
keywords: Syncfusion CLI, sf, sfdotnet, project creation, React, Angular, Vue, TypeScript, .NET MAUI, Blazor, WPF, WinForms, WinUI
---

# Syncfusion CLI

Syncfusion<sup style="font-size:70%">&reg;</sup> provides two command-line tools:

- `sf` creates and manages React, Angular, Vue, and standalone TypeScript projects.
- `sfdotnet` creates and manages .NET MAUI, Blazor, WPF, Windows Forms, and WinUI 3 projects.

Both tools support interactive workflows and direct commands. Use interactive mode to explore the available actions. Use direct commands in scripts, CI jobs, and repeatable setup procedures.

This page explains the shared concepts, installation, commands, and workflows for both tools. Use the platform-specific guides linked below for project templates, supported options, component APIs, and platform prerequisites.

## Choose a CLI

| CLI | Command | Supported platforms |
| --- | --- | --- |
| Syncfusion CLI | `sf` | React, Angular, Vue, and standalone TypeScript |
| Syncfusion .NET CLI | `sfdotnet` | .NET MAUI, Blazor, WPF, Windows Forms, and WinUI 3 |

The tools have separate package names and command names. Do not use `sf` commands for .NET projects or `sfdotnet` commands for JavaScript projects.

## Common capabilities

| Capability | `sf` | `sfdotnet` |
| --- | --- | --- |
| Create a project | Yes | Yes |
| Add a component or package | Yes | Yes |
| Apply a theme | Yes | Platform-specific |
| Configure MCP | Yes | Yes |
| Install component Skills | Yes | Yes |
| Activate a license | Yes | Yes |
| View license information | Yes | Yes |
| Show project or CLI information | Yes | Yes |
| Interactive mode | Yes | Yes |
| Direct command mode | Yes | Yes |

## Prerequisites

### For `sf`

Install the following:

- Node.js 22.12 or later.
- npm.

Node.js 24 LTS is recommended.

### For `sfdotnet`

Install a compatible .NET SDK and the SDK or build tools required by your target platform.

The platform guides contain the exact project prerequisites:

- .NET MAUI projects require the MAUI workload and supported target framework.
- Blazor projects require the installed Microsoft Blazor templates and a compatible .NET SDK.
- WPF and Windows Forms projects require a supported Windows development environment.
- WinUI 3 projects require the Windows App SDK prerequisites.

MCP setup requires .NET SDK 8 or later. Component Skills installation requires Node.js 22.20 or later.

## Install the CLIs

### Install `sf`

Install the JavaScript CLI globally:

```bash
npm install -g @syncfusion/syncfusion-cli
```

Verify the installation:

```bash
sf --version
```

View the command help:

```bash
sf --help
```

### Install `sfdotnet`

Install the .NET CLI as a global .NET tool:

```bash
dotnet tool install -g Syncfusion.DotNet.Cli
```

Verify the installation:

```bash
sfdotnet --version
```

View the command map:

```bash
sfdotnet help
```

### Update an installed CLI

Use npm to update `sf`:

```bash
npm install -g @syncfusion/syncfusion-cli
```

Use the .NET tool update command for `sfdotnet`:

```bash
dotnet tool update -g Syncfusion.DotNet.Cli
```

Run the version command after updating.

## Interactive and direct command workflows

Run a CLI without a command to open its interactive menu:

```bash
sf
```

```bash
sfdotnet
```

Interactive mode is useful when you want to select a platform, project type, component, theme, or other option from a prompt.

Use direct commands when:

- The required values are already known.
- The command must run without prompts.
- The setup is repeated in scripts or CI.
- The command is stored in a README or build pipeline.

For example, use `--yes` with `sf` to skip prompts and use defaults:

```bash
sf new my-app --framework react --yes
```

Use `--no-interactive` with `sfdotnet` to prevent prompts:

```bash
sfdotnet new maui --name MyMauiApp --control datagrid --no-interactive
```

If a required value is missing in non-interactive mode, the CLI reports an error instead of prompting.

## Use the `sf` CLI

The `sf` CLI supports React, Angular, Vue, and standalone TypeScript projects.

### Create a project

The general project command is:

```bash
sf new <app-name> --framework <framework> [options]
```

Create a React Vite project with a Grid template:

```bash
sf new my-react-app --framework react --project-type vite --type ts --template grid --theme material3 --styling css
```

Create a Vue project with defaults:

```bash
sf new my-vue-app --framework vue
```

Create an Angular project and skip prompts:

```bash
sf new my-angular-app --framework angular --yes
```

Create a standalone TypeScript project:

```bash
sf new my-typescript-app --framework typescript
```

### Supported project types

| Framework | Project type | Language |
| --- | --- | --- |
| React | `vite` or `nextjs` | JavaScript or TypeScript |
| Angular | Not applicable | TypeScript |
| Vue | Not applicable | JavaScript or TypeScript |
| Standalone TypeScript | `vite` | TypeScript |

The `--project-type` option is supported only for React projects.

### Project creation options

| Option | Description |
| --- | --- |
| `--appname <appName>` | Sets the application name. |
| `--framework <framework>` | Sets `react`, `angular`, `vue`, or `typescript`. |
| `--project-type <projectType>` | Sets the React project type to `vite` or `nextjs`. |
| `--type <type>` | Sets the language to `js` or `ts`. |
| `--ts` | Uses TypeScript. |
| `--js` | Uses JavaScript. |
| `--template <template>` | Selects a starter template. |
| `--theme <theme>` | Selects a theme. |
| `--styling <styling>` | Selects `css` or `scss`. |
| `--mcp <editor>` | Configures MCP for an editor. |
| `--no-mcp` | Disables MCP configuration. |
| `--skills` | Installs component Skills. |
| `--no-skills` | Disables component Skills installation. |
| `--start` | Installs dependencies and starts the development server. |
| `--no-start` | Skips dependency installation and server startup. |
| `-y, --yes` | Uses defaults and skips prompts. |

Supported templates:

- `empty`
- `grid`
- `chart`
- `scheduler`
- `gantt`
- `file-manager`
- `diagram`
- `rich-text-editor`
- `pdf-viewer`
- `docx-editor`
- `spreadsheet-editor`

Supported themes:

- `material3`
- `fluent2`
- `bootstrap5.3`
- `tailwind3`

### Project creation defaults

| Setting | Non-interactive default | Interactive default |
| --- | --- | --- |
| Framework | `react` | `react` |
| React project type | `vite` | `vite` |
| React Vite language | JavaScript | TypeScript |
| React Next.js language | TypeScript | TypeScript |
| Vue language | JavaScript | TypeScript |
| Angular language | TypeScript | TypeScript |
| Standalone TypeScript language | TypeScript | TypeScript |
| Template | `empty` | `empty` |
| Theme | `material3` | `material3` |
| Styling | `css` | `css` |
| MCP | Disabled | Disabled |
| Skills | Disabled | Disabled |
| Install and start | Disabled | Prompted |

Use `--start` to install dependencies and start the development server:

```bash
sf new my-app --framework react --template grid --start
```

Use `--no-start` to create the project without installing dependencies or starting the server:

```bash
sf new my-app --framework react --no-start
```

### Add a component to an existing project

Run `sf add` from the project folder:

```bash
sf add <component>
```

For example:

```bash
sf add grid
```

Supported components:

- `grid`
- `chart`
- `scheduler`
- `gantt`
- `file-manager`
- `diagram`
- `rich-text-editor`
- `pdf-viewer`
- `docx-editor`
- `spreadsheet-editor`

If the component is omitted, the CLI prompts you to select one.

The CLI detects the framework and project settings from `syncfusion.config.json`. If the file is not present, it attempts to detect the project from the installed Syncfusion packages and source files.

### Switch a theme

Run `sf theme switch` from the project folder:

```bash
sf theme switch <theme>
```

For example:

```bash
sf theme switch tailwind3
```

If the theme is omitted, the CLI prompts you to select one.

### Configure MCP

Run `sf mcp init` from the project folder:

```bash
sf mcp init <editor>
```

For example:

```bash
sf mcp init vs-code
```

Supported editor values:

- `all`
- `vs-code`
- `code-studio`
- `cursor`
- `jetbrains`

The CLI creates the MCP configuration for the detected framework. Add your Syncfusion API key to the generated configuration before starting the MCP server.

### Install component Skills

Run `sf skills install` from the project folder:

```bash
sf skills install
```

The CLI prompts you to install all Skills or select Skills for the detected framework.

### Show project information

Run `sf info` from the project folder:

```bash
sf info
```

The command displays the CLI version, Node.js and npm versions, detected project settings, Syncfusion packages, and the latest available package version.

### Manage licenses

Open the interactive license menu:

```bash
sf license
```

The menu includes license activation, cached license viewing, sign-in, and sign-out.

Activate the license for the detected project:

```bash
sf license activate
```

The command writes the activation key to `syncfusion-license.txt` and license metadata to `.syncfusion/license-meta.json`. It also adds both entries to `.gitignore`.

Use `--yes` to confirm prompts automatically:

```bash
sf license activate --yes
```

Activate from `syncfusion-license.txt` in the current project folder:

```bash
sf license activate --file
```

Activate from a custom absolute path:

```bash
sf license activate --file "D:\license.txt"
```

The `--file` option skips sign-in and license download.

View cached license information without a network request:

```bash
sf license view
```

Use `--json` to print structured output:

```bash
sf license activate --json
sf license view --json
```

Sign in through the default browser:

```bash
sf login
```

Sign out and clear the local session:

```bash
sf logout
```

### Check for updates

Check npm for a newer CLI version:

```bash
sf upgrade
```

The command prints the install command for the latest version. It does not update the CLI automatically.

## Use the `sfdotnet` CLI

The `sfdotnet` CLI supports .NET MAUI, Blazor, WPF, Windows Forms, and WinUI 3 projects.

### Create a project

The general project command is:

```bash
sfdotnet new <platform> --name <name> [options]
```

Create a .NET MAUI project:

```bash
sfdotnet new maui --name MyMauiApp
```

Create a MAUI project with a DataGrid sample:

```bash
sfdotnet new maui --name MyMauiApp --control datagrid
```

Create a Blazor Web App:

```bash
sfdotnet new blazor --name MyBlazorApp --render-mode server
```

Create a standalone Blazor WebAssembly project:

```bash
sfdotnet new blazor --name MyBlazorApp --app-type webassembly-standalone --control grid charts
```

Create a WPF project:

```bash
sfdotnet new wpf --name MyWpfApp --target-framework net10.0 --control chart datagrid
```

Create a Windows Forms project:

```bash
sfdotnet new winforms --name MyWinFormsApp --target-framework net10.0 --control chart
```

Create a WinUI 3 project:

```bash
sfdotnet new winui --name MyWinUIApp --target-framework net10.0 --control datagrid
```

The platform-specific guide provides the supported project types, target frameworks, languages, themes, control aliases, and templates.

### Platform-specific project behavior

| Platform | Project behavior |
| --- | --- |
| .NET MAUI | Creates MAUI projects and supports control samples. |
| Blazor | Supports Blazor Web App and standalone WebAssembly projects. |
| WPF | Supports C# and Visual Basic projects. |
| Windows Forms | Supports C# and Visual Basic projects. |
| WinUI 3 | Supports C# projects. |

Blazor project types include `web-app` and `webassembly-standalone`. Blazor Web App render modes include `server`, `webassembly`, and `auto`.

### Generate desktop project files without a build

On Linux or macOS, use `--post-action generate --no-restore` when only project files are needed:

```bash
sfdotnet new wpf --name MyWpfApp --post-action generate --no-restore
```

The command generates project files without requiring Windows desktop build tools. Building and running the application still requires a supported Windows environment.

On Windows, omit `--post-action generate` for the normal project creation flow, or specify:

```bash
sfdotnet new wpf --name MyWpfApp --post-action build
```

### Add or update packages

Add a package to an existing project:

```bash
sfdotnet add <platform> <package> --path <project>
```

For example:

```bash
sfdotnet add wpf chart --path ./MyWpfApp
```

Update a package:

```bash
sfdotnet update <platform> <package> --path <project>
```

Package operations manage NuGet references. Control sample generation is selected separately through project creation or the supported control workflow.

Package removal is temporarily unavailable in the current CLI.

### Discover packages

List available packages:

```bash
sfdotnet list <platform> packages
```

List packages installed in a project:

```bash
sfdotnet list <platform> installed --path <project>
```

Search the package catalog:

```bash
sfdotnet search <platform> <text>
```

The CLI accepts package aliases and exact Syncfusion package IDs.

### Configure MCP

Run MCP setup for a platform:

```bash
sfdotnet mcp init <platform>
```

For example:

```bash
sfdotnet mcp init maui --client vscode --key-file "D:\syncfusion-api-key.txt"
```

Supported client values:

- `vscode`
- `cursor`
- `codestudio`
- `claude-code`

MCP setup requires a separate API-key file outside the workspace. The API key is not the product license key and is not the account session created by `sfdotnet login`.

### Install component Skills

Run Skills installation for a platform:

```bash
sfdotnet skills install <platform>
```

For example:

```bash
sfdotnet skills install maui
```

Use `--agent`, `--skill`, `--all`, `--global`, `--yes`, or `--list` for direct command control.

### Manage licenses

Sign in through the browser:

```bash
sfdotnet login
```

Activate the license for the packages used by the current project:

```bash
sfdotnet license activate
```

The command detects the project platform and package versions, downloads the applicable license, and registers it in the platform-specific startup file.

Activate from an existing key file:

```bash
sfdotnet license activate --file
```

Activate from a custom absolute path:

```bash
sfdotnet license activate --file "D:\license.txt"
```

View locally cached license information:

```bash
sfdotnet license view
```

Sign out:

```bash
sfdotnet logout
```

### Show CLI and platform information

Show CLI information:

```bash
sfdotnet info
```

Show platform-specific command help:

```bash
sfdotnet help maui
sfdotnet help blazor
sfdotnet help wpf
sfdotnet help winforms
sfdotnet help winui
```

## Platform-specific guides

Use the platform-specific guide for prerequisites, complete command options, control aliases, target frameworks, and project setup:

### JavaScript and web platforms

- [Syncfusion CLI in React](https://ej2.syncfusion.com/react/documentation/common/syncfusion-cli)
- [Syncfusion CLI in Angular](https://ej2.syncfusion.com/angular/documentation/common/syncfusion-cli)
- [Syncfusion CLI in Vue](https://ej2.syncfusion.com/vue/documentation/common/syncfusion-cli)
- [Standalone TypeScript getting started](https://ej2.syncfusion.com/documentation/getting-started/quick-start)

### .NET platforms

- [.NET MAUI CLI guide](https://help.syncfusion.com/maui/dotnet-cli/overview)
- [Blazor CLI guide](https://blazor.syncfusion.com/documentation/dotnet-cli/overview)
- [WPF CLI guide](https://help.syncfusion.com/wpf/dotnet-cli/overview)
- [Windows Forms CLI guide](https://help.syncfusion.com/windowsforms/dotnet-cli/overview)
- [WinUI 3 CLI guide](https://help.syncfusion.com/winui/dotnet-cli/overview)

## Troubleshooting

### `sf` does not detect a project

Run project commands from the project folder or a child folder. Confirm that the project contains a `syncfusion.config.json` file or Syncfusion packages.

### `sf` reports an invalid framework or option

Run `sf new --help` to view the supported values. The `--project-type` option applies only to React projects.

### `sfdotnet` reports an unsupported platform or option

Run `sfdotnet help` for the general command map. Run `sfdotnet help <platform>` for platform-specific options.

### MCP configuration does not connect

Confirm that:

- The API-key file exists outside the workspace.
- The API key is added to the generated MCP configuration.
- The MCP server is started from the editor.
- The required Syncfusion license is active.

### License activation fails

Confirm that the project contains Syncfusion packages. For file-based activation, verify that the path is absolute and that the license file exists.

### Dependencies are not installed

For `sf`, run `npm install` in the project folder, or create the project again with `--start`.

For `sfdotnet`, run the platform-specific restore or build command shown by the CLI.

## Frequently asked questions

### Which CLI should I use?

Use `sf` for React, Angular, Vue, and standalone TypeScript projects. Use `sfdotnet` for .NET MAUI, Blazor, WPF, Windows Forms, and WinUI 3 projects.

### Can I use both CLIs?

Yes. Install both tools if you work with both JavaScript and .NET projects.

### Can I run the CLIs without prompts?

Yes. Use `--yes` with `sf` and `--no-interactive` with `sfdotnet`. Provide all required values in the command.

### Does `sfdotnet` replace `sf`?

No. The tools support separate project ecosystems.

### Can `sfdotnet` remove a package?

Package removal is temporarily unavailable in the current CLI. Use the platform guide for the current package-management workflow.
