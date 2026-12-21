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

## zh-CN

将 `@arco-design/web-react` 的 peer 依赖范围从精确锁定放宽至 `^2.66.15`，避免外部宿主升级兼容小版本时产生 peer 冲突。

统一精简公开组件契约，全库保持一致的 `slots` 与 `labels` 风格：

- `ConsoleActivationPanel`：将 `media`、`intro` 与 `actions` 迁入 `slots`（导出 `ConsoleActivationPanelSlots`），将 `title` 与 `description` 迁入 `labels`（导出 `ConsoleActivationPanelLabels`）。
- `CommandConsole`：将 `emptyState` 迁入 `slots.emptyState`，并将仅供 `Console` 内部编排的 `history`、`commandGroups`、`inputDisabled`、`onCopy` 与 `inputRef` 收敛为内部能力。
- `FileTree`：将仅供库内组合使用的 `expandOnUnselectableClick`、`getRowAttributes` 与 `rootOrder` 收敛为内部能力，保留面向独立消费者的 `rowTrailingPosition`。

补齐 `ErrorContent` 缺失的英文词条，在总样式入口 `@openviking/react/style.css` 与 `@openviking/react/components/style.css` 中补齐 `ErrorContent` 样式导出，并替换全库最后一处 Arco `Typography.Ellipsis` 为 React 19 安全的自研 `Tooltip`，彻底消除 `element.ref` 警告。
