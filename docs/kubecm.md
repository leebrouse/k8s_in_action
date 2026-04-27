# KubeCM Summary

`kubecm` 是一个用于管理 `kubeconfig` 的工具，目标是让多集群、多上下文切换更简单，减少手工编辑配置带来的出错概率。

## 核心能力

- Context 管理：更方便地查看、切换 Kubernetes context。
- Namespace 切换：可在 context 维度快速切换 namespace。
- Merge kubeconfig：将多个 kubeconfig 合并为一个统一配置。
- 交互式操作：提供交互式选择，降低命令记忆成本。
- 团队分发（Registry）：支持基于 Git 的 kubeconfig 分发机制。
- 跨平台：支持 Linux/macOS/Windows。

## 安装方式

- Krew：
  - `kubectl krew install kc`
- Homebrew（macOS 常用）：
  - `brew install kubecm`
- 二进制安装：
  - 从发布页下载对应系统架构的二进制文件后放入 `PATH`。

## 为什么值得用

- 在多云/多集群场景下，比仅用 `kubectl config` 更高效。
- 相比频繁手动编辑 `~/.kube/config`，操作更安全可追踪。
- 对日常 DevOps 场景（切集群、切 namespace、合并配置）提升明显。

## 与 kubectx/kubens 的关系

- `kubectx/kubens` 轻量、直接，适合简单切换。
- `kubecm` 更像“配置管理工具”，尤其在多 kubeconfig 合并、团队分发场景更有优势。
- 两者可以共存：日常快速切换用 `kubectx`，复杂配置管理用 `kubecm`。

## 使用注意

- `kubecm` 只能帮助管理配置，不会绕过 Kubernetes RBAC。
- 若出现 `namespaces is forbidden`，本质仍是账号权限不足，需要切换到有权限的 context 或由管理员授权。
