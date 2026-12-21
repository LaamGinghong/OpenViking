---
'@openviking/react': minor
---

## en-US

Relax the `@arco-design/web-react` peer dependency from an exact pin to `^2.66.15` so external hosts on newer compatible patch/minor releases can install without peer conflicts.

Streamline public component contracts to follow the unified `slots` and `labels` pattern across the library:

- `ConsoleActivationPanel`: move `media`, `intro` and `actions` into `slots` (`ConsoleActivationPanelSlots`), and `title` and `description` into `labels` (`ConsoleActivationPanelLabels`).
- `CommandConsole`: move `emptyState` into `slots.emptyState`, and keep internal `Console` orchestration props (`history`, `commandGroups`, `inputDisabled`, `onCopy`, `inputRef`) out of the standalone public contract.
- `FileTree`: keep internal composition options (`expandOnUnselectableClick`, `getRowAttributes`, `rootOrder`) internal while preserving `rowTrailingPosition` for standalone consumers.

Complete missing English `ErrorContent` translations, include `ErrorContent` styles in the aggregate `@openviking/react/style.css` and `@openviking/react/components/style.css` entries, and replace the final Arco `Typography.Ellipsis` usage with the built-in React 19-safe `Tooltip` to eliminate `element.ref` warnings.

Optimize `FileTree`, `FileBrowser`, and `ContextPicker` runtime performance for large directories: restrict `viewport-end-scroll` overlap measurement to visible rows with container-inherited trailing widths and opacity-only fade transitions (eliminating per-frame layouts and cutting scroll script time by ~87%), memoize tree rows with isolated per-row selection props, stabilize `FileBrowser` slot components and dashboard maps, and isolate `ContextPicker` per-row selection checks via external store subscription.

## zh-CN

将 `@arco-design/web-react` 的 peer 依赖范围从精确锁定放宽至 `^2.66.15`，避免外部宿主升级兼容小版本时产生 peer 冲突。

统一精简公开组件契约，全库保持一致的 `slots` 与 `labels` 风格：

- `ConsoleActivationPanel`：将 `media`、`intro` 与 `actions` 迁入 `slots`（导出 `ConsoleActivationPanelSlots`），将 `title` 与 `description` 迁入 `labels`（导出 `ConsoleActivationPanelLabels`）。
- `CommandConsole`：将 `emptyState` 迁入 `slots.emptyState`，并将仅供 `Console` 内部编排的 `history`、`commandGroups`、`inputDisabled`、`onCopy` 与 `inputRef` 收敛为内部能力。
- `FileTree`：将仅供库内组合使用的 `expandOnUnselectableClick`、`getRowAttributes` 与 `rootOrder` 收敛为内部能力，保留面向独立消费者的 `rowTrailingPosition`。

补齐 `ErrorContent` 缺失的英文词条，在总样式入口 `@openviking/react/style.css` 与 `@openviking/react/components/style.css` 中补齐 `ErrorContent` 样式导出，并替换全库最后一处 Arco `Typography.Ellipsis` 为 React 19 安全的自研 `Tooltip`，彻底消除 `element.ref` 警告。

优化大目录场景下 `FileTree`、`FileBrowser` 与 `ContextPicker` 的运行时性能：将 `viewport-end-scroll` 行尾遮挡测量收窄至视口缓冲区，并通过容器继承行尾宽度与纯 `opacity` 渐隐切换消除滚动期整树重排（滚动 JS 耗时下降约 87%）；对目录树行组件实施 `React.memo` 与选中态隔离，稳定 `FileBrowser` 槽位组件与看板映射引用，并在 `ContextPicker` 中通过外部订阅实现 O(1) 行级多选更新。
