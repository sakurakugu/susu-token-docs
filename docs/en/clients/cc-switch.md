# CC Switch

## 1. Install CC Switch

Homepage: https://www.ccswitch.io/zh/

Downloads: https://github.com/farion1231/cc-switch/releases

Install the package for your platform from the `System requirements` section on the download page.

> Windows: `CC-Switch-v3.16.1-Windows.msi` is recommended
>
> macOS: `CC-Switch-v3.16.1-macOS.dmg` is recommended
>
> Linux: choose the package matching your architecture

## 2. Configure CC Switch

Create a new API key on the [API Keys](https://susutoken.com/keys) page, click `Import to CCS`, and approve the import.

## 3. Test the Model

Click the `Test model` icon on the right. A normal response means the configuration works.

> If you see an error such as the model being unavailable, the default test model may need to be changed.
>
> Open a client such as Codex manually and send a request like `hi` to check whether it works.

## 4. Enable Routing (Recommended)

Routing lets you switch models quickly and also use features such as the official `deepseek` API. It is recommended.

> Claude Code needs some routing options turned off and extra configuration to make full use of `deepseek` caching.

1. Click the `Settings` icon in the top-left corner of the home page, then open `Routing` at the top.

2. Click `Local routing` and turn on every switch that can be enabled.

3. After that, routing can be toggled directly from the home page.
