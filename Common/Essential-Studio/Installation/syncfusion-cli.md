---
layout: post
title: Syncfusion CLI | Syncfusion
description: Learn how to install and use the Syncfusion CLI to create, configure, and manage Syncfusion projects.
platform: common
control: Essential Studio
documentation: ug
keywords: Syncfusion CLI, sf, project creation, React, Angular, Vue, TypeScript
---

# Syncfusion CLI

The Syncfusion<sup style="font-size:70%">&reg;</sup> CLI is a command-line tool for creating and managing projects with Syncfusion<sup style="font-size:70%">&reg;</sup> components.

The CLI supports React, Angular, Vue, and TypeScript projects. It can create projects, add components, switch themes, configure MCP, install component skills, show project information, manage licenses, and check for CLI updates.

## Prerequisites

Install the following tools before using the CLI:

* Node.js 22.12 or later
* npm

## Install the CLI

Install the CLI globally from npm:

```bash
npm install -g @syncfusion/syncfusion-cli
```

Verify the installation:

```bash
sf --version
```

View the available commands:

```bash
sf --help
```

## Start the CLI

Run the CLI without a command to open interactive mode:

```bash
sf
```

Interactive mode guides you through project creation and other common actions. It also provides access to component, theme, MCP, skills, license, information, and upgrade workflows.

Use `sf help` to show the command help from a command prompt.

## Create a project

Use `sf new` with the project name and required options:

```bash
sf new <app-name> --framework <framework> [options]
```

For example, create a React Vite project with a Grid template:

```bash
sf new my-react-app --framework react --project-type vite --type ts --template grid --theme material3 --styling css
```

The following framework and project types are supported:

| Framework | Project type | Language |
| --- | --- | --- |
| `react` | `vite` or `nextjs` | JavaScript or TypeScript |
| `angular` | Not applicable | TypeScript |
| `vue` | Not applicable | JavaScript or TypeScript |
| `typescript` | Vite | TypeScript |

The CLI uses the following defaults when options are omitted:

| Setting | Non-interactive default | Interactive default |
| --- | --- | --- |
| Framework | `react` | `react` |
| React project type | `vite` | `vite` |
| React language | JavaScript | TypeScript |
| Vue language | JavaScript | TypeScript |
| Angular language | TypeScript | TypeScript |
| Template | `empty` | `empty` |
| Theme | `material3` | `material3` |
| Styling | `css` | `css` |
| MCP | Disabled | Disabled |
| Skills | Disabled | Disabled |
| Install and start | Disabled | Prompted |

Use `--yes` to skip prompts and use the non-interactive defaults:

```bash
sf new my-app --framework react --yes
```

Use `--start` to install dependencies and start the development server after project creation:

```bash
sf new my-app --framework react --template grid --start
```

Use `--no-start` to skip dependency installation and the development server:

```bash
sf new my-app --framework react --no-start
```

### Project creation options

| Option | Description | Supported values |
| --- | --- | --- |
| `--appname <appName>` | Sets the application name as a flag. | Any valid application name |
| `--framework <framework>` | Sets the framework. | `react`, `angular`, `vue`, `typescript` |
| `--project-type <projectType>` | Sets the React project type. | `vite`, `nextjs` |
| `--type <type>` | Sets the project language. | `js`, `ts` |
| `--ts` | Uses TypeScript. | No value |
| `--js` | Uses JavaScript. | No value |
| `--template <template>` | Sets the starter template. | `empty`, `grid`, `chart`, `scheduler`, `gantt`, `file-manager`, `diagram`, `rich-text-editor`, `pdf-viewer`, `docx-editor`, `spreadsheet-editor` |
| `--theme <theme>` | Sets the Syncfusion theme. | `material3`, `fluent2`, `bootstrap5.3`, `tailwind3` |
| `--styling <styling>` | Sets the stylesheet format. | `css`, `scss` |
| `--mcp <editor>` | Configures MCP for an editor. | `all`, `vs-code`, `code-studio`, `cursor`, `jetbrains` |
| `--no-mcp` | Disables MCP configuration. | No value |
| `--skills` | Installs component skills. | No value |
| `--no-skills` | Disables component skill installation. | No value |
| `--start` | Installs dependencies and starts the development server. | No value |
| `--no-start` | Skips dependency installation and server startup. | No value |
| `-y, --yes` | Skips prompts and uses defaults. | No value |

The `--project-type` option is supported only for React projects.

## Add a component

Run `sf add` from the project folder to add a component to an existing Syncfusion project:

```bash
sf add <component>
```

For example:

```bash
sf add grid
```

The following components are supported:

