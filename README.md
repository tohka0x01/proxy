# Proxy Configs

用于集中维护 Clash/Mihomo 配置模板和自定义路由规则。仓库只保存可公开内容，不包含节点、订阅链接、密钥或个人内网信息。

## 目录

```text
templates/
  clash/                 Clash/Mihomo 模板
rules/
  clash/                 Clash/Mihomo rule-provider 文件
.github/workflows/
  pages.yml              GitHub Pages 自动发布
```

当前先以 Clash/Mihomo 为准。收到实际模板后，再补充公共片段、校验和 Loon/Egern 等格式，避免重复维护同一组规则。

## 远程引用

仓库发布为 GitHub Pages 后，规则地址为：

```text
https://tohka0x01.github.io/proxy/rules/clash/custom-direct.yaml
https://tohka0x01.github.io/proxy/rules/clash/custom-proxy.yaml
https://tohka0x01.github.io/proxy/rules/clash/custom-reject.yaml
```

Mihomo 配置示例：

```yaml
rule-providers:
  custom-direct:
    type: http
    behavior: classical
    format: yaml
    url: https://tohka0x01.github.io/proxy/rules/clash/custom-direct.yaml
    path: ./ruleset/custom-direct.yaml
    interval: 86400

rules:
  - RULE-SET,custom-direct,DIRECT
```

`rules` 的先后顺序就是匹配优先级。修改规则并推送到 `main` 后，GitHub Actions 会自动重新发布。

## GitHub Pages

推送到公开仓库 [`tohka0x01/proxy`](https://github.com/tohka0x01/proxy) 后，在仓库的 `Settings > Pages` 中将 `Source` 设为 `GitHub Actions`。首次工作流成功后即可通过上述固定地址访问文件。

## 安全边界

提交前确认仓库中不存在：

- 节点地址、端口、密码、UUID
- 服务商订阅 URL
- API Token、私钥或证书
- 家庭、公司等非公开域名和 IP
