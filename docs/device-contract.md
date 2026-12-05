# 设备来件

业务数据沿设备代次、采样时标和传感来源解释。

pose 由夹具站回报 bay、part、seat、angle 及 references；touch 由计量臂给出本地三轴位置、轴不确定度、当前 probe 和 boot；mark 是独立标识读头的外部坐标参考，映射按夹具代次比较。custody 给 master、location、availableSince、fromBay。长度单位为毫米，角度为度。旧盒在回转台没有实际回位时仍可能上报旧 angle。

benchSlots 是同一班次下的工位和主轴可用时间。超过本工件的装夹周期后，重装所需的坐标关系必须按实际复验重求。

不确定度为毫米区间。同一工装在 A 的可共证外圆已持有独立标记，B 需经主轴实物复验确认回转后外圆。A 外圆与孔分别有交付时限。
