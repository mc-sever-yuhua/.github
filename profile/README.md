# mc-sever-yuhua

玉华 Minecraft Leaf/Paper 服务器插件项目组织。

这里按插件拆分维护自研项目。插件源码仓库默认是 private，组织成员登录后可以在 Repositories 页面查看和协作。

## 插件项目

| 项目 | 分类 | 用途 |
| --- | --- | --- |
| [leaf-gomoku](https://github.com/mc-sever-yuhua/leaf-gomoku) | 小游戏 | 五子棋房间、大厅 GUI、观战、悔棋、统计和棋盘外观 |
| [leaf-friends](https://github.com/mc-sever-yuhua/leaf-friends) | 社交 | 好友申请、好友列表、好友私聊、好友传送、黑名单和隐私开关 |
| [leaf-recycle](https://github.com/mc-sever-yuhua/leaf-recycle) | 生存便利 | 地面掉落物回收站、玩家投放、玩家领取和管理员清理 |
| [leaf-soulbind](https://github.com/mc-sever-yuhua/leaf-soulbind) | 物品保护 | 物品锁、灵魂绑定、死亡返还和非主人拾取保护 |
| [leaf-chain-harvest](https://github.com/mc-sever-yuhua/leaf-chain-harvest) | 生存便利 | 农作物收集、播种、耕地、施肥、树木和矿物连锁 |
| [leaf-residence-web](https://github.com/mc-sever-yuhua/leaf-residence-web) | 领地辅助 | 网页圈地规划、Residence 选区确认和 BlueMap 辅助入口 |
| [leaf-menu-tool](https://github.com/mc-sever-yuhua/leaf-menu-tool) | 菜单入口 | 菜单钟右键打开玩家主菜单 |

## 技术基线

- Minecraft 服务端：Leaf/Paper 1.21.11
- Java：21
- 构建：Gradle Kotlin DSL
- Kotlin JVM：2.4.0

## 常用命令

每个插件仓库都是独立 Gradle 项目，常用命令一致：

```bash
./gradlew check
./gradlew shadowJar
```

构建产物在：

```text
build/libs/
```

复制到本地测试服务器：

```bash
./gradlew installPlugin
```

执行 `installPlugin` 前先停服，避免服务端运行中替换 jar。

## 维护约定

- 源码、测试和默认配置放在插件仓库。
- 服务端运行数据、世界数据、日志、玩家数据和本地构建产物不提交。
- 第三方插件 jar 不随源码提交；需要本地编译依赖时，在对应仓库的 `libs/README.md` 查看说明。
