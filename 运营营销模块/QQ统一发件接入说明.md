# QQ统一发件接入说明

## 发件与收件关系

系统统一使用一个 QQ 邮箱通过 SMTP 发件，会员填写的 QQ、网易 163、Gmail 及其他合法邮箱作为收件地址，不按域名选择发送服务商，也不收集会员邮箱密码或授权码

继续复用现有站内消息、异步邮件任务、数据库租约、失败重试和投递查询，无需新增数据库表或多渠道管理

## 配置QQ发件账号

1. 登录自己的 QQ 邮箱，在设置中开启 SMTP 服务，并按页面提示生成 SMTP 授权码
2. 在后端已有的 `application-local.yml` 中合并下面的 mail 节点，保留原有数据库、Redis 和其他配置，不要重复创建 spring 根节点

```yaml
spring:
  mail:
    username: "你的QQ号@qq.com"
    password: "你的SMTP授权码"
```

也可以通过 `SHIWU_SMTP_USERNAME`、`SHIWU_SMTP_PASSWORD` 环境变量提供，配置模板 `application-local.example.yml` 已包含对应入口。授权码仅放本地忽略配置或部署的密钥环境变量，不发送到聊天，不提交 Git

`application-qq-mail.yml` 配置档统一提供：

| 项目 | 配置 |
| --- | --- |
| SMTP主机 | smtp.qq.com |
| 端口 | 465 |
| 连接安全 | SSL，验证服务器身份 |
| SMTP认证 | 开启 |
| 发件地址 | 默认取 spring.mail.username |
| 连接/读取/写入超时 | 5秒/10秒/10秒 |
| 通知与工作器 | 默认开启，可用已有环境变量显式关闭 |

启用 QQ 发送时，启动检查会拒绝缺失账号或授权码、发件地址与账号不同，以及仍使用本地 SMTP 参数的混合配置；错误不会携带邮箱或授权码。该检查只确认配置完整与连接方式，实际授权码是否有效仍需由 QQ SMTP 验证

## 启动

后端目录执行：

```powershell
.\mvnw.cmd spring-boot:run '-Dspring-boot.run.profiles=dev,qq-mail' '-Dspring-boot.run.arguments=--app.payment.mock-enabled=true --app.order.close-job-enabled=true'
```

上面模拟支付和关单开关用于本地商城联调，正式部署按实际环境配置。QQ发件配置档可以与既有环境profile组合，不需要改会员接口

启动前结束原有8080后端，移除旧的 `--spring.mail.host=127.0.0.1`、`--spring.mail.port=1025`、`--spring.mail.properties.mail.smtp.auth=false` 等本地测试启动参数。命令行优先级高于配置文件，保留这些参数会导致QQ配置检查拒绝启动

如果曾配置 `SHIWU_NOTIFICATION_FROM` 或本地 `app.notification.from`，应删除该覆盖或改为同一个 QQ 发件地址。启用后，发货与退款邮件会真实外发，不再进入8025测试收件箱

原有 `dev` 加本地SMTP启动方式继续可用，只有明确激活 `qq-mail` 时才执行QQ专用检查

## 收件验证

- H5注册和基础资料支持QQ、163、Gmail和其他合法邮箱，不限制为发件账号同域名
- 会员填写自己能查看的真实收件邮箱，打开邮件通知
- 用新测试订单完成模拟支付和后台发货，后台“消息通知”查看投递状态
- 收件人检查实际收件箱及垃圾箱；SMTP接受不等于保证进入收件箱
- 授权码失效或网络失败时保留现有失败重试流程，不影响发货、退款主流程

本次自动测试覆盖配置档、安全连接与缺失凭据启动拒绝，及同一QQ发件地址向QQ、163、Gmail、普通域名构造邮件并保存投递成功状态。测试使用邮件传输替身，不向外部邮箱发送；真实QQ发件和真实收件结果需要在本人填写授权码后验证

本次验证结果：后端 `mvnw.cmd verify` 共256项通过，H5共52项测试通过，H5代码检查和生产构建通过。未修改个人本地邮箱凭据，也未将正在运行的本地测试服务自动切换为真实QQ外发
