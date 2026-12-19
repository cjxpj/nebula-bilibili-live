# bili_test_push

面板事件：向已保存的目标（`{id}`）或直接传入的目标配置（`{platform, accounts, type, target}`）发送一条测试消息，目标绑定的多个机器人会逐个发送并汇总结果，返回 `{status:"ok", result}` 或错误。
