# Deltares Copilot plugins

This repository defines the `deltares` marketplace: the list of GitHub Copilot CLI plugins from Deltares. Each plugin
lives in its own repository.

## Install

You need [GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/set-up-copilot-cli/install-copilot-cli),
signed in with an account that can read the plugin's repository.

Add the marketplace once:

```powershell
copilot plugin marketplace add Deltares-research/plugins
```

If you added a single plugin repository as the `deltares` marketplace before, run
`copilot plugin marketplace remove deltares` first.

Then install the plugins you want:

```powershell
copilot plugin install infra@deltares
copilot plugin install python@deltares
copilot plugin install delft3d@deltares
```

| Plugin | Use it to | Repository |
|---|---|---|
| `infra` | Query the Deltares Jira, Sigrid, TeamCity and public wiki | [Infra-Skills](https://github.com/Deltares-research/Infra-Skills) |
| `python` | Explain and fix vulnerable Python dependencies | [Python-Skills](https://github.com/Deltares-research/Python-Skills) |
| `delft3d` | Interpret and post-process Delft3D-FM models | [LLM4FM](https://github.com/Deltares-research/LLM4FM) |

> [!NOTE]
> `delft3d` needs [LLM4FM#7](https://github.com/Deltares-research/LLM4FM/pull/7), which adds its plugin manifest, to be
> merged first.

## Update and remove

```powershell
copilot plugin marketplace update deltares
copilot plugin update infra

copilot plugin uninstall infra
```

Replace `infra` with the plugin you want to update or uninstall. The marketplace is shared by all Deltares plugins.
Remove it only if you no longer want any of them:

```powershell
copilot plugin marketplace remove deltares
```

## Adding a plugin

Open a pull request that adds your plugin to [`.github/plugin/marketplace.json`](.github/plugin/marketplace.json).
