# Codex

For a full guide, see the [beginner tutorial](https://www.runoob.com/codex/codex-tutorial.html).

## 1. Install Codex

### 1. `Codex App`

Download from the official site: https://chatgpt.com/zh-Hans-CN/codex/

Or search for `Codex` in your app store.

> If you run into network errors, try turning off your proxy/VPN. It may not be bypassing the UWP app restrictions; temporarily disabling it is the simplest workaround.

For development work, you can also install the `Codex` extension in VS Code for its GUI.

### 2. `Codex CLI`

> The recommended installation method

1. If Node.js is not installed, download and install [Node.js 24](https://nodejs.org/dist/v24.16.0/node-v24.16.0-x64.msi).

   Verify the installation:

   ```bash
   node -v
   npm -v
   ```

2. Install `Codex CLI` globally:

   ```bash
   npm install -g @openai/codex
   ```

   Verify the installation:

   ```bash
   codex --help
   ```

## 2. Import

Use the graphical interface in [CC-Switch](/en/clients/cc-switch) to import the configuration.

## 3. Other Notes

To use `deepseek` in Codex without going through the current relay, install `CC-Switch` and enable routing.
