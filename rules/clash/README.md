# Clash Rule Providers

这些文件使用 Mihomo 的 `classical` rule-provider 格式。

把空数组改成规则列表，例如：

```yaml
payload:
  - DOMAIN-SUFFIX,example.com
  - DOMAIN,api.example.com
  - IP-CIDR,192.0.2.0/24,no-resolve
```

同一目标不要同时放进相互冲突的规则集。最终优先级由主配置中的 `rules` 顺序决定。
