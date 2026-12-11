# 必须 mod 清单

## 运行环境

| 项 | 值 |
|---|---|
| Minecraft | 1.21.1 |
| 加载器 | NeoForge |
| 整合包 | 白菜包 |
| 蓝图格式 | Sable `.nbt` |

## 基础功能（缺一不可）

| 模组 | 用途 | 缺失后果 |
|---|---|---|
| Mianbao's NewModernWarfare | 武器与弹药 | 无炮可用 |
| Create: Fire Control | 火控与瞄准 | 无法瞄准 |
| Sable | 子系统 / 蓝图加载 | blueprint 无法加载 |
| Sable Photomancy | 光学/影像相关 | 观瞄不可用 |
| tracks+ | 履带 | 车体不可行驶 |
| 方块建模 · Yuushya modelling | 外观建模块 | 外形残缺 |

## 完全功能（追加）

| 模组 | 用途 | 缺失后果 |
|---|---|---|
| Create-Big-Cannon-Autogun-Revolution | 自动炮 / 连发机构 | 双管无法连射 |
| Create-Big-cannon-Artillery-Powered-Space-Program | 火炮扩展 | 部分机制缺失 |

> 只装“基础功能”可以开动与瞄准；装齐“完全功能”才有完整射击表现。

## 涂装额外需要

只有「丰见琴里」涂装（`丰见琴里/`）需要，原型 `原型/pgz-09.nbt` 不需要：

| 模组 | 用途 | 缺失后果 |
|---|---|---|
| Create: Fire Control — Fire Control Eye | 贴图通道 | 贴图无法写入车体 |
| 拾光定影 / Exposure | 上传图片并投影到车体表面 | 无法完成涂装 |

## 端口与接口

| 设备 | 类型 | 端口 | 说明 |
|---|---|---|---|
| 线控路由器 | 控制 | 绑定端 | 需用木桶内的遥控器绑定 |
| 驾驶位 | 座位 | — | 舱盖下 |
| 炮位 | 座位 | — | 防空操作位 |

## 已知问题

| 现象 | 原因 | 处理 |
|---|---|---|
| 无法启动 | 未摇曲柄 | 潜行摇动曲柄 |
| 无法控制 | 线控路由器有缺口 | 补全线控缺口 |
| 炮塔不跟随 | 火控未接 | 检查 Create: Fire Control 连接 |
