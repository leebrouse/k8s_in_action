# kubeconfig 上下文切换记录

## 场景
- 执行 `kubectl config use-context cls-fxgb3wrh` 报错：
  - `error: no context exists with the name: "cls-fxgb3wrh"`
- 通过 `kubectl config get-contexts` 发现当前可用 context 名称实际为：
  - `cls-fxgb3wrh-100014024793-context-default`

## 原因
- `kubectl config use-context` 需要传入的是 **context 名称**，不是 cluster 名称。
- `cls-fxgb3wrh` 是 cluster 名，而不是 context 名，因此会报不存在。

## 正确操作
1. 查看所有 context：

```bash
kubectl config get-contexts
```

2. 使用完整的 context 名切换：

```bash
kubectl config use-context cls-fxgb3wrh-100014024793-context-default
```

3. 切换成功后再执行业务命令（示例）：

```bash
kubectl get service -n zadig-env-430
```

## 建议
- 每次切集群前先执行 `kubectl config get-contexts`，避免把 cluster 名当成 context 名。
- 可选：给常用 context 配置更短别名（通过合并 kubeconfig 或脚本封装），减少误操作。
