---
verifiedAt: '2026-12-24'
verifiedWith: 'Windows 11（10.0.26300，x64）；Magpie 0.1.7041；自定义供应商（Responses 地址 https://susutoken.com/v1）、获取模型列表、余额查询、deepseek-v4.1-flash-1214 对话。'
---

# Magpie 使用指南

`Magpie` 是一个本地 AI 网关与模型管理工具：在一个地方管理各个供应商的 API Key，再把模型分配给 Claude Code、Codex、OpenCode、Pi 等客户端；它自己也带桌面端、终端界面（TUI）和 CLI。

把苏苏的词元添加为自定义供应商后，这些客户端都可以通过本机 Magpie 网关（默认 `http://127.0.0.1:3425`）使用苏苏的词元的模型。

本次实测覆盖 Windows 11 上的 Magpie 自定义供应商配置、模型列表获取、余额查询与一次 Responses 请求；其他系统的安装流程和图形界面操作步骤未在本次实测。

## 安装

从 [usemagpie.ai](https://usemagpie.ai) 下载适用于 Windows、macOS 或 Linux 的安装包，或在终端运行：

```bash
curl -fsSL https://usemagpie.ai/install.sh | sh
```

安装完成后，在终端运行以下命令验证安装：

```bash
magpie --version
```

输出版本号即表示安装成功。

## 添加苏苏的词元供应商

### 1. 创建 API Key

按 [创建 API Key 教程](/docs/susutoken/create-apikey) 创建一张 API Key，并选择包含目标模型的分组。

::: tip 模型可用性
本教程以 Deepseek 分组的 `deepseek-v4.1-flash-1214` 为例。完整可用模型列表请以 [模型广场](https://susutoken.com/models) 和所选 Key 分组实际支持的模型为准。
:::

### 2. 配置供应商

<DocsTabs default-tab="cli">
  <DocsTab title="命令行" name="cli">

在终端执行以下命令，把 `sk-…` 换成你的 API Key：

```bash
magpie provider add "苏苏的词元" id=susutoken \
  responses=https://susutoken.com/v1 \
  anthropic=https://susutoken.com \
  key=sk-… \
  models=deepseek-v4.1-flash-1214
```

各参数的作用：

| 参数 | 填写内容 | 说明 |
| --- | --- | --- |
| `id` | `susutoken` | 供应商 ID，之后模型写作 `susutoken/模型ID` |
| `responses` | `https://susutoken.com/v1` | OpenAI Responses 兼容地址，Codex 等客户端走它 |
| `anthropic` | `https://susutoken.com` | Anthropic Messages 兼容地址，Claude Code 等客户端走它；不需要时可以省略 |
| `url` | `https://susutoken.com/v1` | 使用 OpenAI Chat Completions 时再加上该参数 |
| `key` | 你的苏苏的词元 API Key |  |
| `models` | 分组支持的完整模型 ID | 多个用逗号分隔；也可以省略，保存后再获取模型列表 |

  </DocsTab>
  <DocsTab title="图形界面" name="gui">

1. 打开 Magpie，进入 **供应商**（Providers），点击 **添加供应商**，选择 **自定义供应商**。
2. 按下表填写：

   | 配置项    | 填写内容                                  |
   | --------- | ----------------------------------------- |
   | 名称      | `苏苏的词元`                              |
   | API 密钥  | 你的苏苏的词元 API Key                    |
   | API 地址  | `https://susutoken.com/v1`，协议选 `OpenAI Responses` |
   | 更多端点  | Anthropic URL 填 `https://susutoken.com`；需要 OpenAI Chat Completions 时把 OpenAI URL 填 `https://susutoken.com/v1` |
   | 模型      | 点击「获取模型」后勾选，或直接填写模型 ID，如 `deepseek-v4.1-flash-1214` |

3. 点击 **保存**。

  </DocsTab>
</DocsTabs>

配置了多个端点后，Magpie 会按客户端使用的协议选择对应地址；只需要一种协议时，只填对应的一个地址即可。

### 3. 验证供应商

运行以下命令验证供应商：

```bash
magpie provider test susutoken
```

Magpie 会向已配置的每个接口发送一条最小请求。看到类似下面的输出即表示接口和模型正常：

```text
✓ responses  2593 ms · deepseek-v4.1-flash-1214
```

运行 `magpie provider susutoken` 可以查看该供应商的配置、已暴露的模型和当前余额。苏苏的词元的余额会通过用量接口自动读取。

::: warning 真实调用与扣费说明
`magpie provider test` 会向苏苏的词元发起真实模型调用并产生计费。
:::

## 在客户端中使用

1. 在 Magpie 的 **Agent** 页面为目标客户端选择模型，模型写作 `供应商ID/模型ID`，例如 `susutoken/deepseek-v4.1-flash-1214`；也可以在终端指定：

   ```bash
   magpie codex susutoken/deepseek-v4.1-flash-1214
   magpie claude susutoken/claude-sonnet-5-6
   ```

   示例中的 Key 需要支持对应分组和模型：`deepseek-v4.1-flash-1214` 属于 Deepseek 分组，`claude-sonnet-5-6` 属于 Claude 分组。

2. Magpie 会把该客户端的模型配置指向本机网关。重新打开客户端或新建会话后生效。
3. 发送「只回复 OK」，收到回复后到 [使用记录](https://susutoken.com/usage) 核对请求的 Key、模型和扣费。

使用 [复合 Key](/docs/susutoken/composite-key) 时，模型 ID 要带对应前缀。

## 常见问题

- **`magpie provider test` 提示鉴权失败**：确认 API Key 填写正确、未被禁用，且 Key 所属分组包含要测试的模型。
- **模型列表里没有目标模型**：在 [模型广场](https://susutoken.com/models) 确认该模型所在分组是否支持所需协议，并检查 API Key 的分组。
- **客户端仍在用旧模型**：重新打开客户端或新建会话，或在 Magpie 的 Agent 页面重新选择模型。

更多问题见 [排障](/docs/troubleshooting)，Magpie 自身的配置说明见 [Magpie 官方文档](https://usemagpie.ai/docs/start)。
