# Docusign Demo Builder: Docusign demo skills for Claude

A Claude Code plugin marketplace, `demo-studio`, with one plugin, Docusign Demo Builder (`docusign-demo-builder`): Claude skills that design and
build Docusign demo assets (eSignature and document templates, web forms, Maestro workflows, CLM, AI agents and more)
from a plain-language request. Each skill loads when a request matches its description.

Skills: `docusign-ai-agent`, `docusign-clm`, `docusign-document-template`, `docusign-esignature-template`, `docusign-gen-salesforce`, `docusign-request-type`, `docusign-solution`, `docusign-webform`, `docusign-workflow`.

## Install

In Claude Code, one command at a time:

**1. Add the catalogue**

```
/plugin marketplace add headlesstestlab/docusign-demo-skills
```

**2. Install**

```
/plugin install docusign-demo-builder@demo-studio
```

**3. Load the skills**

```
/reload-plugins
```

The skills show as `docusign-demo-builder:<skill>`. To check it is installed and see its version, run `/plugin`.

### Step by step

The whole install, recorded in Claude Code (90 seconds, no sound):

![The install in Claude Code: start it, add the catalogue, install docusign-demo-builder, check it, try a prompt, update and remove](docs/install.gif)

After step 1, Claude Code says **Added marketplace: demo-studio**:

![Claude Code after /plugin marketplace add headlesstestlab/docusign-demo-skills: Added marketplace: demo-studio](docs/catalogue-added.png)

Step 2 installs it for you (user scope). Claude Code says **Successfully installed plugin**:

![Claude Code after /plugin install docusign-demo-builder@demo-studio: Successfully installed plugin: docusign-demo-builder@demo-studio (scope: user)](docs/installed.png)

`/skills` lists them, each as `docusign-demo-builder:<skill>`:

![/skills lists the docusign-demo-builder skills, each locked by plugin](docs/skills.png)

Or use the menu instead of step 2: type `/plugin`, search `docusign-demo-builder`, press Enter twice, then **Install for you**:

![The docusign-demo-builder plugin from demo-studio in the /plugin menu, with Install for you (user scope) selected](docs/install-for-you.png)

## Update

A new version is published here when the skills change. To get it:

**1. Update the catalogue**

```
/plugin marketplace update demo-studio
```

**2. Load the new version**

```
/reload-plugins
```

![Claude Code after /plugin marketplace update demo-studio: Updated 1 marketplace, then Reloaded: 1 plugin](docs/update.png)

To remove it: `/plugin uninstall docusign-demo-builder@demo-studio`.

## Notes

- Not an official Docusign product, and not supported by Docusign. Use it with a Docusign developer (demo) account.
- Provided as is, without warranty of any kind. Check what a skill builds before you use it with real data.
- This repository is generated; pull requests to it are overwritten. Questions and bug reports: open an issue here.

Maintained by Steven Cooke.