* `grid`
* `chart`
* `scheduler`
* `gantt`
* `file-manager`
* `diagram`
* `rich-text-editor`
* `pdf-viewer`
* `docx-editor`
* `spreadsheet-editor`

If the component is omitted, the CLI prompts you to select one.

The CLI detects the framework, language, styling, theme, and components from `syncfusion.config.json`. If the file is not present, it attempts to detect the project from the package and source files.

## Switch a theme

Run `sf theme switch` from the project folder:

```bash
sf theme switch <theme>
```

For example:

```bash
sf theme switch tailwind3
```

Supported themes are `material3`, `fluent2`, `bootstrap5.3`, and `tailwind3`.

If the theme is omitted, the CLI prompts you to select one.

## Show project information

Run `sf info` from the project folder:

```bash
sf info
```

The command displays the CLI version, Node.js and npm versions, detected project settings, Syncfusion packages, and the latest Syncfusion package version.

## Configure MCP

Run `sf mcp init` from the project folder to configure the Syncfusion MCP server:

```bash
sf mcp init <editor>
```

For example:

```bash
sf mcp init vs-code
```

Supported editor values are `all`, `vs-code`, `code-studio`, `cursor`, and `jetbrains`. If the editor is omitted, the CLI prompts you to select one.

The CLI creates the MCP configuration for the detected framework. Add your Syncfusion API key to the generated configuration before starting the MCP server.

For editor setup and MCP capabilities, see the platform-specific MCP documentation:

* [React MCP server](https://ej2.syncfusion.com/react/documentation/mcp)
* [Angular MCP server](https://ej2.syncfusion.com/angular/documentation/mcp)
* [Vue MCP server](https://ej2.syncfusion.com/vue/documentation/mcp)
* [TypeScript MCP server](https://ej2.syncfusion.com/documentation/mcp)

## Install component skills

Run `sf skills install` from the project folder:

```bash
sf skills install
```

The CLI prompts you to install all skills or select skills for the detected framework.

## Manage licenses

Run `sf license` to open the interactive license and account menu:

```bash
sf license
```

The menu provides the following actions:

* Activate a license.
* View cached license information.
* Sign in to Syncfusion.
* Sign out of Syncfusion.

You can also run each action directly.

### Activate a license

Sign in, download the licenses for the detected packages, and activate the project:

```bash
sf license activate
```

The command writes the activation key to `syncfusion-license.txt` and license metadata to `.syncfusion/license-meta.json`. The CLI adds both entries to `.gitignore`.

Use `-y` or `--yes` to automatically confirm prompts, such as trial setup:

```bash
sf license activate --yes
```

Use `--file` to activate from `syncfusion-license.txt` in the current project folder:

```bash
sf license activate --file
```

Use `--file` with an absolute path to activate from a custom license file:

```bash
sf license activate --file "D:\license.txt"
```

The `--file` option skips sign-in and license download.

Use `--json` to print a structured activation result:

```bash
sf license activate --json
```

### View cached licenses

View the license metadata stored in the project:

```bash
sf license view
```

This command reads local files only and does not make a network request. Use `--json` to print a structured result.

### Sign in and sign out

Sign in through the default browser:

```bash
sf login
```

Clear the local session and Syncfusion SSO browser session:

```bash
sf logout
```

## Check for CLI updates

Check npm for a newer CLI version:

```bash
sf upgrade
```

The command prints the install command for the latest version. It does not update the CLI automatically.

## Platform-specific documentation

The common CLI article explains shared commands and options. Use the platform-specific documentation for framework setup, component configuration, and component APIs:

* [React Vite getting started](https://ej2.syncfusion.com/react/documentation/getting-started/vite)
* [React Next.js getting started](https://ej2.syncfusion.com/react/documentation/getting-started/nextjs)
* [Angular getting started](https://ej2.syncfusion.com/angular/documentation/getting-started/angular-cli)
* [Vue getting started](https://ej2.syncfusion.com/vue/documentation/getting-started/vue-3-js-composition)
* [TypeScript getting started](https://ej2.syncfusion.com/documentation/getting-started/quick-start)

## Troubleshooting

* **No package.json found:** Run project commands from the project folder or a child folder.
* **No Syncfusion project detected:** Create a project with `sf new`, or run the command in a project that contains Syncfusion packages.
* **Invalid framework or option:** Run `sf new --help` to view the supported values.
* **MCP server does not start:** Add the Syncfusion API key to the generated MCP configuration and start the server from your editor.
* **License activation fails:** Confirm that the project contains Syncfusion packages. For file-based activation, verify that the path is absolute and that the license file exists.
* **Dependencies are not installed:** Run `npm install` in the project folder, or create the project again with `--start`.
