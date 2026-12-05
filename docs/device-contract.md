# 设备来件

wrist 数据给 monitor、personBadge、bench、band、boot、localMs；reference 给 source、bench、ref、continuity、observedAt；mat 给 rack、bench、serial、band；bag 给 bag、module、place、sealed、observedAt；transfer 给 bag、from、to、scan 和 localMs；bench 的 benchMode 取 fixed、mobile、temporary。台账的 allowedGapMs 仅适用 inline 低敏状态，open 表示器件暴露。参考监测接地质量只解释其实际接上的工位，可经跳线产生影响。所有号都是合成标识。

终端连接本机 TCP 接收端。每条来件采用 UTF-8 JSON，行末为 LF，外层字段为 kind 和 body。TCP 分块与消息边界独立，同一次连接可以传送多条来件。现场不同设备各自连接；示例文件合并记录了多个来件来源，文件行序表示记录顺序。现场配置取自 `fixtures/site.json`。合成数据不依赖外部服务。

operationTimesMs 为此产品工位公布的办理用时，releaseToleranceMs 是使用者留给换件预约最晚开始时点的宽限。
