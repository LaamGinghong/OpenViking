# @openviking/react

[English](README.md) / 中文

面向 [OpenViking](https://github.com/volcengine/OpenViking) 上下文数据库的 React 19 业务组件与即用型区块库。

## 安装

```bash
pnpm add react@^19 react-dom@^19 @openviking/react @arco-design/web-react@^2.66.15
```

使用 TypeScript 时一并安装 `@types/react@^19` 与 `@types/react-dom@^19`，保持 `react` 与 `react-dom` 主版本一致。

在应用入口一次性加载 Arco React 19 适配器与 Arco 主题样式，再按需引入组件或区块对应的 CSS：

```ts
import '@arco-design/web-react/es/_util/react-19-adapter';
import '@arco-design/web-react/dist/css/arco.css';
```

> **TypeScript 严格模式**：所有公开 `@openviking/react/.../style.css` 均附带精确类型声明，启用 `noUncheckedSideEffectImports` 时无需编写通配 CSS 声明。若项目未启用 `vite/client`，只需在本地 `.d.ts` 补充 `declare module '@arco-design/web-react/dist/css/arco.css';`。

## 快速开始

### 1. 业务组件（数据由宿主管理）

引入组件及其独立样式，并为目录树或滚动面板指定容器高度：

```tsx
import { useState } from 'react';
import {
  FileTree,
  toFileTreeRows,
} from '@openviking/react/components/file-tree';
import '@openviking/react/components/file-tree/style.css';

const rows = toFileTreeRows([
  {
    uri: 'viking://resources',
    name: 'resources',
    children: [{ uri: 'viking://resources/intro.md', name: 'intro.md' }],
  },
]);

export function TreeDemo() {
  const [selectedKey, setSelectedKey] = useState<string>();
  return (
    <div style={{ height: 320 }}>
      <FileTree
        rows={rows}
        selectedKey={selectedKey}
        onRowSelect={(row) => setSelectedKey(row.id)}
      />
    </div>
  );
}
```

### 2. 数据驱动区块（直连 OpenViking API）

用 `OpenVikingProvider` 提供不含 `/api/v1` 的服务地址与凭证：

```tsx
import { OpenVikingProvider } from '@openviking/react/client';
import { FileBrowser } from '@openviking/react/modules/file-browser';
import '@openviking/react/modules/file-browser/style.css';

export function BrowserDemo({ apiKey }: { apiKey: string }) {
  return (
    <OpenVikingProvider baseUrl="https://ov.example.com" apiKey={apiKey}>
      <div style={{ height: 600 }}>
        <FileBrowser />
      </div>
    </OpenVikingProvider>
  );
}
```

### 3. 国际化与暗色模式

- **语言切换**：组件库内置独立 i18next 实例（默认 `'zh'`），不会影响宿主自己的 `i18next`。在应用入口或切换语言时调用 `@openviking/react/i18n` 导出的 `initI18n('zh' | 'en')`。
- **暗色模式**：组件库不修改宿主 `html` 或 `body` 全局样式。暗色下请在 `<html>` 挂载 `.dark`、在 `<body>` 设置 `arco-theme="dark"`，并配合宿主自身的暗色背景面。

```ts
import { initI18n } from '@openviking/react/i18n';

initI18n('zh');
```

## 选型指南

| 使用场景                             | 推荐入口                                                 | 职责边界                                           |
| ------------------------------------ | -------------------------------------------------------- | -------------------------------------------------- |
| 完整文件浏览、检索、预览与 Wiki 冲突 | `FileBrowser`（`modules/file-browser`）                  | 内置接口拉取、目录树、预览、ACL 权限管理与冲突视图 |
| 托管式 AI 对话 + 命令行终端          | `Console`（`modules/console`）                           | 支持原生或自定义 `chatOptions.service` 与命令模式  |
| 库 / 空间 / 用户作用域切换           | `ScopeCascade`（`modules/scope-cascade`）                | 传 3 个加载函数自动联动，或传 `levels` 由宿主受控  |
| 经验效果指标与执行轨迹看板           | `ExperienceDashboard`（`modules/experience-dashboard`）  | 传 `source` 按需加载，或传 `data` 展示静态快照     |
| 独立目录树 / 预览 / 对话 / 命令行    | `FileTree`、`FilePreview`、`VikingBot`、`CommandConsole` | 纯视图业务组件，数据与请求完全由宿主控制           |
| 窄布局 URI 路径折叠与错误态展示      | `MiddleEllipsisPath`、`ErrorContent`                     | 内置无障碍键盘支持与详情折叠                       |

## 公开导出

所有 JavaScript 入口均为 ESM，且不会隐式引入 CSS。请按实际使用的入口引入对应样式，或引入 `@openviking/react/style.css` 加载整包样式。

| 导入路径                                                 | 导出内容                                                                                                                 | 对应样式                                                                                  |
| -------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------- |
| `@openviking/react`                                      | `FileTree`、`CommandConsole`、`AgentConnect`、`VikingBot`、`FileBrowser`、`Console`、`ExperienceDashboard` 及主 `*Props` | `@openviking/react/style.css`                                                             |
| `@openviking/react/components/file-tree`                 | `FileTree`、`toFileTreeRows`、`FILE_TREE_ROW_ATTRIBUTE` 及行/句柄/文案类型                                               | `@openviking/react/components/file-tree/style.css`                                        |
| `@openviking/react/components/file-preview`              | `FilePreview` 及页签/操作/编辑/句柄类型（内置常见文档格式，CAD/3D 归宿主扩展）                                           | `@openviking/react/components/file-preview/style.css`                                     |
| `@openviking/react/components/viking-bot`                | `VikingBot`、`VikingBotComposer` 及消息/会话/草稿类型                                                                    | `@openviking/react/components/viking-bot/style.css`                                       |
| `@openviking/react/components/viking-bot/interaction`    | `VikingBotInteraction` 独立确认/澄清表单                                                                                 | `@openviking/react/components/viking-bot/interaction/style.css`                           |
| `@openviking/react/components/command-console`           | `CommandConsole` 及记录/命令目录/快捷命令类型                                                                            | `@openviking/react/components/command-console/style.css`                                  |
| `@openviking/react/components/agent-connect`             | `AgentConnect` 及目录页签/条目/布局插槽类型                                                                              | `@openviking/react/components/agent-connect/style.css`                                    |
| `@openviking/react/components/error-content`             | `ErrorContent`（`default`、`compact`、`inline`、`inline-card`）                                                          | `@openviking/react/components/error-content/style.css`                                    |
| `@openviking/react/components/middle-ellipsis-path`      | `MiddleEllipsisPath`、`splitDisplayPath`                                                                                 | `@openviking/react/components/middle-ellipsis-path/style.css`                             |
| `@openviking/react/modules/file-browser`                 | `FileBrowser`、`FileBrowserHandle` 及 ACL/导航/插槽类型                                                                  | `@openviking/react/modules/file-browser/style.css`                                        |
| `@openviking/react/modules/file-browser/wiki-metadata`   | Wiki 元数据辅助方法                                                                                                      | —                                                                                         |
| `@openviking/react/modules/console`                      | `Console`、`ConsoleActivationPanel`、`ConsoleChatService` 与任务通知辅助                                                 | `@openviking/react/modules/console/style.css`（单用激活卡用 `activation-card/style.css`） |
| `@openviking/react/modules/console/stacked-notification` | `StackedNotification` 共享堆叠通知组件                                                                                   | `@openviking/react/modules/console/stacked-notification/style.css`                        |
| `@openviking/react/modules/scope-cascade`                | `ScopeCascade` 及级联选项/选择类型                                                                                       | `@openviking/react/modules/scope-cascade/style.css`                                       |
| `@openviking/react/modules/experience-dashboard`         | `ExperienceDashboard` 及数据/数据源/分区插槽类型                                                                         | `@openviking/react/modules/experience-dashboard/style.css`                                |
| `@openviking/react/client`                               | `OpenVikingProvider`、`createOvClient`、`OvClientError`、`markRequestErrorReported`                                      | —                                                                                         |
| `@openviking/react/i18n`                                 | `initI18n`、`getI18n`、`getI18nLanguage`                                                                                 | —                                                                                         |
| `@openviking/react/theme`                                | `ThemeProvider` 与主题变量工具                                                                                           | —                                                                                         |
| `@openviking/react/icons`                                | 共享 SVG 图标组件与 `getFileTypeIcon`                                                                                    | —                                                                                         |

也支持按大类引入 `@openviking/react/components/style.css` 或 `@openviking/react/modules/style.css`。

## 接口约定

- **受控配对**：输入值使用 `value` / `onChange`，选择态使用 `selectedKey` / `onSelectionChange`，导航/页签使用 `activeKey` / `onActiveChange`。
- **插槽分离**：结构性替换（如 `emptyState`、`errorFallback`、`rowTrailing`、`headerActions`）统一归入 `slots`；接收上下文的组件插槽请保持引用稳定。
- **IDE 悬浮示例**：鼠标悬停在任意公开组件上即可查看含导入与样式的独立 `@example` TSX 示例。
- **交付状态保护（`Console`）**：自定义 `chatOptions.service` 在服务端确认收到消息后调用 `onAccepted`；若无法确认是否送达，请抛出 `code: 'BOT_DELIVERY_UNKNOWN'` 的 `Error`，组件会保留历史并避免静默重复发送。

## 文档

- [快速开始](https://github.com/volcengine/OpenViking/blob/main/frontend/docs/docs/zh/guide/getting-started.mdx)
- [国际化](https://github.com/volcengine/OpenViking/blob/main/frontend/docs/docs/zh/guide/i18n.mdx)
- [业务组件](https://github.com/volcengine/OpenViking/blob/main/frontend/docs/docs/zh/components/index.mdx)
- [区块](https://github.com/volcengine/OpenViking/blob/main/frontend/docs/docs/zh/modules/index.mdx)
- [请求客户端](https://github.com/volcengine/OpenViking/blob/main/frontend/packages/react/src/client/README_CN.md)

## 许可证

`@openviking/react` 使用 AGPL-3.0-only 许可证，与 OpenViking 仓库一致（[LICENSE](https://github.com/volcengine/OpenViking/blob/main/LICENSE)）。适配自 Arco Design（MIT）的基础控件声明随包附于 `LICENSE.arco-design`；图标来源与授权（含 Apache-2.0 文件类型图标）见 [`packages/icons`](https://github.com/volcengine/OpenViking/blob/main/frontend/packages/icons/README.md)。
