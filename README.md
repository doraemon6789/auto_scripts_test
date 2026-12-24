# auto_scripts_test（hus 线上隔离测试调度仓）

公开仓，只放 `hus-renew*.yml` 4 份测试调度；`PRIVATE_REPO` 指向
`doraemon6789/auto_hus_private_test`，与线上 `auto_scripts` /
`auto_hus_private` 完全隔离。

- 所有 workflow 仅 `workflow_dispatch` 手动触发，无 `schedule`。
- 并发组 `Hus_Renew_Test_1..4`，时间目录 `hus/1-test..4-test`。
- Secrets 从 `auto_scripts` 复制 hus 相关项，私钥加密写入本仓。
