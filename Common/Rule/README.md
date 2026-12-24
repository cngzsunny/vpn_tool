# 跨客户端公共分流规则

OpenClash 和 FlClash 使用 classical 文本规则集，Loon 可通过远程规则引用相同文件。策略由客户端指定。

- HK-Finance.list 匹配香港金融机构的已知域名。优先于通用地区和全球规则。
- HK-Services.list 匹配其余 .hk 域名。放在 Google 等专用规则之后、全球规则之前。
- Muse.list 收录 Meta 系列服务。OpenClash 和 FlClash 通过 Muse 组分流，Loon iPhone 和 iPad 在三条 AI 规则后引用该文件，复用 AI-场景。

## Muse 维护

初始清单来自 [Muse.plugin](https://github.com/xxzhil/loon/blob/main/Muse.plugin)，与原有两份内嵌规则一致，共 103 条域名规则和 23 条 IP 规则。更新时手动比对插件的 `[Rule]` 段，移除策略字段 `PROXY`，保留匹配顺序和 IP 规则的 `no-resolve`。文件不包含插件头、策略名或 YAML 包装。

先将清单发布到 main，确认 [原始文本](https://raw.githubusercontent.com/cngzsunny/vpn_tool/refs/heads/main/Common/Rule/Muse.list) 可读且内容与本地一致，再刷新四份客户端配置。

## 香港规则维护

金融清单依据各机构公开网站维护，覆盖汇丰香港、众安银行、建行亚洲、交通银行香港、中银香港、富途香港、盈透香港和复星财富。官网域名无法保证覆盖 App、认证及交易接口。

新增条目时先核对机构官网及实际连接域名。独立主机使用 DOMAIN，确认整个子树用途后才使用 DOMAIN-SUFFIX。避免把共用 CDN 或全球集团根域名整体纳入。请勿提交账号、完整请求地址或连接日志。
