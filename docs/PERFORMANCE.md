# 性能基准

本文件记录 gmcs 的**运行环境与复现条件、最新性能数据与关键算法说明**。
历史优化记录、早期当前快照与补充验收观测拆分为
[PERFORMANCE_HISTORY.md](PERFORMANCE_HISTORY.md)。本文件与历史文件是性能
数字的维护处；[README.md](README.md) 只保留结论摘要。

## 如何阅读本文

| 部分 | 内容 | 引用方式 |
| --- | --- | --- |
| [1. 环境与复现条件](#1-环境与复现条件) | 机器、Go 版本、复现命令与口径 | 复现前先读 |
| [2. 最新性能数据](#2-最新性能数据) | 2027-01-02 全量 benchmark 与端到端矩阵，以及官方旧数据对照 | 引用当前性能数字只引这里 |
| [3. 算法说明](#3-算法说明) | 内存档位、Tick、世界生成、存储、网络与基准覆盖 | 理解“为什么快/边界在哪” |
| [4. 尚未覆盖与已知限制](#4-尚未覆盖与已知限制) | 结论的边界 | 判断是否可外推 |

约定：

- 第 2 节是最新数据；历史文件中的数字反映当时版本，**不能**与第 2 节混用。
- 单次观测、短测与手工测量会明确标注，不当作稳定基准。
- “未取得”表示没有同口径数据，不是 0。
- internal 包 benchmark 未启用 PGO；PGO 只影响主程序构建（见
  [PERFORMANCE_HISTORY.md §3.3](PERFORMANCE_HISTORY.md#33-构建优化pgo-与产物体积502ce61数据复测于最新代码)）。
- 历史优化记录按时间顺序编号，编号用于外部引用（如 `PERFORMANCE_HISTORY §3.75`）。

## 1. 环境与复现条件

### 1.1 最新测试环境（2027-01-02）

- Linux amd64，12th Gen Intel(R) Core(TM) i7-12700F（20 逻辑核心），31 GiB RAM，
  交换区 31 GiB；Go 1.27.5（`linux/amd64`），OpenJDK 21.0.13.1（仅作为系统信息记录，
  本轮未运行官方服务端）。
- `internal/*` 基准未启用 PGO（`cmd/gmcs/default.pgo` 只影响主程序构建）。
- 官方 1.21.11 对照数据沿用 2026-12-12（多人 loopback）与 2026-12-15
  （区块生成吞吐）的旧记录，见 §2.3/§2.4；本轮未重新启动官方服务端。
- 所有端到端数据均来自 `cmd/gmcsload` loopback 客户端，不是真实客户端渲染、
  真实公网或数小时 soak。

### 1.2 全量 micro-benchmark 复现

```bash
# 全部包、全部 benchmark（本轮命令）
go test -count=1 -run '^$' -bench=. -benchmem -timeout 30m ./...
# 等价的项目脚本：脚本会额外执行格式/链接/构建/vet/单测/race
scripts/test.sh --bench
# 固定入口基线（世界生成、存储、Tick、实体跟踪）
bash scripts/bench-baseline.sh 5
```

单个基准模板：`go test -count=5 -run '^$' -bench='^BenchmarkName$' -benchmem ./内部包`。
本轮 §2.1 表为 `-count=1` 的全量采集，用于确认所有基准可运行并给出当前量级；
严格优化前后对比请使用同一命令 `-count=3` 以上中位数。

### 1.3 三档内存 × 环境 × 玩家矩阵复现

```bash
# 45 个场景（主矩阵 27 + 100/300 补充 18）：
# env={1c1g,4c4g,full} × mode={low,mid,high} × players={10,50,100,300,500}
scripts/perf-matrix.sh --out logs/perf-matrix --players "10 50 100 300 500"
# 先构建 dist/gmcs 与 dist/gmcsload；脚本会为每个场景创建全新世界
# 仅主矩阵为：scripts/perf-matrix.sh --out logs/perf-matrix
# 仅补充 100/300 为：scripts/perf-matrix.sh --players "100 300"
```

脚本口径（见 `scripts/perf-matrix.sh`）：

- 环境模拟：`1c1g` = `GOMAXPROCS=1` + `memory_limit_mib=1024`；
  `4c4g` = `GOMAXPROCS=4` + `memory_limit_mib=4096`；`full` =
  `GOMAXPROCS=20` + `memory_limit_mib=0`（由 `memory_mode` 选择默认软上限）。
  **这是进程内模拟，不是真实 1 GiB/4 GiB 虚拟机或 cgroup 内存硬限制**；
  Go 软上限不阻止 RSS 短时超过上限。
- 服务器配置：`view_distance=10`、`max_players=600`、`max_connections=1024`、
  `max_mobs=0`、`spawn_monsters=false`、`online_mode=false`、创造模式、
  和平难度、`world_seed=4321`、`autosave_seconds=600`、全新世界目录。
- 客户端：`gmcsload -players N -duration 60s`（500 人为 `90s`）`-ramp 20ms`
  （10 人为 `100ms`，500 人为 `10ms`）`-move-interval 50ms -random-move
  -move-radius 256 -speed 5.6`，所有客户端集中在出生点附近、随机漫游。
- 采样：每秒读取 `/proc/<pid>/status` 的 `VmRSS`、`/proc/<pid>/stat` 的
  CPU tick 差值、`GET /debug/metrics` 的 Tick 分位数/过载次数/区块指标；
  峰值 RSS 为 1 秒采样峰值（非 `VmHWM` 内核峰值），CPU 为 1 秒区间平均的峰值，
  平均 CPU 为负载期间 1 秒样本均值；表中 Tick P50/P95/P99 为负载期间采样到
  的滚动 1024 帧分位数峰值（保守取最大），最大 Tick 为全程最大单帧。
- 本轮 100 / 300 玩家与 10 / 50 / 500 使用同一脚本单次全量采集（`--players "10 50 100 300 500"`），结果合并列于 §2.2 三张表。
- 由于 loopback 客户端共享 `127.0.0.1`，矩阵脚本为每个场景生成的临时配置
  显式关闭 `connection_rate_limit`（生产默认仍开启），否则单 IP 登录限流
  会限制 50 人以上场景的实际进入人数。
- 配置字段语义见 [CONFIG_AND_TOOLS.md §1.1.1](CONFIG_AND_TOOLS.md#111-内存模式memory_mode--memory_limit_mib)；
  三档只影响 worker、缓存、队列与 Go 软上限，不改变方块/协议/游戏规则。

## 2. 最新性能数据

### 2.1 全量 micro-benchmark（2027-01-02，`-count=1`）

命令：`go test -count=1 -run '^$' -bench=. -benchmem -timeout 30m ./...`。
本轮全量运行通过（退出码 0），共 1569 条结果（1452 个顶层 benchmark 结果，覆盖 14 个包，含子测试）；
源文件共 1454 个 `func Benchmark`，其中 `BenchmarkR1602DenseGridSample`（无 densityGrid）与
`BenchmarkR1804BlockStateWithPropsCheck`（注册表缺少 `minecraft:red_bed`）在本轮前置条件处 `b.Skip`，未产出结果。
**单次样本，不是稳定基线！**

| 包 | Benchmark | ns/op | B/op | allocs/op |
| --- | --- | ---: | ---: | ---: |
| `cmd/gmcsload` | `BenchmarkOptR1007_EncodeUnsignedChat` | 22.28 | 64 | 1 |
| `cmd/gmcsload` | `BenchmarkOptR1007_MovementStep` | 17.72 | 0 | 0 |
| `cmd/gmcsload` | `BenchmarkOptR1007_PacketStats` | 0.6954 | 0 | 0 |
| `cmd/gmcsload` | `BenchmarkOptR1007_ParseRemoveEntities` | 28.59 | 0 | 0 |
| `cmd/gmcsload` | `BenchmarkOptR1007_SendPosition` | 16.45 | 0 | 0 |
| `cmd/gmcsload` | `BenchmarkOptR1007_Tick` | 220.3 | 0 | 0 |
| `cmd/gmcsload` | `BenchmarkOptR1301_FlatGenerateChunk` | 213.7 | 1480 | 4 |
| `cmd/gmcsload` | `BenchmarkOptR1301_ParseAdvancementTabClosed` | 1.338 | 0 | 0 |
| `cmd/gmcsload` | `BenchmarkOptR1301_ParseAdvancementTabOpened` | 26.42 | 24 | 1 |
| `cmd/gmcsload` | `BenchmarkOptR1301_ParsePickItemFromBlock` | 1.857 | 0 | 0 |
| `cmd/gmcsload` | `BenchmarkOptR1301_ParseSetDifficulty` | 1.135 | 0 | 0 |
| `cmd/gmcsload` | `BenchmarkOptR1301_RefreshLook` | 9.877 | 0 | 0 |
| `internal/config` | `BenchmarkOptR1103_ConfigValidate` | 270.0 | 288 | 2 |
| `internal/config` | `BenchmarkOptR1103_ConfigValidateInvalid` | 13.57 | 16 | 1 |
| `internal/config` | `BenchmarkOptR1103_Load` | 7694 | 2950 | 10 |
| `internal/config` | `BenchmarkOptR1103_StringListUnmarshal` | 620.4 | 141 | 5 |
| `internal/config` | `BenchmarkOptR901_ConfigValidate` | 267.6 | 288 | 2 |
| `internal/config` | `BenchmarkOptR901_StringListUnmarshal` | 623.4 | 141 | 5 |
| `internal/config` | `BenchmarkR2003ConfigValidate` | 18.62 | 0 | 0 |
| `internal/config` | `BenchmarkR2003StringListUnmarshalSingle` | 29.52 | 24 | 1 |
| `internal/item` | `BenchmarkAppendSlotRawComponents` | 31.11 | 0 | 0 |
| `internal/item` | `BenchmarkAppendSlotSimple` | 2.871 | 0 | 0 |
| `internal/item` | `BenchmarkAppendSlotTypedComponents` | 45.66 | 0 | 0 |
| `internal/item` | `BenchmarkBookPageCountWritable` | 86.34 | 32 | 4 |
| `internal/item` | `BenchmarkInventoryAdd/MergeExisting` | 829.5 | 5384 | 2 |
| `internal/item` | `BenchmarkInventoryAdd/NewItemEmptySlot` | 673.8 | 5384 | 2 |
| `internal/item` | `BenchmarkInventoryAdd/NewItemIntoFullFront` | 1035 | 5384 | 2 |
| `internal/item` | `BenchmarkNormalizeTypedComponentsNoOp` | 6.174 | 0 | 0 |
| `internal/item` | `BenchmarkOptR702_AppendProfilePayload` | 115.4 | 0 | 0 |
| `internal/item` | `BenchmarkOptR702_ParseProfilePayload` | 233.9 | 192 | 5 |
| `internal/item` | `BenchmarkOptR702_PotDecorations` | 13.71 | 0 | 0 |
| `internal/item` | `BenchmarkOptR702_SetPotDecorations` | 64.35 | 93 | 3 |
| `internal/item` | `BenchmarkOptR702_WithPlayerProfile` | 224.8 | 352 | 3 |
| `internal/item` | `BenchmarkR1801AppendProfilePayload` | 83.75 | 80 | 1 |
| `internal/item` | `BenchmarkR1801InventoryAddSplit` | 709.8 | 5408 | 2 |
| `internal/item` | `BenchmarkR1801InventoryGetSetDamage` | 43.95 | 0 | 0 |
| `internal/item` | `BenchmarkR1801ParseProfilePayload` | 154.1 | 104 | 5 |
| `internal/item` | `BenchmarkR2001PotDecorations` | 13.76 | 0 | 0 |
| `internal/item` | `BenchmarkR2001SetPotDecorations` | 59.79 | 61 | 3 |
| `internal/item` | `BenchmarkR2101BannerLayers` | 42.35 | 80 | 1 |
| `internal/item` | `BenchmarkR2101ContainerContents` | 1009 | 3592 | 5 |
| `internal/item` | `BenchmarkR2101WithBannerLayers` | 89.32 | 40 | 2 |
| `internal/item` | `BenchmarkR2101WithContainerContents` | 605.6 | 96 | 2 |
| `internal/item` | `BenchmarkR2101WithLodestoneTracker` | 53.05 | 64 | 2 |
| `internal/item` | `BenchmarkR2101WithRawComponents` | 115.5 | 136 | 2 |
| `internal/item` | `BenchmarkR2101WithSuspiciousStewEffects` | 46.72 | 40 | 2 |
| `internal/item` | `BenchmarkR2101WithWritableBookPages` | 91.87 | 112 | 2 |
| `internal/item` | `BenchmarkSameKindSimple` | 4.485 | 0 | 0 |
| `internal/item` | `BenchmarkStackAppendSlotOptR3` | 16.01 | 0 | 0 |
| `internal/item` | `BenchmarkWeaponComponents/WithAttackRange` | 58.41 | 80 | 3 |
| `internal/item` | `BenchmarkWeaponComponents/WithDamageType` | 55.59 | 40 | 3 |
| `internal/item` | `BenchmarkWeaponComponents/WithKineticWeapon` | 74.64 | 144 | 3 |
| `internal/item` | `BenchmarkWeaponComponents/WithMinimumAttackCharge` | 43.77 | 40 | 3 |
| `internal/item` | `BenchmarkWeaponComponents/WithPiercingWeapon` | 45.87 | 40 | 3 |
| `internal/item` | `BenchmarkWeaponComponents/WithSwingAnimation` | 43.43 | 40 | 3 |
| `internal/item` | `BenchmarkWeaponComponents/WithUseEffects` | 46.71 | 48 | 3 |
| `internal/item` | `BenchmarkWithBannerLayers` | 70.46 | 37 | 2 |
| `internal/item` | `BenchmarkWithBaseColor` | 31.82 | 33 | 2 |
| `internal/item` | `BenchmarkWithContainerContents` | 134.5 | 56 | 2 |
| `internal/item` | `BenchmarkWithDyedColor` | 39.17 | 36 | 2 |
| `internal/item` | `BenchmarkWithFireworkExplosion` | 49.66 | 56 | 2 |
| `internal/item` | `BenchmarkWithLodestoneTracker` | 49.31 | 64 | 2 |
| `internal/item` | `BenchmarkWithMapID` | 37.61 | 33 | 2 |
| `internal/item` | `BenchmarkWithRawComponents` | 89.78 | 99 | 2 |
| `internal/item` | `BenchmarkWithRawComponentsMultiple` | 99.40 | 131 | 2 |
| `internal/logging` | `BenchmarkOptR802_TeeHandlerBothEnabled` | 570.4 | 0 | 0 |
| `internal/logging` | `BenchmarkOptR802_TeeHandlerFilteredOut` | 9.151 | 0 | 0 |
| `internal/logging` | `BenchmarkOptR802_TeeHandlerSingleEnabled` | 247.9 | 0 | 0 |
| `internal/logging` | `BenchmarkR2003SanitizeLogStringClean` | 16.81 | 0 | 0 |
| `internal/logging` | `BenchmarkR2003SanitizeLogStringDirty` | 59.43 | 48 | 1 |
| `internal/logging` | `BenchmarkR2003SanitizingHandlerClean` | 375.2 | 0 | 0 |
| `internal/logging` | `BenchmarkR2003TeeHandlerDiscard` | 481.0 | 0 | 0 |
| `internal/mcnbt` | `BenchmarkDecode` | 5815 | 3622 | 74 |
| `internal/mcnbt` | `BenchmarkDecodeGzipOptR3` | 2644 | 929 | 20 |
| `internal/mcnbt` | `BenchmarkDecodeNetwork` | 1884 | 3528 | 71 |
| `internal/mcnbt` | `BenchmarkDecodeRaw` | 1928 | 3528 | 71 |
| `internal/mcnbt` | `BenchmarkEncode` | 11052 | 1142 | 3 |
| `internal/mcnbt` | `BenchmarkEncodeNetwork` | 1234 | 576 | 1 |
| `internal/mcnbt` | `BenchmarkEncodeNetworkOptR3` | 388.6 | 160 | 1 |
| `internal/mcnbt` | `BenchmarkEncodeRaw` | 1240 | 576 | 1 |
| `internal/mcnbt` | `BenchmarkEncodeRawOptR3` | 398.4 | 160 | 1 |
| `internal/protocol` | `BenchmarkAppendAddEntityOptR3` | 20.73 | 0 | 0 |
| `internal/protocol` | `BenchmarkCFB8XORKeyStream` | 12123 | 0 | 0 |
| `internal/protocol` | `BenchmarkChatEncodersAndHelpers/AcknowledgedLength` | 0.1110 | 0 | 0 |
| `internal/protocol` | `BenchmarkChatEncodersAndHelpers/EncodePlayerInfoChatSession` | 89.50 | 640 | 1 |
| `internal/protocol` | `BenchmarkChatEncodersAndHelpers/ParseChatSessionUpdate` | 87.26 | 576 | 1 |
| `internal/protocol` | `BenchmarkCompressPacketFrame` | 40128 | 21042 | 1 |
| `internal/protocol` | `BenchmarkCompressPacketFramePooled` | 37200 | 0 | 0 |
| `internal/protocol` | `BenchmarkContainerEncoders/Close` | 5.084 | 2 | 1 |
| `internal/protocol` | `BenchmarkContainerEncoders/MountScreenOpen` | 9.630 | 8 | 1 |
| `internal/protocol` | `BenchmarkContainerEncoders/OpenScreen` | 13.64 | 16 | 1 |
| `internal/protocol` | `BenchmarkContainerEncoders/SetContent` | 107.2 | 128 | 1 |
| `internal/protocol` | `BenchmarkContainerEncoders/SetCursorItem` | 1.349 | 0 | 0 |
| `internal/protocol` | `BenchmarkContainerEncoders/SetProperty` | 8.396 | 8 | 1 |
| `internal/protocol` | `BenchmarkContainerEncoders/SetSlot` | 12.86 | 16 | 1 |
| `internal/protocol` | `BenchmarkDecodeFireworkExplosion` | 10.44 | 0 | 0 |
| `internal/protocol` | `BenchmarkEncodeAddEntity` | 44.25 | 64 | 1 |
| `internal/protocol` | `BenchmarkEncodeEncryptionRequest` | 40.05 | 176 | 1 |
| `internal/protocol` | `BenchmarkEncodeEntityHeadRotation` | 8.508 | 3 | 1 |
| `internal/protocol` | `BenchmarkEncodeEntityMetadataEffectParticles` | 16.06 | 32 | 1 |
| `internal/protocol` | `BenchmarkEncodeEntityMetadataVillagerData` | 6.812 | 8 | 1 |
| `internal/protocol` | `BenchmarkEncodeEntityPositionSync` | 5.328 | 0 | 0 |
| `internal/protocol` | `BenchmarkEncodeInitializeWorldBorder` | 20.79 | 48 | 1 |
| `internal/protocol` | `BenchmarkEncodeLoginPlay` | 49.03 | 112 | 1 |
| `internal/protocol` | `BenchmarkEncodePlayerAbilities` | 0.2510 | 0 | 0 |
| `internal/protocol` | `BenchmarkEncodePlayerChatMessage` | 43.72 | 144 | 1 |
| `internal/protocol` | `BenchmarkEncodePlayerInfoAddPlayer` | 30.43 | 80 | 1 |
| `internal/protocol` | `BenchmarkEncodePlayerInfoRemove` | 22.34 | 80 | 1 |
| `internal/protocol` | `BenchmarkEncodePongResponse` | 0.1106 | 0 | 0 |
| `internal/protocol` | `BenchmarkEncodeRespawn` | 24.26 | 48 | 1 |
| `internal/protocol` | `BenchmarkEncodeSetDefaultSpawnPosition` | 16.77 | 48 | 1 |
| `internal/protocol` | `BenchmarkEncodeSystemChat` | 16.23 | 48 | 1 |
| `internal/protocol` | `BenchmarkOptR1001_ParseAdvancementTab_Invalid` | 162.1 | 104 | 3 |
| `internal/protocol` | `BenchmarkOptR1001_ParseAdvancementTab_Valid` | 23.92 | 24 | 1 |
| `internal/protocol` | `BenchmarkOptR1001_ParseConfigurationAcknowledged` | 0.9348 | 0 | 0 |
| `internal/protocol` | `BenchmarkOptR1001_ParseHandshake` | 26.41 | 16 | 1 |
| `internal/protocol` | `BenchmarkOptR1001_ParsePickItemFromBlock` | 1.557 | 0 | 0 |
| `internal/protocol` | `BenchmarkOptR1001_ParsePlayPong` | 0.9030 | 0 | 0 |
| `internal/protocol` | `BenchmarkOptR1001_ParseQueryBlockNBT` | 1.441 | 0 | 0 |
| `internal/protocol` | `BenchmarkOptR1001_ParseSetDifficulty` | 1.031 | 0 | 0 |
| `internal/protocol` | `BenchmarkOptR1001_ParseSetSlotState` | 1.345 | 0 | 0 |
| `internal/protocol` | `BenchmarkOptR1401EncodeDeclareCommands` | 421.6 | 1056 | 3 |
| `internal/protocol` | `BenchmarkOptR1401EncodeEntityMetadata` | 93.09 | 104 | 8 |
| `internal/protocol` | `BenchmarkOptR1401EncodeInitializeWorldBorder` | 20.22 | 48 | 1 |
| `internal/protocol` | `BenchmarkOptR1401NBTEncodeGzip` | 2549 | 365 | 3 |
| `internal/protocol` | `BenchmarkOptR1401NBTEncodeRaw` | 422.5 | 144 | 1 |
| `internal/protocol` | `BenchmarkOptR1401ParseSetCreativeSlot` | 79.89 | 104 | 2 |
| `internal/protocol` | `BenchmarkOptR1401WritePacket` | 13.86 | 0 | 0 |
| `internal/protocol` | `BenchmarkOptR601_AppendNBTString` | 18.67 | 32 | 1 |
| `internal/protocol` | `BenchmarkOptR601_AppendNBTTranslatable` | 21.38 | 48 | 1 |
| `internal/protocol` | `BenchmarkOptR601_EncodeClientboundState` | 55.59 | 64 | 8 |
| `internal/protocol` | `BenchmarkOptR601_EncodeDeclareCommands` | 973.1 | 2400 | 3 |
| `internal/protocol` | `BenchmarkOptR601_EncodeMoveVehicle` | 16.34 | 48 | 1 |
| `internal/protocol` | `BenchmarkOptR601_EncodeResetScore` | 14.81 | 16 | 1 |
| `internal/protocol` | `BenchmarkOptR601_EncodeSetObjective` | 17.22 | 32 | 1 |
| `internal/protocol` | `BenchmarkOptR601_EncodeSetPassengers` | 19.75 | 16 | 1 |
| `internal/protocol` | `BenchmarkOptR601_EncodeSetScore` | 14.50 | 16 | 1 |
| `internal/protocol` | `BenchmarkOptR601_EncodeTabCompleteResponse` | 55.25 | 128 | 1 |
| `internal/protocol` | `BenchmarkOptR601_EncodeUpdateAttributes` | 68.09 | 192 | 1 |
| `internal/protocol` | `BenchmarkOptR601_SkipNBT` | 7.093 | 0 | 0 |
| `internal/protocol` | `BenchmarkOptR701_AppendInt64` | 0.6175 | 0 | 0 |
| `internal/protocol` | `BenchmarkOptR701_DecodeTrackedWaypoint` | 23.54 | 0 | 0 |
| `internal/protocol` | `BenchmarkOptR701_EncodeBossBarAddString` | 20.10 | 48 | 1 |
| `internal/protocol` | `BenchmarkOptR701_EncodeBossBarAddTranslatable` | 24.02 | 80 | 1 |
| `internal/protocol` | `BenchmarkOptR701_EncodeBossBarHealth` | 10.88 | 24 | 1 |
| `internal/protocol` | `BenchmarkOptR701_EncodeEntityVelocity` | 21.18 | 16 | 1 |
| `internal/protocol` | `BenchmarkOptR701_EncodeExplosion` | 18.14 | 48 | 1 |
| `internal/protocol` | `BenchmarkOptR701_EncodeLevelParticles` | 20.19 | 48 | 1 |
| `internal/protocol` | `BenchmarkOptR701_EncodeLoginPluginRequest` | 16.12 | 32 | 1 |
| `internal/protocol` | `BenchmarkOptR701_EncodeMovingPistonBlockEntity` | 155.1 | 176 | 1 |
| `internal/protocol` | `BenchmarkOptR701_EncodeOpenSignEditor` | 9.553 | 16 | 1 |
| `internal/protocol` | `BenchmarkOptR701_EncodePlayerCombatKill` | 15.93 | 32 | 1 |
| `internal/protocol` | `BenchmarkOptR701_EncodeRemoveMobEffect` | 8.405 | 4 | 1 |
| `internal/protocol` | `BenchmarkOptR701_EncodeSetEquipment` | 23.81 | 24 | 1 |
| `internal/protocol` | `BenchmarkOptR701_EncodeSetPlayerTeam` | 44.42 | 64 | 1 |
| `internal/protocol` | `BenchmarkOptR701_EncodeStopSound` | 17.64 | 48 | 1 |
| `internal/protocol` | `BenchmarkOptR701_EncodeTrackedWaypoint` | 29.86 | 64 | 1 |
| `internal/protocol` | `BenchmarkOptR701_EncodeUpdateMobEffect` | 15.44 | 16 | 1 |
| `internal/protocol` | `BenchmarkOptR701_MarshalVelocityPlayerInfo` | 304.9 | 256 | 4 |
| `internal/protocol` | `BenchmarkOptR701_ParseSignUpdate` | 58.67 | 32 | 4 |
| `internal/protocol` | `BenchmarkOptR701_ParseVelocityPlayerInfo` | 404.4 | 280 | 9 |
| `internal/protocol` | `BenchmarkOptR801_DecodeCustomClickAction` | 43.02 | 40 | 2 |
| `internal/protocol` | `BenchmarkOptR801_EncodeAwardStatistics` | 131.3 | 160 | 1 |
| `internal/protocol` | `BenchmarkOptR801_EncodeBrand` | 13.21 | 32 | 1 |
| `internal/protocol` | `BenchmarkOptR801_EncodeCodeOfConduct` | 19.41 | 80 | 1 |
| `internal/protocol` | `BenchmarkOptR801_EncodeCookieRequest` | 14.11 | 32 | 1 |
| `internal/protocol` | `BenchmarkOptR801_EncodeFeatureFlags` | 25.74 | 64 | 1 |
| `internal/protocol` | `BenchmarkOptR801_EncodeKnownPacks` | 31.23 | 64 | 1 |
| `internal/protocol` | `BenchmarkOptR801_EncodeLoginSuccessWithProperties` | 45.01 | 192 | 1 |
| `internal/protocol` | `BenchmarkOptR801_EncodeMapItemData` | 491.0 | 4864 | 1 |
| `internal/protocol` | `BenchmarkOptR801_EncodeMerchantOffers` | 55.65 | 288 | 1 |
| `internal/protocol` | `BenchmarkOptR801_EncodePlayShowDialog` | 16.32 | 64 | 1 |
| `internal/protocol` | `BenchmarkOptR801_EncodeRegistryData` | 224.6 | 1152 | 1 |
| `internal/protocol` | `BenchmarkOptR801_EncodeServerLinks` | 33.18 | 80 | 1 |
| `internal/protocol` | `BenchmarkOptR801_EncodeSetCompression` | 10.91 | 3 | 1 |
| `internal/protocol` | `BenchmarkOptR801_EncodeSetTitleText` | 1.647 | 0 | 0 |
| `internal/protocol` | `BenchmarkOptR801_EncodeSetTitlesAnimation` | 0.1102 | 0 | 0 |
| `internal/protocol` | `BenchmarkOptR801_EncodeTagQueryResponse` | 15.43 | 48 | 1 |
| `internal/protocol` | `BenchmarkOptR801_EncodeUpdateTags` | 88.83 | 128 | 1 |
| `internal/protocol` | `BenchmarkOptR801_OfflineUUID` | 81.11 | 0 | 0 |
| `internal/protocol` | `BenchmarkParsePlayerPositionRotation` | 2.876 | 0 | 0 |
| `internal/protocol` | `BenchmarkR1501DecodeProfileComponent` | 17.63 | 0 | 0 |
| `internal/protocol` | `BenchmarkR1501EncodeContainerSetContent` | 96.99 | 80 | 1 |
| `internal/protocol` | `BenchmarkR1501EncodeLevelParticles` | 19.30 | 48 | 1 |
| `internal/protocol` | `BenchmarkR1501EncodeMapItemData` | 1751 | 18432 | 1 |
| `internal/protocol` | `BenchmarkR1501EncodePongResponse` | 0.1399 | 0 | 0 |
| `internal/protocol` | `BenchmarkR1501EncodeRecipeBookSettings` | 0.1109 | 0 | 0 |
| `internal/protocol` | `BenchmarkR1501EncodeSetContainerSlot` | 12.82 | 16 | 1 |
| `internal/protocol` | `BenchmarkR1501EncodeSetPlayerTeam` | 39.56 | 64 | 1 |
| `internal/protocol` | `BenchmarkR1501EncodeSetScore` | 14.42 | 16 | 1 |
| `internal/protocol` | `BenchmarkR1501ParseContainerClick` | 5.152 | 0 | 0 |
| `internal/protocol` | `BenchmarkR1501ParsePlayerPosition` | 2.056 | 0 | 0 |
| `internal/protocol` | `BenchmarkR1501ParsePlayerPositionRotation` | 2.880 | 0 | 0 |
| `internal/protocol` | `BenchmarkR1501ParsePlayerRotation` | 1.645 | 0 | 0 |
| `internal/protocol` | `BenchmarkR1801ChatLastSeenChecksum` | 415.8 | 0 | 0 |
| `internal/protocol` | `BenchmarkR1801ChatSignaturePayload` | 150.6 | 1152 | 1 |
| `internal/protocol` | `BenchmarkR1801EncodeBrand` | 12.76 | 24 | 1 |
| `internal/protocol` | `BenchmarkR1801EncodeDecodeWaypoint` | 55.12 | 64 | 1 |
| `internal/protocol` | `BenchmarkR1801EncodeRegistryData` | 386.8 | 1280 | 1 |
| `internal/protocol` | `BenchmarkR1801EncodeUpdateTags` | 170.7 | 224 | 1 |
| `internal/protocol` | `BenchmarkR1801MarshalVelocityPlayerInfo` | 267.4 | 224 | 4 |
| `internal/protocol` | `BenchmarkR1801ParseKnownPacksResponse` | 144.4 | 144 | 7 |
| `internal/protocol` | `BenchmarkR1801ParseVelocityPlayerInfo` | 355.7 | 224 | 9 |
| `internal/protocol` | `BenchmarkR1901CustomStatLookup` | 5.876 | 0 | 0 |
| `internal/protocol` | `BenchmarkR1901EncodeAwardStatistics` | 109.2 | 128 | 1 |
| `internal/protocol` | `BenchmarkR1901EncodeBossBarAdd` | 17.95 | 48 | 1 |
| `internal/protocol` | `BenchmarkR1901EncodeBossBarAddString` | 19.64 | 48 | 1 |
| `internal/protocol` | `BenchmarkR1901EncodeBossBarAddTranslatable` | 23.10 | 80 | 1 |
| `internal/protocol` | `BenchmarkR1901EncodeBossBarHealth` | 1.235 | 0 | 0 |
| `internal/protocol` | `BenchmarkR1901EncodeBossBarStyle` | 12.67 | 24 | 1 |
| `internal/protocol` | `BenchmarkR1901EncodeClientboundState` | 41.85 | 56 | 6 |
| `internal/protocol` | `BenchmarkR1901EncodeCookieRequest` | 14.13 | 32 | 1 |
| `internal/protocol` | `BenchmarkR1901EncodeLoginDisconnect` | 13.99 | 32 | 1 |
| `internal/protocol` | `BenchmarkR1901EncodeLoginSuccessWithProperties` | 43.91 | 176 | 1 |
| `internal/protocol` | `BenchmarkR1901EncodeMoveVehicle` | 16.09 | 48 | 1 |
| `internal/protocol` | `BenchmarkR1901EncodeMovingPistonBlockEntity` | 155.2 | 176 | 1 |
| `internal/protocol` | `BenchmarkR1901EncodeOpenSignEditor` | 0.1136 | 0 | 0 |
| `internal/protocol` | `BenchmarkR1901EncodePlayShowDialog` | 11.89 | 8 | 2 |
| `internal/protocol` | `BenchmarkR1901EncodeSetCompression` | 10.95 | 3 | 1 |
| `internal/protocol` | `BenchmarkR1901EncodeSetPassengers` | 15.59 | 8 | 1 |
| `internal/protocol` | `BenchmarkR1901EncodeUpdateAttributes` | 53.97 | 144 | 1 |
| `internal/protocol` | `BenchmarkR1901OfflineUUID` | 82.96 | 0 | 0 |
| `internal/protocol` | `BenchmarkR1901ParseCookieResponse` | 47.30 | 56 | 2 |
| `internal/protocol` | `BenchmarkR1901ParseCustomClickAction` | 42.27 | 26 | 2 |
| `internal/protocol` | `BenchmarkR1901ParseLoginStart` | 22.38 | 16 | 1 |
| `internal/protocol` | `BenchmarkR1901ParseMoveVehicle` | 6.530 | 0 | 0 |
| `internal/protocol` | `BenchmarkR1901ParseSignUpdate` | 83.96 | 64 | 4 |
| `internal/protocol` | `BenchmarkR1901ValidIdentifier` | 21.89 | 0 | 0 |
| `internal/protocol` | `BenchmarkR2001CFB8Encrypt1` | 11.72 | 0 | 0 |
| `internal/protocol` | `BenchmarkR2001CFB8Encrypt128` | 1510 | 0 | 0 |
| `internal/protocol` | `BenchmarkR2001EncodeEncryptionRequest` | 40.74 | 176 | 1 |
| `internal/protocol` | `BenchmarkR2001EncodeEntityVelocityZero` | 11.44 | 3 | 1 |
| `internal/protocol` | `BenchmarkR2001EncodeExplosion` | 17.47 | 48 | 1 |
| `internal/protocol` | `BenchmarkR2001EncodeMerchantOffers` | 19.19 | 16 | 1 |
| `internal/protocol` | `BenchmarkR2001EncodeServerLinks` | 38.86 | 96 | 1 |
| `internal/protocol` | `BenchmarkR2001EncodeSetEquipment` | 18.41 | 16 | 1 |
| `internal/protocol` | `BenchmarkR2001EncodeSetTitleText` | 0.1110 | 0 | 0 |
| `internal/protocol` | `BenchmarkR2001EncodeSetTitlesAnimation` | 0.1106 | 0 | 0 |
| `internal/protocol` | `BenchmarkR2001EncodeStopSound` | 15.45 | 24 | 1 |
| `internal/protocol` | `BenchmarkR2001EncodeTagQueryResponse` | 8.592 | 5 | 1 |
| `internal/protocol` | `BenchmarkR2001EncodeUpdateMobEffect` | 11.01 | 8 | 1 |
| `internal/protocol` | `BenchmarkR2001ParseHandshake` | 28.88 | 16 | 1 |
| `internal/protocol` | `BenchmarkR2001ParseSelectTrade` | 2.471 | 0 | 0 |
| `internal/protocol` | `BenchmarkR2001ParseTagQueryResponse` | 9.963 | 3 | 1 |
| `internal/protocol` | `BenchmarkR2001ServerHash` | 151.9 | 48 | 1 |
| `internal/protocol` | `BenchmarkR2101DecodeComponentPayloadLeaf` | 1.853 | 0 | 0 |
| `internal/protocol` | `BenchmarkR2101EncodeAddEntity` | 37.68 | 48 | 1 |
| `internal/protocol` | `BenchmarkR2101EncodeBlockUpdate` | 11.22 | 16 | 1 |
| `internal/protocol` | `BenchmarkR2101EncodeCollect` | 4.896 | 4 | 1 |
| `internal/protocol` | `BenchmarkR2101EncodeEntityDestroy` | 29.77 | 24 | 1 |
| `internal/protocol` | `BenchmarkR2101EncodeEntityMetadataBool` | 6.522 | 8 | 1 |
| `internal/protocol` | `BenchmarkR2101EncodeEntityMetadataByte` | 6.807 | 8 | 1 |
| `internal/protocol` | `BenchmarkR2101EncodeEntityMetadataEffectParticles` | 14.88 | 24 | 1 |
| `internal/protocol` | `BenchmarkR2101EncodeEntityMetadataFloat` | 11.97 | 16 | 1 |
| `internal/protocol` | `BenchmarkR2101EncodeEntityMetadataItemAt` | 12.80 | 16 | 1 |
| `internal/protocol` | `BenchmarkR2101EncodeEntityMetadataVarInt` | 6.498 | 8 | 1 |
| `internal/protocol` | `BenchmarkR2101EncodeEntityMetadataVillagerData` | 6.692 | 8 | 1 |
| `internal/protocol` | `BenchmarkR2101EncodeHurtAnimation` | 8.453 | 8 | 1 |
| `internal/protocol` | `BenchmarkR2101EncodePlayerChatMessage` | 33.63 | 80 | 1 |
| `internal/protocol` | `BenchmarkR2101EncodeRemoveEntities` | 26.37 | 24 | 1 |
| `internal/protocol` | `BenchmarkR2101EncodeSetHeldSlot` | 5.524 | 2 | 1 |
| `internal/protocol` | `BenchmarkR2101EncodeSetPlayerInventory` | 9.299 | 8 | 1 |
| `internal/protocol` | `BenchmarkReadPacket` | 53.01 | 256 | 1 |
| `internal/protocol` | `BenchmarkReadPacketWithCompression` | 896.2 | 1287 | 2 |
| `internal/protocol` | `BenchmarkReadPacketWithCompressionUncompressed` | 36.80 | 64 | 1 |
| `internal/protocol` | `BenchmarkRecipeEncoders/PlaceGhostRecipe` | 49.23 | 32 | 1 |
| `internal/protocol` | `BenchmarkRecipeEncoders/RecipeBookAdd` | 1728 | 1152 | 1 |
| `internal/protocol` | `BenchmarkRecipeEncoders/RecipeBookRemove` | 48.30 | 48 | 1 |
| `internal/protocol` | `BenchmarkRecipeEncoders/RecipeBookSettings` | 0.1118 | 0 | 0 |
| `internal/protocol` | `BenchmarkRecipeEncoders/UpdateRecipes` | 199.6 | 256 | 1 |
| `internal/protocol` | `BenchmarkServerHash` | 156.7 | 48 | 1 |
| `internal/protocol` | `BenchmarkSignedChatCommandRoundTrip/Marshal` | 126.4 | 896 | 1 |
| `internal/protocol` | `BenchmarkSignedChatCommandRoundTrip/Parse` | 245.5 | 952 | 6 |
| `internal/protocol` | `BenchmarkStreamWriterWrite` | 17843 | 0 | 0 |
| `internal/protocol` | `BenchmarkWritePacket` | 13.90 | 0 | 0 |
| `internal/protocol` | `BenchmarkWritePacketWithCompression` | 20940 | 14 | 0 |
| `internal/registry` | `BenchmarkBrewingLookups/ContainerMixHit` | 2.685 | 0 | 0 |
| `internal/registry` | `BenchmarkBrewingLookups/HasMix` | 3.052 | 0 | 0 |
| `internal/registry` | `BenchmarkBrewingLookups/IsContainerItem` | 2.308 | 0 | 0 |
| `internal/registry` | `BenchmarkBrewingLookups/IsIngredientHit` | 2.273 | 0 | 0 |
| `internal/registry` | `BenchmarkBrewingLookups/IsIngredientMiss` | 2.260 | 0 | 0 |
| `internal/registry` | `BenchmarkBrewingLookups/PotionMixHit` | 2.625 | 0 | 0 |
| `internal/registry` | `BenchmarkCompostChance/Hit` | 0.1096 | 0 | 0 |
| `internal/registry` | `BenchmarkCompostChance/Miss` | 0.1115 | 0 | 0 |
| `internal/registry` | `BenchmarkEnchantLookups/EnchantableValue` | 0.1239 | 0 | 0 |
| `internal/registry` | `BenchmarkEnchantLookups/EnchantmentID` | 4.327 | 0 | 0 |
| `internal/registry` | `BenchmarkEnchantLookups/EnchantmentIsCurse` | 0.1763 | 0 | 0 |
| `internal/registry` | `BenchmarkEnchantLookups/InEnchantingTable` | 0.1594 | 0 | 0 |
| `internal/registry` | `BenchmarkFireFlammability` | 0.1584 | 0 | 0 |
| `internal/registry` | `BenchmarkFuelBurnTicks/HitItem` | 0.3099 | 0 | 0 |
| `internal/registry` | `BenchmarkFuelBurnTicks/HitTag` | 0.3093 | 0 | 0 |
| `internal/registry` | `BenchmarkFuelBurnTicks/Miss` | 0.3099 | 0 | 0 |
| `internal/registry` | `BenchmarkItemLookups/ArmorStats` | 0.5244 | 0 | 0 |
| `internal/registry` | `BenchmarkItemLookups/Food` | 0.5146 | 0 | 0 |
| `internal/registry` | `BenchmarkItemLookups/HasStoredEnchantments` | 0.5160 | 0 | 0 |
| `internal/registry` | `BenchmarkItemLookups/IsRepairMaterial` | 1.209 | 0 | 0 |
| `internal/registry` | `BenchmarkItemLookups/ItemDisplayName` | 0.3156 | 0 | 0 |
| `internal/registry` | `BenchmarkItemLookups/ItemName` | 0.5141 | 0 | 0 |
| `internal/registry` | `BenchmarkItemLookups/ItemTool` | 0.5146 | 0 | 0 |
| `internal/registry` | `BenchmarkItemLookups/MaxDamage` | 0.5240 | 0 | 0 |
| `internal/registry` | `BenchmarkItemLookups/PlayerEquippableSlot` | 0.5159 | 0 | 0 |
| `internal/registry` | `BenchmarkItemLookups/StaticEntryID` | 30.72 | 0 | 0 |
| `internal/registry` | `BenchmarkOptR1001_BlockHardness` | 0.4188 | 0 | 0 |
| `internal/registry` | `BenchmarkOptR702_BlockHardness` | 0.7230 | 0 | 0 |
| `internal/registry` | `BenchmarkOptR702_BlockNameInTag` | 24.89 | 0 | 0 |
| `internal/registry` | `BenchmarkOptR702_BlockTagContains` | 12.35 | 0 | 0 |
| `internal/registry` | `BenchmarkOptR702_DefaultSpearWeaponProfile` | 0.5153 | 0 | 0 |
| `internal/registry` | `BenchmarkOptR702_ItemAttackDamage` | 0.1102 | 0 | 0 |
| `internal/registry` | `BenchmarkOptR702_ItemAttackSpeed` | 0.1108 | 0 | 0 |
| `internal/registry` | `BenchmarkOptR702_ItemCombatStat` | 0.2086 | 0 | 0 |
| `internal/registry` | `BenchmarkOptR702_PotionColor` | 0.1122 | 0 | 0 |
| `internal/registry` | `BenchmarkOptR702_PotionEffectList` | 0.1107 | 0 | 0 |
| `internal/registry` | `BenchmarkParseRecipeResultComponentsEmpty` | 3.504 | 0 | 0 |
| `internal/registry` | `BenchmarkPlacementStates/DoorState_ClosedUnpowered` | 42.99 | 0 | 0 |
| `internal/registry` | `BenchmarkPlacementStates/FenceGateState_ClosedUnpowered` | 33.01 | 0 | 0 |
| `internal/registry` | `BenchmarkPlacementStates/SignState_Standing` | 33.95 | 0 | 0 |
| `internal/registry` | `BenchmarkPlacementStates/TrapdoorState_ClosedUnpowered` | 37.64 | 0 | 0 |
| `internal/registry` | `BenchmarkR1601BrewingContainerMix` | 2.637 | 0 | 0 |
| `internal/registry` | `BenchmarkR1601BrewingHasMix` | 8.056 | 0 | 0 |
| `internal/registry` | `BenchmarkR1601BrewingIsIngredient` | 5.097 | 0 | 0 |
| `internal/registry` | `BenchmarkR1601BrewingPotionMix` | 6.019 | 0 | 0 |
| `internal/registry` | `BenchmarkR1601ItemLookups` | 1.362 | 0 | 0 |
| `internal/registry` | `BenchmarkR1601ShapeBoxesKey` | 26.77 | 48 | 1 |
| `internal/registry` | `BenchmarkR1601StaticEntryName` | 8.403 | 0 | 0 |
| `internal/registry` | `BenchmarkR1601ToolMiningSpeed` | 15.79 | 0 | 0 |
| `internal/registry` | `BenchmarkR1801FireFlammability` | 0.3807 | 0 | 0 |
| `internal/registry` | `BenchmarkR1801ParseRecipeResultComponents` | 3666 | 2106 | 38 |
| `internal/registry` | `BenchmarkR1801ParseRecipeResultComponentsSingle` | 637.4 | 608 | 8 |
| `internal/registry` | `BenchmarkR1901DefaultSpearWeaponProfile` | 0.4205 | 0 | 0 |
| `internal/registry` | `BenchmarkR1901FuelBurnTicks` | 0.3114 | 0 | 0 |
| `internal/registry` | `BenchmarkR2001FireFlammability` | 0.1071 | 0 | 0 |
| `internal/registry` | `BenchmarkR2001ItemAttackDamage` | 0.1094 | 0 | 0 |
| `internal/registry` | `BenchmarkR2001ItemAttackSpeed` | 0.1107 | 0 | 0 |
| `internal/registry` | `BenchmarkR2001ItemCombatStat` | 0.1098 | 0 | 0 |
| `internal/registry` | `BenchmarkRecipes/CookingRecipeFor` | 5.938 | 0 | 0 |
| `internal/registry` | `BenchmarkRecipes/MatchCraftingResult_Miss` | 626.9 | 0 | 0 |
| `internal/registry` | `BenchmarkRecipes/MatchCraftingResult_Shaped2x2` | 177.0 | 0 | 0 |
| `internal/registry` | `BenchmarkRecipes/MatchCraftingResult_Shaped3x3` | 148.6 | 0 | 0 |
| `internal/registry` | `BenchmarkRecipes/MatchCraftingResult_Shapeless` | 412.0 | 0 | 0 |
| `internal/registry` | `BenchmarkRecipes/MatchSmithing` | 15.93 | 0 | 0 |
| `internal/registry` | `BenchmarkRecipes/TrimMaterialForItem` | 0.1132 | 0 | 0 |
| `internal/registry` | `BenchmarkStateLookups/AnvilDamageNext` | 12.54 | 0 | 0 |
| `internal/registry` | `BenchmarkStateLookups/BlockStateAge` | 2.058 | 0 | 0 |
| `internal/registry` | `BenchmarkStateLookups/BlockStateRangeOf` | 0.7224 | 0 | 0 |
| `internal/registry` | `BenchmarkStateLookups/BlockStateWithProps_0` | 4.533 | 0 | 0 |
| `internal/registry` | `BenchmarkStateLookups/BlockStateWithProps_1` | 64.28 | 0 | 0 |
| `internal/registry` | `BenchmarkStateLookups/BlockStateWithProps_3` | 132.6 | 0 | 0 |
| `internal/registry` | `BenchmarkStateLookups/FarmlandMoisture` | 12.57 | 0 | 0 |
| `internal/registry` | `BenchmarkStateLookups/LecternStateHasBook` | 1.307 | 0 | 0 |
| `internal/registry` | `BenchmarkStateLookups/StateProps_Hit` | 0.1099 | 0 | 0 |
| `internal/registry` | `BenchmarkStateLookups/StateProps_Miss` | 0.1097 | 0 | 0 |
| `internal/registry` | `BenchmarkStateLookups/StateWithProps_Door` | 70.34 | 0 | 0 |
| `internal/registry` | `BenchmarkStateLookups/StateWithProps_Stair` | 51.22 | 0 | 0 |
| `internal/registry` | `BenchmarkTagLookups/BlockInTag` | 4.698 | 0 | 0 |
| `internal/registry` | `BenchmarkTagLookups/DamageTypeInTag` | 4.559 | 0 | 0 |
| `internal/registry` | `BenchmarkTagLookups/ItemInTagHit` | 4.398 | 0 | 0 |
| `internal/registry` | `BenchmarkTagLookups/ItemInTagMiss` | 4.507 | 0 | 0 |
| `internal/registry` | `BenchmarkTagLookups/SyncTagEntries` | 13.29 | 0 | 0 |
| `internal/server` | `BenchmarkAgentStepObserve` | 6365 | 270 | 1 |
| `internal/server` | `BenchmarkArrowSweepAgainstMobs` | 83.23 | 0 | 0 |
| `internal/server` | `BenchmarkBlockDropsFortune` | 55.49 | 0 | 0 |
| `internal/server` | `BenchmarkBrainFamilyMatrix/allay` | 100320 | 1 | 0 |
| `internal/server` | `BenchmarkBrainFamilyMatrix/aquatic_squid` | 106122 | 23 | 0 |
| `internal/server` | `BenchmarkBrainFamilyMatrix/axolotl` | 159710 | 60 | 1 |
| `internal/server` | `BenchmarkBrainFamilyMatrix/blaze` | 41142 | 77 | 0 |
| `internal/server` | `BenchmarkBrainFamilyMatrix/breeze` | 39335 | 51 | 0 |
| `internal/server` | `BenchmarkBrainFamilyMatrix/creaking` | 38114 | 68 | 0 |
| `internal/server` | `BenchmarkBrainFamilyMatrix/endermite` | 39038 | 58 | 0 |
| `internal/server` | `BenchmarkBrainFamilyMatrix/evoker` | 40456 | 91 | 0 |
| `internal/server` | `BenchmarkBrainFamilyMatrix/fish_cod` | 122664 | 43 | 0 |
| `internal/server` | `BenchmarkBrainFamilyMatrix/frog` | 39963 | 77 | 0 |
| `internal/server` | `BenchmarkBrainFamilyMatrix/ghast` | 27110 | 0 | 0 |
| `internal/server` | `BenchmarkBrainFamilyMatrix/giant` | 39235 | 60 | 0 |
| `internal/server` | `BenchmarkBrainFamilyMatrix/guardian` | 121544 | 42 | 0 |
| `internal/server` | `BenchmarkBrainFamilyMatrix/illusioner` | 39682 | 66 | 0 |
| `internal/server` | `BenchmarkBrainFamilyMatrix/nautilus` | 91239 | 36 | 0 |
| `internal/server` | `BenchmarkBrainFamilyMatrix/parched` | 38582 | 84 | 0 |
| `internal/server` | `BenchmarkBrainFamilyMatrix/phantom` | 264867 | 159 | 1 |
| `internal/server` | `BenchmarkBrainFamilyMatrix/pillager` | 40523 | 49 | 0 |
| `internal/server` | `BenchmarkBrainFamilyMatrix/pufferfish` | 116771 | 42 | 0 |
| `internal/server` | `BenchmarkBrainFamilyMatrix/ravager` | 78198 | 94 | 0 |
| `internal/server` | `BenchmarkBrainFamilyMatrix/shulker` | 25636 | 0 | 0 |
| `internal/server` | `BenchmarkBrainFamilyMatrix/silverfish` | 89893 | 103 | 0 |
| `internal/server` | `BenchmarkBrainFamilyMatrix/slime` | 28247 | 34 | 1 |
| `internal/server` | `BenchmarkBrainFamilyMatrix/tadpole` | 129550 | 46 | 1 |
| `internal/server` | `BenchmarkBrainFamilyMatrix/vex` | 26564 | 0 | 0 |
| `internal/server` | `BenchmarkBrainFamilyMatrix/warden` | 34046 | 53 | 0 |
| `internal/server` | `BenchmarkBrainFamilyMatrix/witch` | 39826 | 72 | 0 |
| `internal/server` | `BenchmarkBrainFamilyMatrix/wither` | 38003 | 33 | 0 |
| `internal/server` | `BenchmarkBrainMobAITick` | 160112 | 687 | 0 |
| `internal/server` | `BenchmarkChunkPacketCacheHit` | 55.07 | 0 | 0 |
| `internal/server` | `BenchmarkCropTick` | 69.86 | 0 | 0 |
| `internal/server` | `BenchmarkCropTick256` | 4342 | 5637 | 0 |
| `internal/server` | `BenchmarkDragonPartsUpdate` | 46.77 | 0 | 0 |
| `internal/server` | `BenchmarkDragonPathfinding` | 89.92 | 0 | 0 |
| `internal/server` | `BenchmarkEntityInsideBlocks` | 1485 | 0 | 0 |
| `internal/server` | `BenchmarkEntityTracking` | 1684 | 0 | 0 |
| `internal/server` | `BenchmarkFireTick` | 26117 | 143939 | 2 |
| `internal/server` | `BenchmarkFluidHeightForBox/dry_item` | 49.10 | 0 | 0 |
| `internal/server` | `BenchmarkFluidHeightForBox/dry_mob` | 49.08 | 0 | 0 |
| `internal/server` | `BenchmarkFluidHeightForBox/tall` | 108.5 | 0 | 0 |
| `internal/server` | `BenchmarkFluidHeightForBox/water_mob` | 105.8 | 0 | 0 |
| `internal/server` | `BenchmarkFluidHeightForBox/waterlogged_mob` | 94.32 | 0 | 0 |
| `internal/server` | `BenchmarkGossipPropagation` | 679.4 | 487 | 3 |
| `internal/server` | `BenchmarkHeadlessRestoreSnapshot` | 354.9 | 0 | 0 |
| `internal/server` | `BenchmarkHeadlessStep1000` | 3942103 | 9402 | 52 |
| `internal/server` | `BenchmarkHopperChunkScan` | 924.2 | 384 | 1 |
| `internal/server` | `BenchmarkHopperScan` | 3914 | 2688 | 3 |
| `internal/server` | `BenchmarkHopperTick` | 24652 | 535 | 0 |
| `internal/server` | `BenchmarkItemMergeScan` | 45783 | 6 | 0 |
| `internal/server` | `BenchmarkItemTick` | 18065 | 2 | 0 |
| `internal/server` | `BenchmarkItemWaterFlowPush` | 173.2 | 0 | 0 |
| `internal/server` | `BenchmarkLightningTickClear` | 21.51 | 0 | 0 |
| `internal/server` | `BenchmarkLightningTickThunder` | 66.03 | 5 | 0 |
| `internal/server` | `BenchmarkMapRender` | 33966 | 0 | 0 |
| `internal/server` | `BenchmarkMobAIParallelPathfinding/Parallel_Default` | 5465517 | 122915 | 132 |
| `internal/server` | `BenchmarkMobAIParallelPathfinding/Serial_1Worker` | 28923759 | 100545 | 648 |
| `internal/server` | `BenchmarkMobAITick` | 179029 | 47 | 6 |
| `internal/server` | `BenchmarkMobPath3DModes/Allay` | 131678 | 44 | 0 |
| `internal/server` | `BenchmarkMobPath3DModes/Flying` | 433861 | 148 | 0 |
| `internal/server` | `BenchmarkMobPath3DModes/Water` | 258451 | 92 | 0 |
| `internal/server` | `BenchmarkMovementValidation` | 1646 | 139 | 2 |
| `internal/server` | `BenchmarkOptR1002_CreeperAvoidFarCats` | 15.30 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1002_MobQueryResetEmpty` | 32.46 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1002_NautilusSaddleHomeInside` | 4.592 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1002_SkeletonStrafeInRange` | 9.859 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1002_SkeletonStrafeOutOfRange` | 5.514 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1002_TargetSightSameVoxel` | 7.892 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1002_WrapDegreesInRange` | 1.676 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1003_DolphinGraceIdleNoTargets` | 1.136 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1003_FoxPounceFarPrey` | 148.7 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1003_IronGolemRepair` | 31.50 | 48 | 2 |
| `internal/server` | `BenchmarkOptR1003_PiglinBarterEntryForRoll` | 22.63 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1003_ShulkerUnsupportedAir` | 12.59 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1003_StoredVillagerGossips` | 219.2 | 480 | 2 |
| `internal/server` | `BenchmarkOptR1003_StoredVillagerGossipsBelowThreshold` | 41.66 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1003_StriderInWarmBlockAir` | 21.88 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1003_WitherBreakTargetsAir` | 404.5 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1004_BambooAge` | 2.627 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1004_CandleBlockNameOf` | 5.277 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1004_ConcreteStateLookup` | 3.075 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1004_CopperBulbCheck` | 3.043 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1004_EndCrystalBaseCheck` | 18.49 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1004_SeaPickleInfo` | 9.673 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1004_SpongeAbsorbDry` | 83.67 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1005_EqualFoldASCII` | 2.083 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1005_LowerASCII` | 7.948 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1005_SpawnpointCoords` | 203.1 | 104 | 3 |
| `internal/server` | `BenchmarkOptR1005_StopSound` | 150.3 | 56 | 2 |
| `internal/server` | `BenchmarkOptR1005_TeamMsg` | 578.9 | 160 | 2 |
| `internal/server` | `BenchmarkOptR1005_TickQuery` | 77.01 | 144 | 2 |
| `internal/server` | `BenchmarkOptR1005_TickStep` | 57.18 | 48 | 1 |
| `internal/server` | `BenchmarkOptR1005_Transfer` | 71.61 | 24 | 1 |
| `internal/server` | `BenchmarkOptR1005_Version` | 67.83 | 160 | 2 |
| `internal/server` | `BenchmarkOptR1006_CookieLookupEmpty` | 10.80 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1006_CookieLookupEmptyPayload` | 13.87 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1006_CookieLookupHit` | 22.20 | 8 | 1 |
| `internal/server` | `BenchmarkOptR1006_DifficultyPacket` | 1.141 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1006_ServerLinksPacket` | 53.95 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1006_SetDifficulty` | 16.13 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1006_WriteAtomicFile` | 7525 | 1511 | 18 |
| `internal/server` | `BenchmarkOptR1101_BanLookup` | 50.13 | 8 | 1 |
| `internal/server` | `BenchmarkOptR1101_DataSetStackExtraNBT` | 205.5 | 128 | 4 |
| `internal/server` | `BenchmarkOptR1101_DataSignField` | 113.0 | 16 | 1 |
| `internal/server` | `BenchmarkOptR1101_IsWebSocketUpgrade` | 155.7 | 48 | 2 |
| `internal/server` | `BenchmarkOptR1101_MSMPAuthorize` | 35.77 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1101_MSMPDispatchBatch` | 10626 | 5383 | 84 |
| `internal/server` | `BenchmarkOptR1101_MSMPDispatchStatus` | 1531 | 1081 | 15 |
| `internal/server` | `BenchmarkOptR1101_NormalizeIP` | 140.0 | 64 | 3 |
| `internal/server` | `BenchmarkOptR1101_WebAdminJSON` | 885.8 | 195 | 4 |
| `internal/server` | `BenchmarkOptR1102_BossBarParseBool` | 10.54 | 3 | 0 |
| `internal/server` | `BenchmarkOptR1102_ConsoleSeed` | 63.48 | 96 | 3 |
| `internal/server` | `BenchmarkOptR1102_EncodeDialogInlineNBT` | 34.30 | 112 | 1 |
| `internal/server` | `BenchmarkOptR1102_ExpandDialogTemplate` | 1192 | 1671 | 21 |
| `internal/server` | `BenchmarkOptR1102_IsDamageClause` | 3.830 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1102_IsZipDatapackFile` | 0.1112 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1102_ItemReplaceEntitySlot` | 18.81 | 2 | 0 |
| `internal/server` | `BenchmarkOptR1102_ScoreboardDisplayFromJSON` | 364.2 | 272 | 7 |
| `internal/server` | `BenchmarkOptR1102_SortStoredStats` | 5181 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1102_StopwatchQuery` | 83.34 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1102_VanillaCriterionCompleted` | 147.1 | 152 | 2 |
| `internal/server` | `BenchmarkOptR1201_HashServerLinks` | 46.84 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1201_MobBodyEquipmentAllowed_NonBodyMob` | 1.447 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1201_MobBodyEquipmentAllowed_Wolf` | 16.27 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1201_NormalizeCodeOfConductLocale` | 12.96 | 2 | 0 |
| `internal/server` | `BenchmarkOptR1201_ParseResourcePackResponse` | 6.202 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1201_ParseUndashedUUID` | 23.41 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1201_ScoreboardDisplayComponent` | 14.47 | 16 | 1 |
| `internal/server` | `BenchmarkOptR1201_ScoreboardSlotID` | 17.43 | 1 | 0 |
| `internal/server` | `BenchmarkOptR1201_UUIDString` | 11.67 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1201_ValidateStrictJSON_Nested` | 1034 | 976 | 36 |
| `internal/server` | `BenchmarkOptR1201_ValidateStrictJSON_SmallObject` | 543.6 | 736 | 19 |
| `internal/server` | `BenchmarkOptR1202_AttributeCommandGet` | 313.5 | 187 | 6 |
| `internal/server` | `BenchmarkOptR1202_LootCommandUsage` | 86.39 | 228 | 2 |
| `internal/server` | `BenchmarkOptR1202_ParseCommandPosition` | 69.40 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1202_ParsePackMeta` | 2168 | 1177 | 40 |
| `internal/server` | `BenchmarkOptR1202_ParsePlaySoundLevels` | 49.65 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1202_ParseSpreadCoordinate` | 25.59 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1202_PlaceCommandUsage` | 134.9 | 184 | 2 |
| `internal/server` | `BenchmarkOptR1202_RandomDraw` | 104.9 | 29 | 2 |
| `internal/server` | `BenchmarkOptR1202_SplitCommandTokens` | 411.9 | 1104 | 5 |
| `internal/server` | `BenchmarkOptR1202_SplitCommandTokensWithOffsets` | 369.2 | 1016 | 7 |
| `internal/server` | `BenchmarkOptR1202_SpreadEntitiesGroupsNoTeams` | 1016 | 10368 | 2 |
| `internal/server` | `BenchmarkOptR1303_AppendWitherBreakTargetsAir` | 398.0 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1303_ShulkerFightReuseLOS` | 5.544 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1303_SlimeJumpSincos` | 9.134 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1303_WitherFightOutOfRange` | 9198 | 120 | 0 |
| `internal/server` | `BenchmarkOptR1304_AlertPiglinGroup` | 431.1 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1304_JohnnyPrey` | 351.7 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1304_NearestRaiderPrey` | 1651 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1304_RiptideSegmentDistSq` | 3.113 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1304_SkeletonStrafeStep` | 9.833 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1305_DragonExitPortalStageIDs` | 4.380 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1305_FoxPounceIndexed` | 8.502 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1305_PiglinBarterRoll` | 51.05 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1305_TraderLlamaFollow` | 9.017 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1305_VillagerDynamicEnchantedBook` | 62.84 | 8 | 1 |
| `internal/server` | `BenchmarkOptR1305_WitherBreakTargets` | 405.3 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1306_ChorusPlantState` | 188.9 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1306_DecayLeavesAround` | 69967 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1306_LeafStateFlags` | 0.1120 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1306_MegaOakTreeBlocks` | 2093 | 16320 | 8 |
| `internal/server` | `BenchmarkOptR1306_SaplingTreeBlocks` | 96.11 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1307_ApplyBlockEntityNBTFields` | 203.2 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1307_ConcreteStateForPowder` | 2.427 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1307_CopperBulbState` | 3.104 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1307_CopperTableLookup` | 0.5495 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1307_EnderChestSnapshot` | 37.04 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1307_NoteBlockInstrumentID` | 1.861 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1307_ShelfStateDecodeAndEncode` | 27.33 | 64 | 1 |
| `internal/server` | `BenchmarkOptR1308_BlockSoundForState` | 2.978 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1308_ContainerSoundID` | 17.84 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1308_EndermanTeleportPacket` | 22.27 | 48 | 1 |
| `internal/server` | `BenchmarkOptR1308_LookupCandleLitMiss` | 2.290 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1308_MovingPistonBlockState` | 6.794 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1308_RespawnAnchorCharges` | 0.8422 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1308_SnowballHitParticle` | 7.189 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1308_SpecialBookDisplays` | 5158 | 16144 | 118 |
| `internal/server` | `BenchmarkOptR1308_ThrowDirection` | 32.15 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1309_FieldsEffect` | 40.05 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1309_FieldsFillBiome` | 38.67 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1309_RideMessage` | 8.208 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1309_TrimCommandBlock` | 7.435 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1310_EggStackCache` | 8.028 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1310_MobPickItemNameLookup` | 2.058 | 0 | 0 |
| `internal/server` | `BenchmarkOptR1310_RareScanCacheClear` | 504.9 | 768 | 16 |
| `internal/server` | `BenchmarkOptR1310_WithinPickReach` | 5.618 | 0 | 0 |
| `internal/server` | `BenchmarkOptR510_AttributeModifierProtocolID` | 48.66 | 48 | 1 |
| `internal/server` | `BenchmarkOptR510_AttributesStored` | 164.6 | 256 | 2 |
| `internal/server` | `BenchmarkOptR510_ContainerPickupLeft` | 87.59 | 24 | 1 |
| `internal/server` | `BenchmarkOptR510_ContainerQuickMove` | 811.3 | 48 | 2 |
| `internal/server` | `BenchmarkOptR510_EffectParticles/Mob` | 48.43 | 32 | 2 |
| `internal/server` | `BenchmarkOptR510_EffectParticles/Session` | 51.00 | 32 | 2 |
| `internal/server` | `BenchmarkOptR510_LootRoll` | 580.1 | 1007 | 2 |
| `internal/server` | `BenchmarkOptR510_MaceSmashKnockbackNearby` | 426.0 | 0 | 0 |
| `internal/server` | `BenchmarkOptR510_TickXPOrbs` | 6371 | 7 | 0 |
| `internal/server` | `BenchmarkOptR606EnvBoolAt` | 291.4 | 0 | 0 |
| `internal/server` | `BenchmarkOptR606EnvFloatAt` | 288.8 | 0 | 0 |
| `internal/server` | `BenchmarkOptR606EnvPiglinsZombify` | 268.6 | 0 | 0 |
| `internal/server` | `BenchmarkOptR606EquipmentPreventsFreeze` | 2.590 | 0 | 0 |
| `internal/server` | `BenchmarkOptR606SpawnNaturalMobDensityReject` | 960.3 | 0 | 0 |
| `internal/server` | `BenchmarkOptR606SpawnableMobChunkCount0Players` | 2.840 | 0 | 0 |
| `internal/server` | `BenchmarkOptR606SpawnableMobChunkCount1Player` | 5.428 | 0 | 0 |
| `internal/server` | `BenchmarkOptR606SpawnableMobChunkCount2Players` | 14196 | 0 | 0 |
| `internal/server` | `BenchmarkOptR606WithinMobSpawnDistance` | 3.530 | 0 | 0 |
| `internal/server` | `BenchmarkOptR607_DragonTakeoffTarget` | 230.0 | 0 | 0 |
| `internal/server` | `BenchmarkOptR607_FlyPathTypeAt` | 135.4 | 0 | 0 |
| `internal/server` | `BenchmarkOptR607_TickDolphinGuideMove` | 24.41 | 0 | 0 |
| `internal/server` | `BenchmarkOptR607_TickDragonBreathActive` | 385.6 | 1552 | 3 |
| `internal/server` | `BenchmarkOptR607_TickDragonBreathIdle` | 11.58 | 0 | 0 |
| `internal/server` | `BenchmarkOptR607_TickMobEnvironment` | 6.786 | 0 | 0 |
| `internal/server` | `BenchmarkOptR607_WalkNeighborDangerMalus` | 155.4 | 0 | 0 |
| `internal/server` | `BenchmarkOptR608ParseMobUUID` | 13.64 | 0 | 0 |
| `internal/server` | `BenchmarkOptR608ParseVanillaUUID` | 33.08 | 0 | 0 |
| `internal/server` | `BenchmarkOptR608PortalStateCheck` | 1.158 | 0 | 0 |
| `internal/server` | `BenchmarkOptR608SanitizeCleanPlayerRecord` | 225.2 | 16 | 1 |
| `internal/server` | `BenchmarkOptR608ShoulderMetadataPackets` | 16.58 | 16 | 2 |
| `internal/server` | `BenchmarkOptR608VanillaItemToNBTPlain` | 86.67 | 352 | 3 |
| `internal/server` | `BenchmarkOptR608VanillaPotionName` | 0.4267 | 0 | 0 |
| `internal/server` | `BenchmarkOptR608VanillaUUIDString` | 22.77 | 48 | 1 |
| `internal/server` | `BenchmarkOptR705_DragonFindPath` | 98.16 | 48 | 1 |
| `internal/server` | `BenchmarkOptR705_DragonFindPathInner` | 65.82 | 32 | 1 |
| `internal/server` | `BenchmarkOptR705_FishSchoolLeaderCleanup` | 10.67 | 0 | 0 |
| `internal/server` | `BenchmarkOptR705_FishSchoolTryJoin` | 1297 | 0 | 0 |
| `internal/server` | `BenchmarkOptR705_MobFlyingNodeClear` | 11.38 | 0 | 0 |
| `internal/server` | `BenchmarkOptR705_PhantomCircleTick` | 62.91 | 0 | 0 |
| `internal/server` | `BenchmarkOptR705_RavagerStateTickIdle` | 0.8235 | 0 | 0 |
| `internal/server` | `BenchmarkOptR705_TickMobEffectsActive` | 39.20 | 0 | 0 |
| `internal/server` | `BenchmarkOptR705_TickMobEffectsIdle` | 27.81 | 0 | 0 |
| `internal/server` | `BenchmarkOptR706_AllayFollowPath` | 44.68 | 0 | 0 |
| `internal/server` | `BenchmarkOptR706_AllayTickIdle` | 3.504 | 0 | 0 |
| `internal/server` | `BenchmarkOptR706_BeeFindFlower` | 13213 | 0 | 0 |
| `internal/server` | `BenchmarkOptR706_BeeFindHive` | 60175 | 0 | 0 |
| `internal/server` | `BenchmarkOptR706_BeePollinateCrops` | 1012 | 0 | 0 |
| `internal/server` | `BenchmarkOptR706_CopperGolemScanContainer` | 148633 | 0 | 0 |
| `internal/server` | `BenchmarkOptR706_CopperGolemWeatheringIdle` | 2.269 | 0 | 0 |
| `internal/server` | `BenchmarkOptR706_EvokerFangLayout` | 54.37 | 384 | 1 |
| `internal/server` | `BenchmarkOptR706_EvokerFangsIdle` | 9.170 | 0 | 0 |
| `internal/server` | `BenchmarkOptR706_LeashTickActivePlayer` | 686.0 | 0 | 0 |
| `internal/server` | `BenchmarkOptR706_LeashTickIdle` | 354.0 | 0 | 0 |
| `internal/server` | `BenchmarkOptR706_PatrolTargetPlayer` | 177.7 | 0 | 0 |
| `internal/server` | `BenchmarkOptR706_PatrolTickCooldown` | 11.01 | 0 | 0 |
| `internal/server` | `BenchmarkOptR706_TNTTickActive` | 1189 | 0 | 0 |
| `internal/server` | `BenchmarkOptR706_TNTTickIdle` | 9.148 | 0 | 0 |
| `internal/server` | `BenchmarkOptR707_DoorHalfAndLower` | 127.6 | 0 | 0 |
| `internal/server` | `BenchmarkOptR707_DripstoneSupport` | 105.2 | 0 | 0 |
| `internal/server` | `BenchmarkOptR707_OpenablesRefresh` | 772.2 | 0 | 0 |
| `internal/server` | `BenchmarkOptR707_OrientPlacement` | 45.47 | 0 | 0 |
| `internal/server` | `BenchmarkOptR707_ScaffoldingDistance` | 372.1 | 0 | 0 |
| `internal/server` | `BenchmarkOptR707_StairsShape` | 101.7 | 0 | 0 |
| `internal/server` | `BenchmarkOptR707_TargetBlock` | 264.9 | 0 | 0 |
| `internal/server` | `BenchmarkOptR707_TripwireLine` | 459.7 | 240 | 3 |
| `internal/server` | `BenchmarkOptR707_Vines` | 23.95 | 0 | 0 |
| `internal/server` | `BenchmarkOptR708_ExecuteCommand_Chain` | 505.8 | 960 | 4 |
| `internal/server` | `BenchmarkOptR708_ExpandFunctionMacroLine` | 126.6 | 48 | 1 |
| `internal/server` | `BenchmarkOptR708_FormatScoreboardEntityUUID` | 25.93 | 48 | 1 |
| `internal/server` | `BenchmarkOptR708_FormatStorageSNBT` | 392.9 | 360 | 5 |
| `internal/server` | `BenchmarkOptR708_NormalizeFunctionID` | 98.46 | 48 | 2 |
| `internal/server` | `BenchmarkOptR708_ParseFunctionFile` | 1793 | 8832 | 2 |
| `internal/server` | `BenchmarkOptR708_ParseStoragePath` | 7.967 | 0 | 0 |
| `internal/server` | `BenchmarkOptR708_ParseStorageSNBT` | 828.6 | 1016 | 16 |
| `internal/server` | `BenchmarkOptR708_StorageGetPath` | 53.57 | 0 | 0 |
| `internal/server` | `BenchmarkOptR708_StorageModifyPath_PrependInsert` | 158.6 | 312 | 6 |
| `internal/server` | `BenchmarkOptR709_ChatLastSeenApplyUpdateNoChecksum` | 240.4 | 1120 | 12 |
| `internal/server` | `BenchmarkOptR709_EncodeStatusJSON` | 233.9 | 576 | 1 |
| `internal/server` | `BenchmarkOptR709_EncodeStatusResponse` | 29.06 | 176 | 1 |
| `internal/server` | `BenchmarkOptR709_ExtractSignedCommandArguments` | 9.828 | 0 | 0 |
| `internal/server` | `BenchmarkOptR709_ForceLoadSnapshotEmpty` | 10.54 | 0 | 0 |
| `internal/server` | `BenchmarkOptR709_ParseDimensionName` | 1.674 | 0 | 0 |
| `internal/server` | `BenchmarkOptR709_RemoteIP` | 35.55 | 48 | 2 |
| `internal/server` | `BenchmarkOptR709_RenderMapLocked` | 315056 | 0 | 0 |
| `internal/server` | `BenchmarkOptR709_RingPercentiles` | 8753 | 0 | 0 |
| `internal/server` | `BenchmarkOptR709_StatusPlayerID` | 26.72 | 48 | 1 |
| `internal/server` | `BenchmarkOptR709_TimelineFloatAt` | 62.65 | 16 | 1 |
| `internal/server` | `BenchmarkOptR709_TimelineStringAt` | 54.78 | 0 | 0 |
| `internal/server` | `BenchmarkOptR710_FishingLootRoll` | 55.81 | 0 | 0 |
| `internal/server` | `BenchmarkOptR710_FishingRodHeld` | 17.15 | 0 | 0 |
| `internal/server` | `BenchmarkOptR710_LootTagMatch` | 48.62 | 24 | 1 |
| `internal/server` | `BenchmarkOptR710_ScoreboardCriteriaEmpty` | 9.558 | 0 | 0 |
| `internal/server` | `BenchmarkOptR710_ScoreboardCriteriaNormalize` | 59.80 | 32 | 1 |
| `internal/server` | `BenchmarkOptR710_ScoreboardCriteriaTick` | 400.3 | 464 | 6 |
| `internal/server` | `BenchmarkOptR710_StatsAwardAndMovement` | 94.67 | 24 | 1 |
| `internal/server` | `BenchmarkOptR710_StatsRegistryID` | 49.97 | 0 | 0 |
| `internal/server` | `BenchmarkOptR710_StructureSpawnChecks` | 872.2 | 0 | 0 |
| `internal/server` | `BenchmarkOptR710_TeamsLookupAndColor` | 44.42 | 0 | 0 |
| `internal/server` | `BenchmarkOptR710_VaultState` | 3.107 | 0 | 0 |
| `internal/server` | `BenchmarkOptR710_VaultTickIdle` | 16.35 | 0 | 0 |
| `internal/server` | `BenchmarkOptR803_BreezeCanLongJump` | 203.5 | 0 | 0 |
| `internal/server` | `BenchmarkOptR803_CreeperTarget` | 2.062 | 0 | 0 |
| `internal/server` | `BenchmarkOptR803_DragonOrbitStep` | 16.13 | 0 | 0 |
| `internal/server` | `BenchmarkOptR803_EndermanCanSurvive` | 4.629 | 0 | 0 |
| `internal/server` | `BenchmarkOptR803_EndermanLeaveBlockSkip` | 1.859 | 0 | 0 |
| `internal/server` | `BenchmarkOptR803_FrogIdleTick` | 9638 | 6014 | 23 |
| `internal/server` | `BenchmarkOptR803_ResetAIContext` | 30.87 | 0 | 0 |
| `internal/server` | `BenchmarkOptR803_SkeletonTarget` | 1.855 | 0 | 0 |
| `internal/server` | `BenchmarkOptR803_SpiderTargetDay` | 1.664 | 0 | 0 |
| `internal/server` | `BenchmarkOptR803_WardenIdleSniffFinish` | 11.93 | 0 | 0 |
| `internal/server` | `BenchmarkOptR803_ZombieEggBreakNoEgg` | 132.3 | 0 | 0 |
| `internal/server` | `BenchmarkOptR804_CandleCakeLitOf` | 3.770 | 0 | 0 |
| `internal/server` | `BenchmarkOptR804_ComposterStateOps` | 13.02 | 0 | 0 |
| `internal/server` | `BenchmarkOptR804_CopperOxidationTarget` | 28551 | 0 | 0 |
| `internal/server` | `BenchmarkOptR804_CoralPredicates` | 2.010 | 0 | 0 |
| `internal/server` | `BenchmarkOptR804_MossBoneMeal` | 2548162 | 18429704 | 91 |
| `internal/server` | `BenchmarkOptR804_RailDesiredShape` | 263.7 | 0 | 0 |
| `internal/server` | `BenchmarkOptR804_RailStatePredicates` | 1.208 | 0 | 0 |
| `internal/server` | `BenchmarkOptR804_RedstoneF42Bell` | 3.469 | 0 | 0 |
| `internal/server` | `BenchmarkOptR804_SpawnerPredicates` | 10.46 | 0 | 0 |
| `internal/server` | `BenchmarkOptR804_SpecialSupportAround` | 379.7 | 0 | 0 |
| `internal/server` | `BenchmarkOptR805_AxolotlBucketEntityData` | 49.61 | 64 | 3 |
| `internal/server` | `BenchmarkOptR805_BroadcastPlayerRemove` | 9.572 | 0 | 0 |
| `internal/server` | `BenchmarkOptR805_ChoosePaintingVariant` | 7816 | 0 | 0 |
| `internal/server` | `BenchmarkOptR805_EncodeEquipmentPacket` | 116.3 | 160 | 2 |
| `internal/server` | `BenchmarkOptR805_EquipmentAttributeModifiers` | 139.0 | 512 | 1 |
| `internal/server` | `BenchmarkOptR805_FoodConsumeProfile` | 6.612 | 0 | 0 |
| `internal/server` | `BenchmarkOptR805_PaintingSupportState` | 0.2437 | 0 | 0 |
| `internal/server` | `BenchmarkOptR805_PaintingVariantDimensions` | 2.761 | 0 | 0 |
| `internal/server` | `BenchmarkOptR805_PotionDistanceSqToBox` | 1.648 | 0 | 0 |
| `internal/server` | `BenchmarkOptR805_PowderSnowCauldronLevel` | 2.326 | 0 | 0 |
| `internal/server` | `BenchmarkOptR805_TickPotionClouds` | 19.19 | 0 | 0 |
| `internal/server` | `BenchmarkOptR805_TickSleepNight` | 13.67 | 0 | 0 |
| `internal/server` | `BenchmarkOptR805_UpdateEatingIdle` | 9.152 | 0 | 0 |
| `internal/server` | `BenchmarkOptR805_ValidBedSpawn` | 79.84 | 0 | 0 |
| `internal/server` | `BenchmarkOptR806_AllayJukeboxPlayingNear` | 1200 | 0 | 0 |
| `internal/server` | `BenchmarkOptR806_DisplayMetadataPacket` | 83.98 | 160 | 1 |
| `internal/server` | `BenchmarkOptR806_DriedGhastStateLookup` | 2.897 | 0 | 0 |
| `internal/server` | `BenchmarkOptR806_EndermanHoldableAndCarry` | 12.72 | 0 | 0 |
| `internal/server` | `BenchmarkOptR806_IsSpearStack` | 14.66 | 0 | 0 |
| `internal/server` | `BenchmarkOptR806_MobEquipmentPacketAndCanPickUp` | 79.19 | 152 | 2 |
| `internal/server` | `BenchmarkOptR806_MobVariantsWoolAndDyeMix` | 0.9621 | 0 | 0 |
| `internal/server` | `BenchmarkOptR806_SilverfishCanHide` | 103967 | 0 | 0 |
| `internal/server` | `BenchmarkOptR806_SpearTargetInCone` | 0.1154 | 0 | 0 |
| `internal/server` | `BenchmarkOptR806_TickDriedGhastsIdle` | 9.134 | 0 | 0 |
| `internal/server` | `BenchmarkOptR806_TickEyeOfEnders` | 58.73 | 0 | 0 |
| `internal/server` | `BenchmarkOptR806_WanderingTraderFindByHexUUID` | 84.28 | 0 | 0 |
| `internal/server` | `BenchmarkOptR807_AnvilFilterName` | 3.520 | 0 | 0 |
| `internal/server` | `BenchmarkOptR807_AnvilMergeEnchantments` | 78.73 | 160 | 2 |
| `internal/server` | `BenchmarkOptR807_DyeColorOf` | 13.77 | 0 | 0 |
| `internal/server` | `BenchmarkOptR807_EnchantingResults` | 181.5 | 24 | 1 |
| `internal/server` | `BenchmarkOptR807_GenerateVillagerOffers` | 1317 | 3080 | 2 |
| `internal/server` | `BenchmarkOptR807_GenerateWanderingTraderOffers` | 688.8 | 2688 | 1 |
| `internal/server` | `BenchmarkOptR807_GrindstoneMergeItems` | 23.42 | 8 | 1 |
| `internal/server` | `BenchmarkOptR807_ParseDatapackRecipeJSON` | 3545 | 2184 | 33 |
| `internal/server` | `BenchmarkOptR807_SignStripFormatting` | 45.29 | 48 | 1 |
| `internal/server` | `BenchmarkOptR807_SpecialCrafting_ArmorDye` | 158.0 | 84 | 3 |
| `internal/server` | `BenchmarkOptR807_SpecialCrafting_FireworkStar` | 302.7 | 96 | 3 |
| `internal/server` | `BenchmarkOptR807_SpecialCrafting_Miss` | 188.3 | 0 | 0 |
| `internal/server` | `BenchmarkOptR808_CommandArguments` | 5.726 | 0 | 0 |
| `internal/server` | `BenchmarkOptR808_CommandEditDistance` | 118.6 | 0 | 0 |
| `internal/server` | `BenchmarkOptR808_HasPrefixFoldASCII` | 2251 | 0 | 0 |
| `internal/server` | `BenchmarkOptR808_ParseBlockStateProps` | 185.8 | 336 | 2 |
| `internal/server` | `BenchmarkOptR808_ParseSelectorFloatRange` | 55.38 | 0 | 0 |
| `internal/server` | `BenchmarkOptR808_SplitFillArgs` | 162.8 | 160 | 1 |
| `internal/server` | `BenchmarkOptR808_SplitSummonFields` | 160.4 | 80 | 1 |
| `internal/server` | `BenchmarkOptR808_UUIDHexRoundTrip` | 29.51 | 16 | 1 |
| `internal/server` | `BenchmarkOptR809_AdvancementPacket` | 16697 | 14592 | 289 |
| `internal/server` | `BenchmarkOptR809_AdvancementTriggers` | 8372 | 4368 | 72 |
| `internal/server` | `BenchmarkOptR809_DataFormatAndLookup` | 2656 | 3128 | 21 |
| `internal/server` | `BenchmarkOptR809_MacroWithStorage` | 607.0 | 422 | 8 |
| `internal/server` | `BenchmarkOptR809_NestedSNBT` | 1484 | 1400 | 20 |
| `internal/server` | `BenchmarkOptR810_BossBarSync` | 153.1 | 112 | 1 |
| `internal/server` | `BenchmarkOptR810_ChatKeyVerify` | 18585 | 1376 | 9 |
| `internal/server` | `BenchmarkOptR810_IdleAdvanceNoop` | 13.28 | 0 | 0 |
| `internal/server` | `BenchmarkOptR810_PrometheusRender` | 2047 | 5712 | 4 |
| `internal/server` | `BenchmarkOptR810_QueryBasicStat` | 97.50 | 64 | 1 |
| `internal/server` | `BenchmarkOptR810_QueryHandshakeAndVerify` | 1119 | 1632 | 24 |
| `internal/server` | `BenchmarkOptR810_RCONReadWrite` | 104.0 | 564 | 4 |
| `internal/server` | `BenchmarkOptR810_RateLimitAllow` | 31.27 | 32 | 1 |
| `internal/server` | `BenchmarkOptR810_RateLimitRemoteIPKey` | 38.79 | 11 | 0 |
| `internal/server` | `BenchmarkOptR810_SnapshotList` | 27687 | 11193 | 90 |
| `internal/server` | `BenchmarkOptR810_WindowValidate` | 90.81 | 0 | 0 |
| `internal/server` | `BenchmarkOptR810_WorldBorderTickDamage` | 8.670 | 0 | 0 |
| `internal/server` | `BenchmarkOptR902_DrainLightResendBatchIntoEmpty` | 1.443 | 0 | 0 |
| `internal/server` | `BenchmarkOptR902_EnqueueAndDrainLightResend` | 655.7 | 0 | 0 |
| `internal/server` | `BenchmarkOptR902_FlushMobTrailingPacketsIdle` | 3.094 | 0 | 0 |
| `internal/server` | `BenchmarkOptR902_ForgetRareScanEmpty` | 19.59 | 0 | 0 |
| `internal/server` | `BenchmarkOptR902_PendingLightResendCount` | 0.1988 | 0 | 0 |
| `internal/server` | `BenchmarkOptR902_ScoreboardDisplayFromJSONPlain` | 2.278 | 0 | 0 |
| `internal/server` | `BenchmarkOptR902_ScoreboardDisplayJSON` | 24.64 | 24 | 1 |
| `internal/server` | `BenchmarkOptR902_TickDeferredLightIdle` | 3.339 | 0 | 0 |
| `internal/server` | `BenchmarkOptR902_VanillaCriterionCompleted` | 8.028 | 0 | 0 |
| `internal/server` | `BenchmarkOptR902_VanillaPlayerFilePath` | 33.27 | 64 | 1 |
| `internal/server` | `BenchmarkOptR903_IllusionerIdleAndMemory` | 0.4233 | 0 | 0 |
| `internal/server` | `BenchmarkOptR903_SelectAITargetPlayerIdle` | 1.244 | 0 | 0 |
| `internal/server` | `BenchmarkOptR903_SlimeAssetCache` | 0.6268 | 0 | 0 |
| `internal/server` | `BenchmarkOptR903_TargetPriorityLookup` | 0.4137 | 0 | 0 |
| `internal/server` | `BenchmarkOptR903_TickGoalSelector` | 26.49 | 0 | 0 |
| `internal/server` | `BenchmarkOptR903_WitchSplashPotionCache` | 1.309 | 0 | 0 |
| `internal/server` | `BenchmarkOptR904_DragonDeathTick` | 75.47 | 72 | 2 |
| `internal/server` | `BenchmarkOptR904_JohnnyPreyLocked` | 458.4 | 0 | 0 |
| `internal/server` | `BenchmarkOptR904_MobInteractIsItem` | 8.001 | 0 | 0 |
| `internal/server` | `BenchmarkOptR904_NearestRaiderPrey` | 884.0 | 0 | 0 |
| `internal/server` | `BenchmarkOptR904_PlayerWearsGoldArmor` | 54.61 | 0 | 0 |
| `internal/server` | `BenchmarkOptR904_TickPlayerCombatIdle` | 2.074 | 0 | 0 |
| `internal/server` | `BenchmarkOptR904_TickShulkerBulletsIdle` | 9.131 | 0 | 0 |
| `internal/server` | `BenchmarkOptR904_WardenSonicBoomDamageTypeID` | 1.648 | 0 | 0 |
| `internal/server` | `BenchmarkOptR905_CactusAge` | 1.870 | 0 | 0 |
| `internal/server` | `BenchmarkOptR905_ChorusIsState` | 2.953 | 0 | 0 |
| `internal/server` | `BenchmarkOptR905_CopperScrapeName` | 60.23 | 56 | 2 |
| `internal/server` | `BenchmarkOptR905_GlowLichenStateForFace` | 6.018 | 0 | 0 |
| `internal/server` | `BenchmarkOptR905_KelpAge` | 2.499 | 0 | 0 |
| `internal/server` | `BenchmarkOptR905_LeafStateFlags` | 2.991 | 0 | 0 |
| `internal/server` | `BenchmarkOptR905_MegaMushroomSpecFor` | 16.60 | 0 | 0 |
| `internal/server` | `BenchmarkOptR905_MegaTreeBlocks` | 2185 | 16320 | 8 |
| `internal/server` | `BenchmarkOptR905_MergeFarmSimBoxes` | 29.86 | 0 | 0 |
| `internal/server` | `BenchmarkOptR905_MovingPistonBlockState` | 12.42 | 0 | 0 |
| `internal/server` | `BenchmarkOptR905_SaplingTreeSpecFor` | 753.4 | 0 | 0 |
| `internal/server` | `BenchmarkOptR905_SugarCaneState` | 3.441 | 0 | 0 |
| `internal/server` | `BenchmarkOptR905_TurtleEggStateInfo` | 8.077 | 0 | 0 |
| `internal/server` | `BenchmarkOptR906_BrushDustedOf` | 7.595 | 0 | 0 |
| `internal/server` | `BenchmarkOptR906_EncodeShelfBlockEntityData` | 45.11 | 144 | 1 |
| `internal/server` | `BenchmarkOptR906_HeadBlockLookup` | 12.17 | 0 | 0 |
| `internal/server` | `BenchmarkOptR906_IsNoteBlockState` | 1.975 | 0 | 0 |
| `internal/server` | `BenchmarkOptR906_IsOperatorBlockEntityType` | 4.165 | 0 | 0 |
| `internal/server` | `BenchmarkOptR906_NoteBlockInstrument` | 4.284 | 0 | 0 |
| `internal/server` | `BenchmarkOptR906_OpenableSoundGroupOf` | 4.177 | 0 | 0 |
| `internal/server` | `BenchmarkOptR906_ShelfStateOf` | 4.504 | 0 | 0 |
| `internal/server` | `BenchmarkOptR906_TickOminousItemSpawnersEmpty` | 20.82 | 0 | 0 |
| `internal/server` | `BenchmarkOptR907_IsValidDatapackID` | 18.80 | 0 | 0 |
| `internal/server` | `BenchmarkOptR907_ParseCommandPositionLocal` | 85.66 | 0 | 0 |
| `internal/server` | `BenchmarkOptR907_ParseCommandPositionRelative` | 57.38 | 0 | 0 |
| `internal/server` | `BenchmarkOptR907_ParseDataNumericValue` | 22.74 | 0 | 0 |
| `internal/server` | `BenchmarkOptR907_ParsePackMeta` | 2119 | 1176 | 40 |
| `internal/server` | `BenchmarkOptR907_ParseSimpleSNBT` | 369.2 | 336 | 2 |
| `internal/server` | `BenchmarkOptR907_SpecialBookDisplays` | 3391 | 16144 | 118 |
| `internal/server` | `BenchmarkOptR907_SplitCommandTokens` | 299.8 | 1120 | 5 |
| `internal/server` | `BenchmarkOptR907_SplitCommandTokensQuoted` | 233.9 | 296 | 6 |
| `internal/server` | `BenchmarkOptR907_SplitDatapackResourcePath` | 22.36 | 0 | 0 |
| `internal/server` | `BenchmarkOptR908_CommandItemLabel` | 13.61 | 0 | 0 |
| `internal/server` | `BenchmarkOptR908_ItemReplaceEntitySlot` | 13.45 | 0 | 0 |
| `internal/server` | `BenchmarkOptR908_NormalizeBossBarID` | 26.65 | 13 | 0 |
| `internal/server` | `BenchmarkOptR908_NormalizeStopwatchID` | 36.65 | 13 | 0 |
| `internal/server` | `BenchmarkOptR908_ParseAttributeCommandName` | 17.77 | 5 | 0 |
| `internal/server` | `BenchmarkOptR908_ParseAttributeModifierID` | 52.57 | 48 | 1 |
| `internal/server` | `BenchmarkOptR908_ParseBossBarColorOverlay` | 19.92 | 4 | 0 |
| `internal/server` | `BenchmarkOptR908_ParseRandomRange` | 23.19 | 0 | 0 |
| `internal/server` | `BenchmarkOptR908_ParseWaypointHexColor` | 8.499 | 0 | 0 |
| `internal/server` | `BenchmarkOptR908_SpreadPlayersFarEnough` | 19.01 | 0 | 0 |
| `internal/server` | `BenchmarkOptR909_CommandTagMatches` | 11.53 | 0 | 0 |
| `internal/server` | `BenchmarkOptR909_DialogInlineNBT` | 33.56 | 112 | 1 |
| `internal/server` | `BenchmarkOptR909_DialogTemplateSingle` | 491.3 | 2512 | 7 |
| `internal/server` | `BenchmarkOptR909_FXBlockSoundGroupCached` | 21.53 | 0 | 0 |
| `internal/server` | `BenchmarkOptR909_FXContainerSoundName` | 7.355 | 0 | 0 |
| `internal/server` | `BenchmarkOptR909_FramePackets` | 91.30 | 168 | 5 |
| `internal/server` | `BenchmarkOptR909_ParticleRegistryLookup` | 4.920 | 0 | 0 |
| `internal/server` | `BenchmarkOptR909_PlaySoundLevelsAndResolve` | 55.77 | 0 | 0 |
| `internal/server` | `BenchmarkOptR909_ScoreboardDisplayComponent` | 14.58 | 16 | 1 |
| `internal/server` | `BenchmarkOptR909_StoredRecipeOverrides` | 235.2 | 384 | 4 |
| `internal/server` | `BenchmarkOptR910_CodeOfConductSelect` | 70.73 | 0 | 0 |
| `internal/server` | `BenchmarkOptR910_FormatUUIDDashed` | 26.15 | 48 | 1 |
| `internal/server` | `BenchmarkOptR910_MSMPDecodeBoolParam` | 126.5 | 32 | 2 |
| `internal/server` | `BenchmarkOptR910_MSMPOpenRPCSchema` | 0.7110 | 0 | 0 |
| `internal/server` | `BenchmarkOptR910_NormalizeIP` | 69.10 | 48 | 2 |
| `internal/server` | `BenchmarkOptR910_ParseUndashedUUID` | 22.75 | 0 | 0 |
| `internal/server` | `BenchmarkOptR910_ResourcePackDisconnectCached` | 1.365 | 0 | 0 |
| `internal/server` | `BenchmarkOptR910_ValidateStrictJSON` | 1178 | 1056 | 38 |
| `internal/server` | `BenchmarkPassiveMobAITick` | 174020 | 179 | 0 |
| `internal/server` | `BenchmarkPlayerDamageMitigation` | 194.7 | 0 | 0 |
| `internal/server` | `BenchmarkPlayerEquipmentSnapshot` | 252.2 | 0 | 0 |
| `internal/server` | `BenchmarkR1405BlockStateAge` | 2.061 | 0 | 0 |
| `internal/server` | `BenchmarkR1405BlockStateWithProps` | 65.19 | 0 | 0 |
| `internal/server` | `BenchmarkR1405BlockStateWithPropsParallel` | 42.02 | 0 | 0 |
| `internal/server` | `BenchmarkR1405ContainsItem` | 2.610 | 0 | 0 |
| `internal/server` | `BenchmarkR1405ElytraFallFlyingStep` | 58.67 | 0 | 0 |
| `internal/server` | `BenchmarkR1405RegionReconcileUnchanged` | 381.3 | 0 | 0 |
| `internal/server` | `BenchmarkR1405TickRegionsEmpty` | 30.87 | 0 | 0 |
| `internal/server` | `BenchmarkR1406AppendEntityPositionSyncPooled` | 5.110 | 0 | 0 |
| `internal/server` | `BenchmarkR1406EntityBucketKey` | 0.9256 | 0 | 0 |
| `internal/server` | `BenchmarkR1406EquipmentAttributeModifiersStack` | 16.65 | 0 | 0 |
| `internal/server` | `BenchmarkR1406TickArrowsEmpty` | 11.38 | 0 | 0 |
| `internal/server` | `BenchmarkR1406TickFallingBlocksEmpty` | 15.34 | 0 | 0 |
| `internal/server` | `BenchmarkR1406TickItemsEmpty` | 23.68 | 0 | 0 |
| `internal/server` | `BenchmarkR1406TickVehiclesEmpty` | 9.303 | 0 | 0 |
| `internal/server` | `BenchmarkR1406TickXPOrbsEmpty` | 17.02 | 0 | 0 |
| `internal/server` | `BenchmarkR1407AIWorkerCount` | 0.6433 | 0 | 0 |
| `internal/server` | `BenchmarkR1407HoglinRepellentAt` | 31.88 | 0 | 0 |
| `internal/server` | `BenchmarkR1407MobPathBodyPassable` | 4.302 | 0 | 0 |
| `internal/server` | `BenchmarkR1407TickMobEffectsEmpty` | 27.77 | 0 | 0 |
| `internal/server` | `BenchmarkR1408RedstoneStateTransitions` | 26.25 | 0 | 0 |
| `internal/server` | `BenchmarkR1408RepeaterDelay` | 5.355 | 0 | 0 |
| `internal/server` | `BenchmarkR1408StripPrivilegedCreativeComponents` | 1.442 | 0 | 0 |
| `internal/server` | `BenchmarkR1408StrippedLogBlockName` | 5.388 | 0 | 0 |
| `internal/server` | `BenchmarkR1408TripwireDisarm` | 1.906 | 0 | 0 |
| `internal/server` | `BenchmarkR1408WallVariantItem` | 22.96 | 20 | 0 |
| `internal/server` | `BenchmarkR1409BrewingTargetPool` | 35.53 | 0 | 0 |
| `internal/server` | `BenchmarkR1409CraftGridWithWorking` | 142.3 | 1152 | 1 |
| `internal/server` | `BenchmarkR1409FurnaceStateWithLit` | 14.69 | 0 | 0 |
| `internal/server` | `BenchmarkR1409FurnaceTargetPool` | 32.76 | 0 | 0 |
| `internal/server` | `BenchmarkR1409HopperProtectedBucket` | 4.967 | 0 | 0 |
| `internal/server` | `BenchmarkR1409HopperTargetPool` | 43.48 | 0 | 0 |
| `internal/server` | `BenchmarkR1410AdvancementEmptyConditions` | 10.94 | 0 | 0 |
| `internal/server` | `BenchmarkR1410DefaultVanillaTimelines` | 179.1 | 464 | 2 |
| `internal/server` | `BenchmarkR1410MSMPBatchDispatch` | 4544 | 2402 | 41 |
| `internal/server` | `BenchmarkR1410NextTopLevelMulti` | 175.3 | 0 | 0 |
| `internal/server` | `BenchmarkR1410ParseSimpleSNBT` | 220.0 | 336 | 2 |
| `internal/server` | `BenchmarkR1410SplitTopLevelSingle` | 11.52 | 16 | 1 |
| `internal/server` | `BenchmarkR1505AppendJSONNBT` | 204.9 | 160 | 3 |
| `internal/server` | `BenchmarkR1505AppendTellrawValue` | 236.5 | 128 | 2 |
| `internal/server` | `BenchmarkR1505BlockHardness` | 0.7577 | 0 | 0 |
| `internal/server` | `BenchmarkR1505BlockTagContains` | 5.933 | 0 | 0 |
| `internal/server` | `BenchmarkR1505CompostChance` | 0.6325 | 0 | 0 |
| `internal/server` | `BenchmarkR1505EnchantmentCompatible` | 1.041 | 0 | 0 |
| `internal/server` | `BenchmarkR1505EnchantmentSupported` | 0.8234 | 0 | 0 |
| `internal/server` | `BenchmarkR1505ItemInTag` | 4.765 | 0 | 0 |
| `internal/server` | `BenchmarkR1505PotionColor` | 0.4121 | 0 | 0 |
| `internal/server` | `BenchmarkR1505RecipeMaxCrafts` | 226.3 | 0 | 0 |
| `internal/server` | `BenchmarkR1507DatapackTagContains` | 29.84 | 0 | 0 |
| `internal/server` | `BenchmarkR1507EncodeMerchantOffers` | 424.0 | 512 | 2 |
| `internal/server` | `BenchmarkR1507EncodeSlotBacking` | 1912 | 2712 | 3 |
| `internal/server` | `BenchmarkR1507LootTableRoll` | 317.6 | 848 | 3 |
| `internal/server` | `BenchmarkR1507MapYawDirection` | 1.451 | 0 | 0 |
| `internal/server` | `BenchmarkR1508CombatItemIDLookup` | 0.1788 | 0 | 0 |
| `internal/server` | `BenchmarkR1508EnvAttrLookup` | 91.80 | 0 | 0 |
| `internal/server` | `BenchmarkR1508EnvFloatModifier` | 5.831 | 0 | 0 |
| `internal/server` | `BenchmarkR1508FishingOpenWaterState` | 4.141 | 0 | 0 |
| `internal/server` | `BenchmarkR1508FishingTreasureCandidates` | 8.106 | 0 | 0 |
| `internal/server` | `BenchmarkR1508MobBodyEquipmentAllowed` | 4.597 | 0 | 0 |
| `internal/server` | `BenchmarkR1508MobInteractRange` | 1.655 | 0 | 0 |
| `internal/server` | `BenchmarkR1508PrecipCauldronState` | 10.43 | 0 | 0 |
| `internal/server` | `BenchmarkR1509DisplayRecordUnmarshalJSON` | 4014 | 1345 | 21 |
| `internal/server` | `BenchmarkR1509FormatStorageSNBT` | 328.6 | 248 | 5 |
| `internal/server` | `BenchmarkR1509FormatUUIDHex` | 12.40 | 0 | 0 |
| `internal/server` | `BenchmarkR1509NoteInstrumentID` | 1.217 | 0 | 0 |
| `internal/server` | `BenchmarkR1509NoteInstrumentIDFromName` | 5.357 | 0 | 0 |
| `internal/server` | `BenchmarkR1509ParseStoragePathCached` | 7.627 | 0 | 0 |
| `internal/server` | `BenchmarkR1509PlayerJSONEncodePooled` | 1674 | 624 | 3 |
| `internal/server` | `BenchmarkR1509ScoreboardDisplayFromJSON` | 21.19 | 0 | 0 |
| `internal/server` | `BenchmarkR1509ScoreboardDisplayJSON` | 25.03 | 24 | 1 |
| `internal/server` | `BenchmarkR1510CommandByName` | 4.314 | 0 | 0 |
| `internal/server` | `BenchmarkR1510CommandDataFull` | 62.52 | 128 | 1 |
| `internal/server` | `BenchmarkR1510DragonNearbyPlayersEmpty` | 1.029 | 0 | 0 |
| `internal/server` | `BenchmarkR1510FormatArmorStandPose` | 245.0 | 128 | 1 |
| `internal/server` | `BenchmarkR1510FormatMobEquipmentEmpty` | 15.83 | 0 | 0 |
| `internal/server` | `BenchmarkR1510LookupMobKind` | 4.737 | 0 | 0 |
| `internal/server` | `BenchmarkR1510NormalizeFunctionID` | 12.34 | 0 | 0 |
| `internal/server` | `BenchmarkR1510ParseFunctionFile` | 107.5 | 208 | 2 |
| `internal/server` | `BenchmarkR1510RawCommandArgument` | 9.112 | 0 | 0 |
| `internal/server` | `BenchmarkR1510SplitSummonFields` | 122.2 | 80 | 1 |
| `internal/server` | `BenchmarkR1605ChatLastSeenApplyUpdateEmpty` | 44.22 | 0 | 0 |
| `internal/server` | `BenchmarkR1605EncodeDecodeShoulderParrotRecord` | 172.1 | 1136 | 3 |
| `internal/server` | `BenchmarkR1605ExperienceLevel` | 7.760 | 0 | 0 |
| `internal/server` | `BenchmarkR1605ExtractSignedCommandArg` | 11.30 | 0 | 0 |
| `internal/server` | `BenchmarkR1605ValidUsername` | 2.940 | 0 | 0 |
| `internal/server` | `BenchmarkR1606AttributeValueDefault` | 1.237 | 0 | 0 |
| `internal/server` | `BenchmarkR1606AttributeValueWithModifiers` | 21.64 | 0 | 0 |
| `internal/server` | `BenchmarkR1606BuildEffectParticleColors` | 33.07 | 16 | 1 |
| `internal/server` | `BenchmarkR1606EnvironmentInBox` | 58.85 | 0 | 0 |
| `internal/server` | `BenchmarkR1606GameRuleGetBool` | 5.998 | 0 | 0 |
| `internal/server` | `BenchmarkR1606GameRuleGetInt` | 8.387 | 0 | 0 |
| `internal/server` | `BenchmarkR1606GameRuleRaw` | 1294 | 2776 | 4 |
| `internal/server` | `BenchmarkR1606TickEffectsEmpty` | 26.33 | 0 | 0 |
| `internal/server` | `BenchmarkR1607BlockOwnSignal` | 6.020 | 0 | 0 |
| `internal/server` | `BenchmarkR1607CauldronLevelLookup` | 2.539 | 0 | 0 |
| `internal/server` | `BenchmarkR1607ConductorState` | 1.694 | 0 | 0 |
| `internal/server` | `BenchmarkR1607DoorAndTrapdoorLookup` | 7.217 | 0 | 0 |
| `internal/server` | `BenchmarkR1607FireIsFuel` | 1.478 | 0 | 0 |
| `internal/server` | `BenchmarkR1607GoatHornSoundID` | 2.679 | 0 | 0 |
| `internal/server` | `BenchmarkR1607IsDiodeState` | 1.697 | 0 | 0 |
| `internal/server` | `BenchmarkR1607UseItemTableLookup` | 0.4872 | 0 | 0 |
| `internal/server` | `BenchmarkR1608AnvilMergeEnchantments` | 58.88 | 144 | 2 |
| `internal/server` | `BenchmarkR1608EnchantLevelEmpty` | 0.3153 | 0 | 0 |
| `internal/server` | `BenchmarkR1608EnchantingResults` | 232.9 | 0 | 0 |
| `internal/server` | `BenchmarkR1608GrindstoneMergeEnchantments` | 43.99 | 144 | 2 |
| `internal/server` | `BenchmarkR1608GrindstoneRemoveNonCurses` | 10.09 | 0 | 0 |
| `internal/server` | `BenchmarkR1608MeleeEnchantDamageUnenchanted` | 1.339 | 0 | 0 |
| `internal/server` | `BenchmarkR1608QuickMoveArea` | 98.39 | 0 | 0 |
| `internal/server` | `BenchmarkR1609CreakingHeartStateLookup` | 7.644 | 0 | 0 |
| `internal/server` | `BenchmarkR1609DisplayMetadataPacket` | 105.4 | 192 | 1 |
| `internal/server` | `BenchmarkR1609LeashTickEmpty` | 12.22 | 0 | 0 |
| `internal/server` | `BenchmarkR1609PredicateJSONNumber` | 10.00 | 0 | 0 |
| `internal/server` | `BenchmarkR1609PredicateWeatherCheck` | 766.3 | 536 | 10 |
| `internal/server` | `BenchmarkR1609TrialSpawnerStateLookup` | 4.504 | 0 | 0 |
| `internal/server` | `BenchmarkR1609VanillaPlayerDatItemRoundtrip` | 452.2 | 1040 | 8 |
| `internal/server` | `BenchmarkR1610CommandArgumentRemainder` | 19.13 | 0 | 0 |
| `internal/server` | `BenchmarkR1610CommandBlockStateMatchesSpec` | 60.08 | 0 | 0 |
| `internal/server` | `BenchmarkR1610CommandTeamMatches` | 3.925 | 0 | 0 |
| `internal/server` | `BenchmarkR1610ParseBlockStateSpecBare` | 32.60 | 0 | 0 |
| `internal/server` | `BenchmarkR1610ParseBlockStateSpecProps` | 417.7 | 360 | 3 |
| `internal/server` | `BenchmarkR1610ParseCommandBlockFilter` | 148.3 | 336 | 2 |
| `internal/server` | `BenchmarkR1610ParseCommandScoresFilter` | 203.0 | 400 | 3 |
| `internal/server` | `BenchmarkR1610ParseDatapackRecipeJSON` | 1715 | 1008 | 16 |
| `internal/server` | `BenchmarkR1610ParseRecipeIngredientSingle` | 132.2 | 20 | 2 |
| `internal/server` | `BenchmarkR1610ScoreboardRangeContains` | 21.16 | 0 | 0 |
| `internal/server` | `BenchmarkR1610TeamOptionParsers` | 52.73 | 40 | 2 |
| `internal/server` | `BenchmarkR1610ValidateCommandPassengersList` | 573.3 | 752 | 6 |
| `internal/server` | `BenchmarkR1704BubbleColumnRanges` | 2.885 | 0 | 0 |
| `internal/server` | `BenchmarkR1704OpenableTableLookup` | 7.258 | 0 | 0 |
| `internal/server` | `BenchmarkR1704PlateTableLookup` | 0.1480 | 0 | 0 |
| `internal/server` | `BenchmarkR1704RailTableLookup` | 7.296 | 0 | 0 |
| `internal/server` | `BenchmarkR1704TargetBoxEntry` | 5.050 | 0 | 0 |
| `internal/server` | `BenchmarkR1704TntStateCheck` | 5.482 | 0 | 0 |
| `internal/server` | `BenchmarkR1704TripwireDirLookup` | 1.651 | 0 | 0 |
| `internal/server` | `BenchmarkR1705CampfireStateOps` | 11.30 | 0 | 0 |
| `internal/server` | `BenchmarkR1705CopperStateOps` | 8.743 | 0 | 0 |
| `internal/server` | `BenchmarkR1705DripstoneSturdyTopFace` | 104.7 | 0 | 0 |
| `internal/server` | `BenchmarkR1705LightningRodLookup` | 38473 | 301049 | 0 |
| `internal/server` | `BenchmarkR1705SupportDropLookups` | 2769 | 0 | 0 |
| `internal/server` | `BenchmarkR1705TreeHelpers` | 683.2 | 0 | 0 |
| `internal/server` | `BenchmarkR1705TreeSmallBlocksStack` | 95.64 | 0 | 0 |
| `internal/server` | `BenchmarkR1705VineStateMask` | 2.163 | 0 | 0 |
| `internal/server` | `BenchmarkR1705WeatherSkyBlockBits` | 0.1796 | 0 | 0 |
| `internal/server` | `BenchmarkR1706BiomeVariantLookup` | 1.646 | 0 | 0 |
| `internal/server` | `BenchmarkR1706MobCanBreatheUnderwater` | 1.822 | 0 | 0 |
| `internal/server` | `BenchmarkR1706MobFireFlags` | 0.6178 | 0 | 0 |
| `internal/server` | `BenchmarkR1706MobPathStateMalus` | 2.138 | 0 | 0 |
| `internal/server` | `BenchmarkR1706RaidNearbyPlayers` | 0.7074 | 0 | 0 |
| `internal/server` | `BenchmarkR1706SpawnDueCategories` | 5.062 | 0 | 0 |
| `internal/server` | `BenchmarkR1706StructureSiteAllowsCategory` | 1.234 | 0 | 0 |
| `internal/server` | `BenchmarkR1706WalkPathTypeFromState` | 1.820 | 0 | 0 |
| `internal/server` | `BenchmarkR1707DragonBreathParticlePacket` | 14.92 | 24 | 1 |
| `internal/server` | `BenchmarkR1707DragonBreathTick` | 179.0 | 1536 | 2 |
| `internal/server` | `BenchmarkR1707DragonCrystalBeamBroadcasts` | 138.5 | 160 | 10 |
| `internal/server` | `BenchmarkR1707DragonCrystalBeamTargetsNear` | 14.50 | 0 | 0 |
| `internal/server` | `BenchmarkR1707EvokerFangTick` | 38.56 | 0 | 0 |
| `internal/server` | `BenchmarkR1707PotionCloudsTick` | 15.05 | 0 | 0 |
| `internal/server` | `BenchmarkR1707PotionDistanceSqToBox` | 1.644 | 0 | 0 |
| `internal/server` | `BenchmarkR1707SpearSoundLookup` | 2.829 | 0 | 0 |
| `internal/server` | `BenchmarkR1708BrushDustedOf` | 11.23 | 0 | 0 |
| `internal/server` | `BenchmarkR1708BuildVillagerOffer` | 40.85 | 0 | 0 |
| `internal/server` | `BenchmarkR1708ComposterLevelOf` | 6.619 | 0 | 0 |
| `internal/server` | `BenchmarkR1708GossipKeyFromUUID` | 20.92 | 48 | 1 |
| `internal/server` | `BenchmarkR1708GossipTotalReputation` | 42.98 | 0 | 0 |
| `internal/server` | `BenchmarkR1708SelectVillagerTradesInto` | 42.78 | 0 | 0 |
| `internal/server` | `BenchmarkR1708ShelfStateOf` | 9.281 | 0 | 0 |
| `internal/server` | `BenchmarkR1708SpecialCraftingMiss` | 179.6 | 0 | 0 |
| `internal/server` | `BenchmarkR1708VaultStateOf` | 1.442 | 0 | 0 |
| `internal/server` | `BenchmarkR1709AdvancementComponentNBT` | 618.4 | 496 | 11 |
| `internal/server` | `BenchmarkR1709BossBarSyncNoChange` | 55.26 | 0 | 0 |
| `internal/server` | `BenchmarkR1709DrainDirtyStats` | 1482 | 192 | 1 |
| `internal/server` | `BenchmarkR1709ForceloadChunkQuery` | 27.88 | 0 | 0 |
| `internal/server` | `BenchmarkR1709MarshalIndentNewline` | 1066 | 368 | 3 |
| `internal/server` | `BenchmarkR1709PaintingSupportState` | 3.097 | 0 | 0 |
| `internal/server` | `BenchmarkR1709VanillaCriterionCompleted` | 7.894 | 0 | 0 |
| `internal/server` | `BenchmarkR1709VanillaPlayerFilePath` | 32.20 | 64 | 1 |
| `internal/server` | `BenchmarkR1709WorldBorderStatePacket` | 22.33 | 48 | 1 |
| `internal/server` | `BenchmarkR1710BlockEntityToNBT` | 554.7 | 1644 | 20 |
| `internal/server` | `BenchmarkR1710BuildCommandArguments` | 2187 | 10416 | 101 |
| `internal/server` | `BenchmarkR1710FieldsASCII` | 121.6 | 0 | 0 |
| `internal/server` | `BenchmarkR1710IsSafePlaceResourceName` | 33.77 | 0 | 0 |
| `internal/server` | `BenchmarkR1710ItemReplaceEntitySlot` | 31.73 | 0 | 0 |
| `internal/server` | `BenchmarkR1710NormalizeBossBarID` | 28.42 | 24 | 1 |
| `internal/server` | `BenchmarkR1710NormalizeSNBTValueForMacro` | 36.35 | 0 | 0 |
| `internal/server` | `BenchmarkR1710ParseAndMutateSNBT` | 451.7 | 400 | 6 |
| `internal/server` | `BenchmarkR1710ParseBossBarEnums` | 12.84 | 0 | 0 |
| `internal/server` | `BenchmarkR1710ParseExecuteStoreDataValue` | 82.14 | 16 | 4 |
| `internal/server` | `BenchmarkR1710WithinPickReach` | 5.740 | 0 | 0 |
| `internal/server` | `BenchmarkR1803LightResendEmptyPlayers` | 1.034 | 0 | 0 |
| `internal/server` | `BenchmarkR1803RateLimitDisabledAndEmpty` | 2.056 | 0 | 0 |
| `internal/server` | `BenchmarkR1803RingPercentiles` | 939.7 | 0 | 0 |
| `internal/server` | `BenchmarkR1803StatusBuildAndMarshal` | 366.6 | 616 | 7 |
| `internal/server` | `BenchmarkR1804BrainActivityString` | 0.1086 | 0 | 0 |
| `internal/server` | `BenchmarkR1804HoldsTrident` | 2.672 | 0 | 0 |
| `internal/server` | `BenchmarkR1804ResolveZombieTargets` | 4.884 | 0 | 0 |
| `internal/server` | `BenchmarkR1804TamableLookup` | 0.5650 | 0 | 0 |
| `internal/server` | `BenchmarkR1804ValidateBrainSpec` | 8.736 | 0 | 0 |
| `internal/server` | `BenchmarkR1805AxolotlHuntsKind` | 1.248 | 0 | 0 |
| `internal/server` | `BenchmarkR1805EndermanCarriedCanSurvive` | 2.066 | 0 | 0 |
| `internal/server` | `BenchmarkR1805FishSchoolTryJoin` | 309.1 | 0 | 0 |
| `internal/server` | `BenchmarkR1805RavagerLeavesBitset` | 0.2751 | 0 | 0 |
| `internal/server` | `BenchmarkR1805WitherBreakableBitset` | 0.3288 | 0 | 0 |
| `internal/server` | `BenchmarkR1806DragonFindPath` | 65.38 | 32 | 1 |
| `internal/server` | `BenchmarkR1806DragonNodesFor` | 50.02 | 0 | 0 |
| `internal/server` | `BenchmarkR1806EndermanDefaultCarriedState` | 14.39 | 0 | 0 |
| `internal/server` | `BenchmarkR1806FindDragonPathPoints` | 89.33 | 0 | 0 |
| `internal/server` | `BenchmarkR1806MobEquipmentPacketAlways` | 113.2 | 176 | 2 |
| `internal/server` | `BenchmarkR1806MobHoldsTrident` | 2.058 | 0 | 0 |
| `internal/server` | `BenchmarkR1806RiptideSegmentDistSq` | 2.945 | 0 | 0 |
| `internal/server` | `BenchmarkR1806SilverfishInfestedHostOf` | 14.49 | 0 | 0 |
| `internal/server` | `BenchmarkR1808_AdvanceDriedGhastProgress` | 24.33 | 0 | 0 |
| `internal/server` | `BenchmarkR1808_BlockSoundForState` | 2.975 | 0 | 0 |
| `internal/server` | `BenchmarkR1808_FoodConsumeProfileFor` | 6.390 | 0 | 0 |
| `internal/server` | `BenchmarkR1808_FrameDropStack` | 3.914 | 0 | 0 |
| `internal/server` | `BenchmarkR1808_HeadStateWithPowered` | 5.194 | 0 | 0 |
| `internal/server` | `BenchmarkR1808_IsHeadBlockState` | 3.961 | 0 | 0 |
| `internal/server` | `BenchmarkR1808_IsSignalFireState` | 2.064 | 0 | 0 |
| `internal/server` | `BenchmarkR1808_SpecialBookDisplays` | 4992 | 16144 | 118 |
| `internal/server` | `BenchmarkR1808_ValidateOpenWindowNoWindow` | 90.56 | 0 | 0 |
| `internal/server` | `BenchmarkR1808_WindowBlockRanges` | 0.1169 | 0 | 0 |
| `internal/server` | `BenchmarkR1809DecodeUUIDHex` | 13.58 | 0 | 0 |
| `internal/server` | `BenchmarkR1809DialogEncodeInlineNBT` | 35.35 | 144 | 1 |
| `internal/server` | `BenchmarkR1809DialogExpandTemplate` | 1158 | 1672 | 21 |
| `internal/server` | `BenchmarkR1809IsBannedAndIPBanned` | 135.2 | 48 | 2 |
| `internal/server` | `BenchmarkR1809LowerTrimASCII` | 63.71 | 24 | 2 |
| `internal/server` | `BenchmarkR1809NormalizeIP` | 294.2 | 192 | 10 |
| `internal/server` | `BenchmarkR1809PackFormatParse` | 656.4 | 80 | 5 |
| `internal/server` | `BenchmarkR1809PackFormatString` | 12.93 | 4 | 1 |
| `internal/server` | `BenchmarkR1809SanitizeBanIPReason` | 9.000 | 0 | 0 |
| `internal/server` | `BenchmarkR1809TrimJSONSpace` | 4.016 | 0 | 0 |
| `internal/server` | `BenchmarkR1809ZipPathHelpers` | 238.7 | 0 | 0 |
| `internal/server` | `BenchmarkR1810CommandDataResultValue` | 25.38 | 0 | 0 |
| `internal/server` | `BenchmarkR1810FieldsASCII` | 76.93 | 0 | 0 |
| `internal/server` | `BenchmarkR1810Hex16AndFormatUUID` | 37.75 | 48 | 1 |
| `internal/server` | `BenchmarkR1810NormalizeStopwatchID` | 56.52 | 24 | 1 |
| `internal/server` | `BenchmarkR1810ParseAttributeModifierID` | 56.87 | 48 | 1 |
| `internal/server` | `BenchmarkR1810ParseRandomRange` | 21.18 | 0 | 0 |
| `internal/server` | `BenchmarkR1810ParseStopwatchFloatRange` | 44.98 | 0 | 0 |
| `internal/server` | `BenchmarkR1810ParseWaypointHexColor` | 10.40 | 0 | 0 |
| `internal/server` | `BenchmarkR1810ParseWorldBorderTimeTicks` | 18.49 | 0 | 0 |
| `internal/server` | `BenchmarkR1810TrimAndLowerASCII` | 38.75 | 24 | 1 |
| `internal/server` | `BenchmarkR1903CachedServerLinksPacket` | 30.61 | 0 | 0 |
| `internal/server` | `BenchmarkR1903IsLoopbackRemoteAddr` | 18.95 | 0 | 0 |
| `internal/server` | `BenchmarkR1903IsValidWebAdminMOTD` | 19.23 | 0 | 0 |
| `internal/server` | `BenchmarkR1903ParseUndashedUUID` | 21.95 | 0 | 0 |
| `internal/server` | `BenchmarkR1903PrometheusHTTPScrape` | 2387 | 6688 | 13 |
| `internal/server` | `BenchmarkR1903QueryBasicStat` | 93.92 | 64 | 1 |
| `internal/server` | `BenchmarkR1903QueryChallengeVerify` | 677.7 | 1088 | 16 |
| `internal/server` | `BenchmarkR1903QueryFullStat` | 299.1 | 453 | 4 |
| `internal/server` | `BenchmarkR1903RenderPrometheusMetrics` | 1382 | 1616 | 3 |
| `internal/server` | `BenchmarkR1903ScoreboardSlotID` | 1.040 | 0 | 0 |
| `internal/server` | `BenchmarkR1903SplitRCONPayload` | 16.63 | 48 | 1 |
| `internal/server` | `BenchmarkR1903ValidateStrictJSON` | 808.8 | 896 | 30 |
| `internal/server` | `BenchmarkR1905DragonActivityString` | 0.1532 | 0 | 0 |
| `internal/server` | `BenchmarkR1905DragonAdvanceAlongPath` | 14.68 | 0 | 0 |
| `internal/server` | `BenchmarkR1905RaiderPreyKind` | 6.274 | 0 | 0 |
| `internal/server` | `BenchmarkR1905SenseShulkerFarTargets` | 30.84 | 0 | 0 |
| `internal/server` | `BenchmarkR1905SlimeSizeAndDamage` | 0.3305 | 0 | 0 |
| `internal/server` | `BenchmarkR1905WitchCachedSplashPotionItemID` | 1.351 | 0 | 0 |
| `internal/server` | `BenchmarkR1905WrapDegrees` | 2.745 | 0 | 0 |
| `internal/server` | `BenchmarkR1906AlertPiglinGroup` | 536.5 | 0 | 0 |
| `internal/server` | `BenchmarkR1906FireChargeCandleStateLookup` | 2.866 | 0 | 0 |
| `internal/server` | `BenchmarkR1906PlayerStateMetadataPackets` | 71.28 | 104 | 4 |
| `internal/server` | `BenchmarkR1906PlayerWearsGoldArmor` | 48.34 | 0 | 0 |
| `internal/server` | `BenchmarkR1906ThrownItemIDCache` | 5.544 | 0 | 0 |
| `internal/server` | `BenchmarkR1906TickOminousItemSpawnersEmpty` | 20.58 | 0 | 0 |
| `internal/server` | `BenchmarkR1906TickShulkerBulletsEmpty` | 9.106 | 0 | 0 |
| `internal/server` | `BenchmarkR1907ConcreteStateLookup` | 0.6729 | 0 | 0 |
| `internal/server` | `BenchmarkR1907CropStateLookups` | 10.73 | 0 | 0 |
| `internal/server` | `BenchmarkR1907GlowLichenFaceAndMerge` | 5.809 | 0 | 0 |
| `internal/server` | `BenchmarkR1907MergeFarmSimBoxes` | 767.9 | 0 | 0 |
| `internal/server` | `BenchmarkR1907MushroomTemplate` | 6.201 | 0 | 0 |
| `internal/server` | `BenchmarkR1907PistonAndCopperBulb` | 7.628 | 0 | 0 |
| `internal/server` | `BenchmarkR1907SpongeAbsorbTable` | 2.075 | 0 | 0 |
| `internal/server` | `BenchmarkR1908EndCrystalBaseState` | 10.65 | 0 | 0 |
| `internal/server` | `BenchmarkR1908GossipTypeByID` | 6.859 | 0 | 0 |
| `internal/server` | `BenchmarkR1908HopperCommitShared` | 142.5 | 16 | 1 |
| `internal/server` | `BenchmarkR1908OpenableSoundGroupOf` | 3.389 | 0 | 0 |
| `internal/server` | `BenchmarkR1908PiglinBarterEntryForRoll` | 22.69 | 0 | 0 |
| `internal/server` | `BenchmarkR1908RespawnAnchorMeta` | 5.977 | 0 | 0 |
| `internal/server` | `BenchmarkR1909CodeOfConductNormalizeAndSelect` | 54.54 | 4 | 0 |
| `internal/server` | `BenchmarkR1909CommandBlockKindLookup` | 12.01 | 0 | 0 |
| `internal/server` | `BenchmarkR1909ConsoleSeedAndHelp` | 47.61 | 60 | 2 |
| `internal/server` | `BenchmarkR1909ForgetRareScanEmpty` | 18.91 | 0 | 0 |
| `internal/server` | `BenchmarkR1909IdleAdvanceNoop` | 13.29 | 0 | 0 |
| `internal/server` | `BenchmarkR1909IsHibernating` | 0.2100 | 0 | 0 |
| `internal/server` | `BenchmarkR1909ReadRegularFileBounded` | 8737 | 74328 | 6 |
| `internal/server` | `BenchmarkR1910CommandTagMatches` | 16.61 | 0 | 0 |
| `internal/server` | `BenchmarkR1910FieldsASCII` | 37.80 | 0 | 0 |
| `internal/server` | `BenchmarkR1910FormatDamageApplied` | 31.09 | 32 | 1 |
| `internal/server` | `BenchmarkR1910IsValidDatapackID` | 14.44 | 0 | 0 |
| `internal/server` | `BenchmarkR1910ParseCommandPositionLocal` | 81.20 | 0 | 0 |
| `internal/server` | `BenchmarkR1910ParseCommandPositionRelative` | 66.67 | 0 | 0 |
| `internal/server` | `BenchmarkR1910SanitizeChatCommandTextClean` | 22.90 | 0 | 0 |
| `internal/server` | `BenchmarkR1910SanitizeChatCommandTextDirty` | 27.38 | 24 | 1 |
| `internal/server` | `BenchmarkR1910SplitCommandTokensPlain` | 263.7 | 960 | 4 |
| `internal/server` | `BenchmarkR1910SplitCommandTokensQuoted` | 171.5 | 248 | 5 |
| `internal/server` | `BenchmarkR2003ContainsFoldASCII` | 27.47 | 0 | 0 |
| `internal/server` | `BenchmarkR2003FNVWriteU64` | 0.1092 | 0 | 0 |
| `internal/server` | `BenchmarkR2003FieldsASCII` | 51.49 | 0 | 0 |
| `internal/server` | `BenchmarkR2003LowerASCIIAlreadyLower` | 17.75 | 0 | 0 |
| `internal/server` | `BenchmarkR2004CreakingAttackCooldownFast` | 0.3806 | 0 | 0 |
| `internal/server` | `BenchmarkR2004CreakingAttackCooldownOld` | 1.395 | 0 | 0 |
| `internal/server` | `BenchmarkR2004NautilusEnforceSaddleHomeCorner` | 4.583 | 0 | 0 |
| `internal/server` | `BenchmarkR2004NautilusEnforceSaddleHomeCornerOld` | 2.276 | 0 | 0 |
| `internal/server` | `BenchmarkR2004SeparateSinCosWanderAngle` | 13.04 | 0 | 0 |
| `internal/server` | `BenchmarkR2004SincosWanderAngle` | 9.804 | 0 | 0 |
| `internal/server` | `BenchmarkR2005CreeperAvoidFeline` | 138.7 | 0 | 0 |
| `internal/server` | `BenchmarkR2005MobBoxHasWaterDry` | 53.13 | 0 | 0 |
| `internal/server` | `BenchmarkR2005MobBoxHasWaterWet` | 77.76 | 0 | 0 |
| `internal/server` | `BenchmarkR2005SkeletonStrafeStep` | 9.618 | 0 | 0 |
| `internal/server` | `BenchmarkR2005SpiderClimbStep` | 226.9 | 0 | 0 |
| `internal/server` | `BenchmarkR2005TargetSightRay` | 1058 | 0 | 0 |
| `internal/server` | `BenchmarkR2005ZombieTurtleEggScan` | 168.1 | 0 | 0 |
| `internal/server` | `BenchmarkR2006FoxPounceScan` | 1093 | 0 | 0 |
| `internal/server` | `BenchmarkR2006PatrolNearVillagePOI` | 2719 | 0 | 0 |
| `internal/server` | `BenchmarkR2006PlayerKnockback` | 40.59 | 8 | 1 |
| `internal/server` | `BenchmarkR2006WardenSonicBoomRange` | 2.868 | 0 | 0 |
| `internal/server` | `BenchmarkR2006WitherBreakTargets` | 405.1 | 0 | 0 |
| `internal/server` | `BenchmarkR2006WolfTailAngle` | 2.689 | 0 | 0 |
| `internal/server` | `BenchmarkR2007DecoratedPotTypeID` | 1.207 | 0 | 0 |
| `internal/server` | `BenchmarkR2007DragonEggState` | 1.640 | 0 | 0 |
| `internal/server` | `BenchmarkR2007FieldsASCII` | 33.76 | 0 | 0 |
| `internal/server` | `BenchmarkR2007LowerASCII` | 9.220 | 0 | 0 |
| `internal/server` | `BenchmarkR2007LowerASCIIUpper` | 25.01 | 24 | 1 |
| `internal/server` | `BenchmarkR2007ParsePort` | 3.352 | 0 | 0 |
| `internal/server` | `BenchmarkR2007SeaPickleInfo` | 9.289 | 0 | 0 |
| `internal/server` | `BenchmarkR2007SeaPickleState` | 7.615 | 0 | 0 |
| `internal/server` | `BenchmarkR2007SoundSourceID` | 1.457 | 0 | 0 |
| `internal/server` | `BenchmarkR2007TrimSpaceASCII` | 3.401 | 0 | 0 |
| `internal/server` | `BenchmarkR2009AdvanceFrostWalkerIceEmpty` | 0.7465 | 0 | 0 |
| `internal/server` | `BenchmarkR2009ArrowScratchPool` | 11.68 | 0 | 0 |
| `internal/server` | `BenchmarkR2009BubbleColumnRangeCheck` | 0.4146 | 0 | 0 |
| `internal/server` | `BenchmarkR2009ChunkPosPool` | 7.908 | 0 | 0 |
| `internal/server` | `BenchmarkR2009ElytraFallFlyingStep` | 60.17 | 0 | 0 |
| `internal/server` | `BenchmarkR2009ForEachTrackedCandidateBuckets` | 53.79 | 0 | 0 |
| `internal/server` | `BenchmarkR2009FrostWalkerCandidateCells` | 434.3 | 2048 | 1 |
| `internal/server` | `BenchmarkR2010ContainerSlotEncodeScratch` | 341.5 | 0 | 0 |
| `internal/server` | `BenchmarkR2010FluidSpreadContext` | 95.74 | 0 | 0 |
| `internal/server` | `BenchmarkR2010HopperInsertChest` | 32.00 | 0 | 0 |
| `internal/server` | `BenchmarkR2010LootSelectPoolLuck0` | 19.95 | 0 | 0 |
| `internal/server` | `BenchmarkR2010RedstoneStateLookups` | 9.028 | 0 | 0 |
| `internal/server` | `BenchmarkR2104BoatIceFlags` | 0.1484 | 0 | 0 |
| `internal/server` | `BenchmarkR2104ItemHazardAndFireResistant` | 6.183 | 0 | 0 |
| `internal/server` | `BenchmarkR2104MinecartRailAt` | 34.58 | 0 | 0 |
| `internal/server` | `BenchmarkR2104MobCanBreatheUnderwater` | 1.820 | 0 | 0 |
| `internal/server` | `BenchmarkR2105_CatCollarColorForStack` | 5.122 | 0 | 0 |
| `internal/server` | `BenchmarkR2105_MobDoorAtMiss` | 42.27 | 0 | 0 |
| `internal/server` | `BenchmarkR2105_MobFenceGateAtMiss` | 38.68 | 0 | 0 |
| `internal/server` | `BenchmarkR2105_MobNodeClear` | 36.45 | 0 | 0 |
| `internal/server` | `BenchmarkR2105_MobOnStandableGround` | 37.15 | 0 | 0 |
| `internal/server` | `BenchmarkR2105_MobSaddleEquipmentPacket` | 13.36 | 8 | 1 |
| `internal/server` | `BenchmarkR2105_MobTrapdoorAtMiss` | 34.59 | 0 | 0 |
| `internal/server` | `BenchmarkR2105_PickAquaticKindForBiome` | 224.6 | 0 | 0 |
| `internal/server` | `BenchmarkR2105_PickSpawnKind` | 232.1 | 0 | 0 |
| `internal/server` | `BenchmarkR2105_WaterBodyAt` | 33.69 | 0 | 0 |
| `internal/server` | `BenchmarkR2106BlockBreakDenied` | 3.933 | 0 | 0 |
| `internal/server` | `BenchmarkR2106BlockDrops` | 51.07 | 0 | 0 |
| `internal/server` | `BenchmarkR2106BlockStateChecks` | 2.282 | 0 | 0 |
| `internal/server` | `BenchmarkR2106BreakHasWindowHooks` | 13.73 | 0 | 0 |
| `internal/server` | `BenchmarkR2106CauldronAnalogSignal` | 5.165 | 0 | 0 |
| `internal/server` | `BenchmarkR2106ComparatorInfo` | 3.452 | 0 | 0 |
| `internal/server` | `BenchmarkR2106ObserverInfo` | 2.687 | 0 | 0 |
| `internal/server` | `BenchmarkR2106PistonIsPushable` | 66.15 | 0 | 0 |
| `internal/server` | `BenchmarkR2106PistonMetaAndBase` | 4.188 | 0 | 0 |
| `internal/server` | `BenchmarkR2106RepeaterInfo` | 2.828 | 0 | 0 |
| `internal/server` | `BenchmarkR2107CropPlantReplaceable` | 2.461 | 0 | 0 |
| `internal/server` | `BenchmarkR2107DispenserCache` | 2.265 | 0 | 0 |
| `internal/server` | `BenchmarkR2107EndPortalFrameEyeLUT` | 0.4200 | 0 | 0 |
| `internal/server` | `BenchmarkR2107FishingWaterAndOpenWater` | 4.893 | 0 | 0 |
| `internal/server` | `BenchmarkR2107PointedDripstoneStart` | 5.975 | 0 | 0 |
| `internal/server` | `BenchmarkR2107SculkWaterAndKind` | 3.759 | 0 | 0 |
| `internal/server` | `BenchmarkR2108CloneMerchantOffers` | 65.40 | 384 | 1 |
| `internal/server` | `BenchmarkR2108EncodeMerchantOffersPacket` | 187.8 | 160 | 1 |
| `internal/server` | `BenchmarkR2108EncodeSignBlockEntityData` | 95.77 | 256 | 1 |
| `internal/server` | `BenchmarkR2108FurnaceSmeltLoot` | 9.376 | 0 | 0 |
| `internal/server` | `BenchmarkR2108OrientHopperPlacement` | 6.134 | 0 | 0 |
| `internal/server` | `BenchmarkR2108ParseSNBTFlatMap` | 187.3 | 336 | 2 |
| `internal/server` | `BenchmarkR2108SignColorNameAndIndex` | 24.92 | 0 | 0 |
| `internal/server` | `BenchmarkR2109AdvancementCriteriaForTrigger` | 44.70 | 0 | 0 |
| `internal/server` | `BenchmarkR2109FormatStorageSNBT` | 408.1 | 248 | 5 |
| `internal/server` | `BenchmarkR2109IndexAdvancementCriteria` | 32239 | 25336 | 28 |
| `internal/server` | `BenchmarkR2109MSMPBatchDispatch` | 6573 | 3616 | 43 |
| `internal/server` | `BenchmarkR2109SanitizeStoredStats` | 9616 | 8104 | 4 |
| `internal/server` | `BenchmarkR2110AppendClickEvent` | 69.75 | 64 | 1 |
| `internal/server` | `BenchmarkR2110AppendScoreComponent` | 64.34 | 64 | 1 |
| `internal/server` | `BenchmarkR2110ArmorStandPoseIndex` | 15.10 | 0 | 0 |
| `internal/server` | `BenchmarkR2110FormatPos3` | 71.14 | 32 | 1 |
| `internal/server` | `BenchmarkR2110FormatSimpleItem` | 86.84 | 48 | 1 |
| `internal/server` | `BenchmarkR2110FunctionTagArg` | 0.1499 | 0 | 0 |
| `internal/server` | `BenchmarkR2110IsExecuteSubcommand` | 15.61 | 0 | 0 |
| `internal/server` | `BenchmarkR2110NodeMatches` | 16.88 | 0 | 0 |
| `internal/server` | `BenchmarkR2110NormalizeSelectorType` | 38.39 | 16 | 1 |
| `internal/server` | `BenchmarkR2110ParseCommandFloatList` | 124.8 | 24 | 1 |
| `internal/server` | `BenchmarkR2110ParseExecuteAlignAxes` | 4.344 | 0 | 0 |
| `internal/server` | `BenchmarkR2110ParseExecuteAnchor` | 13.07 | 0 | 0 |
| `internal/server` | `BenchmarkR2110ParseSelectorFloatRange` | 57.30 | 0 | 0 |
| `internal/server` | `BenchmarkR2110ResolveItemName` | 123.7 | 80 | 4 |
| `internal/server` | `BenchmarkR6_09_CopperBarsStateOfAir` | 0.9415 | 0 | 0 |
| `internal/server` | `BenchmarkR6_09_DispenserBehaviorEmpty` | 13.91 | 0 | 0 |
| `internal/server` | `BenchmarkR6_09_FurnaceStateWithLitSame` | 14.75 | 0 | 0 |
| `internal/server` | `BenchmarkR6_09_IsCreakingHeartStateAir` | 0.7122 | 0 | 0 |
| `internal/server` | `BenchmarkR6_09_StandingCampfireDamageLit` | 2.508 | 0 | 0 |
| `internal/server` | `BenchmarkR6_09_TickBrewingStandsIdle` | 9.795 | 0 | 0 |
| `internal/server` | `BenchmarkR6_09_TickBrewingUnfueled` | 10.58 | 0 | 0 |
| `internal/server` | `BenchmarkR6_09_TickCampfiresIdle` | 10.87 | 0 | 0 |
| `internal/server` | `BenchmarkR6_09_TickFurnaceSingleIdle` | 11.42 | 0 | 0 |
| `internal/server` | `BenchmarkR6_09_TickFurnacesIdle` | 9.399 | 0 | 0 |
| `internal/server` | `BenchmarkR6_09_TickTrialSpawnersIdle` | 9.180 | 0 | 0 |
| `internal/server` | `BenchmarkR6_10_AdvancementCriteriaForTrigger` | 29.39 | 0 | 0 |
| `internal/server` | `BenchmarkR6_10_AdvancementPositionPredicate` | 3441 | 1960 | 35 |
| `internal/server` | `BenchmarkR6_10_AdvancementTriggerKillEntity` | 210.9 | 0 | 0 |
| `internal/server` | `BenchmarkR6_10_GameRuleLookup` | 10.05 | 0 | 0 |
| `internal/server` | `BenchmarkR6_10_GameRuleRaw` | 1149 | 2776 | 4 |
| `internal/server` | `BenchmarkR6_10_PredicateJSONNumber` | 16.56 | 0 | 0 |
| `internal/server` | `BenchmarkR6_10_PredicateLookup` | 28.09 | 0 | 0 |
| `internal/server` | `BenchmarkR6_10_ProtectionEPF` | 105.6 | 0 | 0 |
| `internal/server` | `BenchmarkR6_10_ResolveTargetsDefaultSort` | 3152 | 568 | 4 |
| `internal/server` | `BenchmarkR6_10_ResolveTargetsNearest` | 2868 | 1112 | 6 |
| `internal/server` | `BenchmarkR6_10_ResolveTargetsP` | 536.4 | 776 | 3 |
| `internal/server` | `BenchmarkR6_10_TellrawEncode` | 426.2 | 568 | 7 |
| `internal/server` | `BenchmarkRegionSchedulerParallel100Players/parallel_gomaxprocs` | 19074 | 243 | 15 |
| `internal/server` | `BenchmarkRegionSchedulerParallel100Players/serial_1w` | 53276 | 0 | 0 |
| `internal/server` | `BenchmarkServerTick` | 2035128103 | 11910630576 | 30002 |
| `internal/server` | `BenchmarkServerTickManyPlayers` | 138368 | 6770 | 4 |
| `internal/server` | `BenchmarkTickPrecipitationClear` | 0.8457 | 0 | 0 |
| `internal/server` | `BenchmarkTryPrecipitationNoSnow` | 31.82 | 0 | 0 |
| `internal/server` | `BenchmarkWeatherTick` | 14.83 | 0 | 0 |
| `internal/server` | `BenchmarkWeatherTickTransition` | 24.39 | 0 | 0 |
| `internal/world` | `BenchmarkAppendBiomesMulti` | 105.2 | 0 | 0 |
| `internal/world` | `BenchmarkAppendChunkDataPacketReuse` | 7109 | 0 | 0 |
| `internal/world` | `BenchmarkAppendPackedIndices` | 5124 | 0 | 0 |
| `internal/world` | `BenchmarkAsyncFlushEnqueue` | 10.97 | 0 | 0 |
| `internal/world` | `BenchmarkChunkEnsureLightVanilla` | 42912954 | 10478081 | 51666 |
| `internal/world` | `BenchmarkClipMove` | 30.22 | 0 | 0 |
| `internal/world` | `BenchmarkClipMoveTerrain` | 59.91 | 0 | 0 |
| `internal/world` | `BenchmarkCollides` | 24.47 | 0 | 0 |
| `internal/world` | `BenchmarkCollidesTerrain` | 54.46 | 0 | 0 |
| `internal/world` | `BenchmarkComputeLocalLightFlat` | 70354 | 98613 | 3 |
| `internal/world` | `BenchmarkComputeLocalLightOverhangAndGlowstone` | 120390 | 98425 | 3 |
| `internal/world` | `BenchmarkComputeLocalLightVanilla` | 20179 | 73825 | 2 |
| `internal/world` | `BenchmarkDimensionLookups/DimensionSettings` | 2.878 | 0 | 0 |
| `internal/world` | `BenchmarkDimensionLookups/ParseDimension` | 13.06 | 0 | 0 |
| `internal/world` | `BenchmarkDimensionLookups/SeaLevel` | 0.8268 | 0 | 0 |
| `internal/world` | `BenchmarkDimensionLookups/TypeID` | 0.9344 | 0 | 0 |
| `internal/world` | `BenchmarkEncodeChunkDataPacket` | 18315 | 131571 | 1 |
| `internal/world` | `BenchmarkEncodeChunkPayload` | 8765 | 106496 | 1 |
| `internal/world` | `BenchmarkEncodeChunkPayloadReuse` | 908.1 | 0 | 0 |
| `internal/world` | `BenchmarkEncodeCompressedChunkPayload` | 3971 | 72 | 1 |
| `internal/world` | `BenchmarkFindPath` | 14041 | 577 | 1 |
| `internal/world` | `BenchmarkFindPath3DFlat` | 3259 | 385 | 1 |
| `internal/world` | `BenchmarkFindPath3DFlatWithCosts` | 10014 | 387 | 1 |
| `internal/world` | `BenchmarkFindPath3DObstacleWall` | 506679 | 1 | 0 |
| `internal/world` | `BenchmarkFindPath3DOpenVolume` | 191997 | 34 | 0 |
| `internal/world` | `BenchmarkFindPathUnreachable` | 42496 | 5 | 0 |
| `internal/world` | `BenchmarkFlatGenerateChunk` | 207.7 | 1480 | 4 |
| `internal/world` | `BenchmarkFlushDirtyChunkSync` | 22536 | 3310 | 37 |
| `internal/world` | `BenchmarkHasLoadedFluid` | 135.8 | 0 | 0 |
| `internal/world` | `BenchmarkLoadChunkPayload` | 3874 | 1972 | 10 |
| `internal/world` | `BenchmarkLoadChunkPayloadDecode` | 6923 | 50712 | 6 |
| `internal/world` | `BenchmarkOptR1402ChunkCopyColumn` | 35.40 | 0 | 0 |
| `internal/world` | `BenchmarkOptR1402ChunkGetBlockState` | 2.678 | 0 | 0 |
| `internal/world` | `BenchmarkOptR1402CollectLoadedFluids` | 576.3 | 0 | 0 |
| `internal/world` | `BenchmarkOptR1402ComputeLocalLight` | 23343 | 98402 | 3 |
| `internal/world` | `BenchmarkOptR1402FindPath` | 15220 | 641 | 1 |
| `internal/world` | `BenchmarkOptR1402FindPath3D` | 348997 | 56 | 0 |
| `internal/world` | `BenchmarkOptR1402LightUpdate` | 532.8 | 0 | 0 |
| `internal/world` | `BenchmarkOptR1402SectionAt` | 1.644 | 0 | 0 |
| `internal/world` | `BenchmarkOptR1402StorageEncodeDecode` | 28815 | 209648 | 15 |
| `internal/world` | `BenchmarkOptR1402SurfaceBelow` | 62.57 | 0 | 0 |
| `internal/world` | `BenchmarkOptR5AppendBlockEntityPacketData` | 528.0 | 0 | 0 |
| `internal/world` | `BenchmarkOptR5BlendChunkSeams` | 77311 | 2568 | 8 |
| `internal/world` | `BenchmarkOptR5DecodeBlockEntities` | 2844 | 6944 | 27 |
| `internal/world` | `BenchmarkOptR5MemorySnapshotRestore` | 18170 | 81920 | 128 |
| `internal/world` | `BenchmarkOptR5StorageCodecRoundTrip` | 14493 | 2423 | 3 |
| `internal/world` | `BenchmarkOptR702_BlockEntityFromVanilla` | 66.24 | 133 | 0 |
| `internal/world` | `BenchmarkOptR702_VanillaChunkSnapshot` | 126992 | 6576 | 2 |
| `internal/world` | `BenchmarkPrecipitation/HeightAdjustedTemperature` | 0.3087 | 0 | 0 |
| `internal/world` | `BenchmarkPrecipitation/PrecipitationAt` | 0.3092 | 0 | 0 |
| `internal/world` | `BenchmarkPrecipitation/PrecipitationAtY` | 0.3081 | 0 | 0 |
| `internal/world` | `BenchmarkR1502BlockBoxNoLoad` | 4187 | 0 | 0 |
| `internal/world` | `BenchmarkR1502BlockEntityAtEmpty` | 10.29 | 0 | 0 |
| `internal/world` | `BenchmarkR1502BlockStatePositionsInRadius` | 169.3 | 0 | 0 |
| `internal/world` | `BenchmarkR1502CollectLoadedByTableUniform` | 8671 | 9 | 0 |
| `internal/world` | `BenchmarkR1502DecodeCompactSection1Bit` | 251.3 | 964 | 4 |
| `internal/world` | `BenchmarkR1502FindPath3D` | 235100 | 35 | 0 |
| `internal/world` | `BenchmarkR1502ReadBlockEntityItemsEmpty` | 1.442 | 0 | 0 |
| `internal/world` | `BenchmarkR1502SurfacePathFeet` | 55.23 | 0 | 0 |
| `internal/world` | `BenchmarkR1803DimensionLookups` | 1.005 | 0 | 0 |
| `internal/world` | `BenchmarkR1803ParseDimension` | 9.698 | 0 | 0 |
| `internal/world` | `BenchmarkR1803RestoreMemorySnapshotUnchanged` | 88.80 | 0 | 0 |
| `internal/world` | `BenchmarkR1902BlockEntityFromVanilla` | 36.72 | 8 | 1 |
| `internal/world` | `BenchmarkR1902LookupBlockEntityTypeID` | 9.171 | 0 | 0 |
| `internal/world` | `BenchmarkR1902MergePlacedBlockEntity` | 133.2 | 496 | 2 |
| `internal/world` | `BenchmarkR1902PrecipitationAtY` | 0.6183 | 0 | 0 |
| `internal/world` | `BenchmarkR1902SpawnGroundY` | 47.57 | 0 | 0 |
| `internal/world` | `BenchmarkR1902TuningForLevel` | 1.236 | 0 | 0 |
| `internal/world` | `BenchmarkR2002NoiseUtilAbs` | 0.2066 | 0 | 0 |
| `internal/world` | `BenchmarkR2002VanillaChunkSnapshot` | 60151 | 6562 | 2 |
| `internal/world` | `BenchmarkR2008AppendBiomes` | 105.4 | 0 | 0 |
| `internal/world` | `BenchmarkR2008CollectLoadedByTable` | 105040 | 100960 | 12 |
| `internal/world` | `BenchmarkR2008ComputeColumn` | 51.98 | 0 | 0 |
| `internal/world` | `BenchmarkR2008EncodeChunkPayload` | 2369 | 0 | 0 |
| `internal/world` | `BenchmarkR2008LightPropagateRemove` | 1217 | 0 | 0 |
| `internal/world` | `BenchmarkR2008LocalLightCompute` | 51367 | 98400 | 3 |
| `internal/world` | `BenchmarkR2008ScanFlaggedBlocks` | 16617 | 0 | 0 |
| `internal/world` | `BenchmarkR2102ClipMove` | 70.45 | 0 | 0 |
| `internal/world` | `BenchmarkR2102CollectLoadedFluids` | 736.9 | 0 | 0 |
| `internal/world` | `BenchmarkR2102Collides` | 64.73 | 0 | 0 |
| `internal/world` | `BenchmarkR2102HasLoadedFluid` | 78.73 | 0 | 0 |
| `internal/world` | `BenchmarkR2102SurfaceBelow` | 64.19 | 0 | 0 |
| `internal/world` | `BenchmarkR4BlockAt` | 32.91 | 0 | 0 |
| `internal/world` | `BenchmarkR4BlockAtNoLoad` | 31.82 | 0 | 0 |
| `internal/world` | `BenchmarkR4BlockBoxNoLoad` | 291.3 | 0 | 0 |
| `internal/world` | `BenchmarkR4BlockStatePositions` | 4108 | 3047 | 6 |
| `internal/world` | `BenchmarkR4BlockStatePositionsInRadius` | 1706 | 1488 | 5 |
| `internal/world` | `BenchmarkR4ChunkBlockStatePositions` | 460.8 | 80 | 1 |
| `internal/world` | `BenchmarkR4ChunkBlockStatePositionsDirect16` | 6022 | 55 | 1 |
| `internal/world` | `BenchmarkR4ChunkBlockStatePositionsUniform` | 10196 | 98315 | 1 |
| `internal/world` | `BenchmarkR4PrefetchCached` | 424.0 | 0 | 0 |
| `internal/world` | `BenchmarkR4SetBlockLoaded` | 83.09 | 0 | 0 |
| `internal/world` | `BenchmarkSaveChunkPayload` | 17173 | 2439 | 34 |
| `internal/world` | `BenchmarkSavePayloadsCoalesced16` | 30497 | 3920 | 49 |
| `internal/world` | `BenchmarkSavePayloadsSeparate16` | 261552 | 40480 | 544 |
| `internal/world` | `BenchmarkSeedChunkBoundaryLight` | 43569 | 12 | 0 |
| `internal/world` | `BenchmarkSpawnGroundY` | 59.73 | 0 | 0 |
| `internal/world` | `BenchmarkSurfaceBelow` | 52.79 | 0 | 0 |
| `internal/world` | `BenchmarkVanillaGeneratorChunk` | 47234399 | 2773079 | 3605 |
| `internal/world` | `BenchmarkWorldPrefetch256/high` | 2501207882 | 721195392 | 419085 |
| `internal/world` | `BenchmarkWorldPrefetch256/low` | 12520930549 | 1143578304 | 935237 |
| `internal/world` | `BenchmarkWorldPrefetch49` | 979183410 | 127534300 | 85865 |
| `internal/world` | `BenchmarkWorldPrefetchDimensions/end` | 74533721 | 54548146 | 14246 |
| `internal/world` | `BenchmarkWorldPrefetchDimensions/nether` | 573503846 | 248247752 | 54497 |
| `internal/world` | `BenchmarkWorldPrefetchDimensions/overworld` | 980609242 | 117298188 | 68091 |
| `internal/world` | `BenchmarkWorldPrefetchHighPerformance/end` | 24806054 | 43729510 | 8614 |
| `internal/world` | `BenchmarkWorldPrefetchHighPerformance/nether` | 210420593 | 248348548 | 49314 |
| `internal/world` | `BenchmarkWorldPrefetchHighPerformance/overworld` | 256633496 | 67779770 | 62140 |
| `internal/world/vanilla` | `BenchmarkAquiferFillChunk` | 7625851 | 1217 | 1 |
| `internal/world/vanilla` | `BenchmarkBiomeTreeQuery/linear` | 29063 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkBiomeTreeQuery/tree` | 1423 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkBlendedNoiseValue` | 369.0 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkChunkHeightmap/MOTION_BLOCKING_NO_LEAVES` | 3465 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkChunkHeightmap/OCEAN_FLOOR_WG` | 5703 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkChunkHeightmap/WORLD_SURFACE_WG` | 545.7 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkChunkSamplerFillChunk` | 6211035 | 854 | 1 |
| `internal/world/vanilla` | `BenchmarkCompressGeneratedChunkPayload` | 209658 | 8390 | 1 |
| `internal/world/vanilla` | `BenchmarkEncodeGeneratedChunkPayload` | 13802 | 139264 | 1 |
| `internal/world/vanilla` | `BenchmarkGenerateBaseChunk` | 7439101 | 1026162 | 2203 |
| `internal/world/vanilla` | `BenchmarkGenerateChunk` | 136716696 | 12903350 | 6821 |
| `internal/world/vanilla` | `BenchmarkGenerateChunkRings` | 40371833 | 6200241 | 3144 |
| `internal/world/vanilla` | `BenchmarkGenerateChunkSequential` | 37183019 | 3363929 | 4615 |
| `internal/world/vanilla` | `BenchmarkGenerateChunkSequentialNoStructures` | 35741260 | 2895455 | 2833 |
| `internal/world/vanilla` | `BenchmarkGenerateChunkWarm` | 97638266 | 9954636 | 4234 |
| `internal/world/vanilla` | `BenchmarkGravityHeightmapQuery` | 1138 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkImprovedNoise` | 12.55 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkNoiseRegistryLookup` | 5.861 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkNormalNoiseValue` | 231.9 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkOptR1403AquiferCompute` | 4003 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkOptR1403BeardifierOffset` | 14.75 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkOptR1403BiomeColumn` | 10549 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkOptR1403GenerateBaseChunkNether` | 1512342 | 10219 | 88 |
| `internal/world/vanilla` | `BenchmarkOptR1403GenerateBaseChunkOverworld` | 3815002 | 16522 | 237 |
| `internal/world/vanilla` | `BenchmarkOptR1403NoiseImproved` | 12.80 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkOptR1404ApplyTemplateRules` | 16.45 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkOptR1404ChunkBiomeSet` | 38028 | 1240 | 6 |
| `internal/world/vanilla` | `BenchmarkOptR1404LootEval` | 419.6 | 505 | 6 |
| `internal/world/vanilla` | `BenchmarkOptR1404LootTagItems` | 11.46 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkOptR1404ParseSimpleBlockState` | 49.58 | 111 | 0 |
| `internal/world/vanilla` | `BenchmarkOptR1404RotateSurfaceBlock` | 96.67 | 112 | 0 |
| `internal/world/vanilla` | `BenchmarkOptR1404WithWaterlogged` | 16.22 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkOptR603BlockEntityFromNBT` | 752.3 | 112 | 7 |
| `internal/world/vanilla` | `BenchmarkOptR603DecodeNBTGzip` | 42982 | 90326 | 864 |
| `internal/world/vanilla` | `BenchmarkOptR603DecodeNBTRaw` | 28003 | 87096 | 812 |
| `internal/world/vanilla` | `BenchmarkOptR603LootItems` | 317.1 | 303 | 3 |
| `internal/world/vanilla` | `BenchmarkOptR603OrderTerrainFluids` | 18587 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkOptR603ParseNode` | 12736 | 8010 | 123 |
| `internal/world/vanilla` | `BenchmarkOptR603RefreshTemplateShape` | 250.0 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkOptR603TerrainFluidLevelAndPlace` | 179.0 | 336 | 2 |
| `internal/world/vanilla` | `BenchmarkOptR604Coral` | 28709 | 203160 | 2 |
| `internal/world/vanilla` | `BenchmarkOptR604DripstoneCluster` | 51464 | 203159 | 2 |
| `internal/world/vanilla` | `BenchmarkOptR604Geode` | 1288390 | 203162 | 2 |
| `internal/world/vanilla` | `BenchmarkOptR604LargeDripstone` | 52914 | 203159 | 2 |
| `internal/world/vanilla` | `BenchmarkOptR604RootSystem` | 58572 | 203948 | 12 |
| `internal/world/vanilla` | `BenchmarkOptR604RotatedStateProvider` | 9.869 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkOptR604SculkPatch` | 39946 | 203160 | 2 |
| `internal/world/vanilla` | `BenchmarkOptR605BuildFortress` | 61600 | 87648 | 264 |
| `internal/world/vanilla` | `BenchmarkOptR605NetherExact` | 3896 | 528 | 3 |
| `internal/world/vanilla` | `BenchmarkOptR605PlaceFortress` | 42942 | 72073 | 2 |
| `internal/world/vanilla` | `BenchmarkOptR605PlaceMonument` | 46759 | 203161 | 2 |
| `internal/world/vanilla` | `BenchmarkOptR605PlaceScattered` | 361541 | 234424 | 191 |
| `internal/world/vanilla` | `BenchmarkOptR703_AdaptTerrain` | 2561 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkOptR703_EndCityBuild` | 32221 | 196671 | 76 |
| `internal/world/vanilla` | `BenchmarkOptR703_EndIslandsValue` | 5845 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkOptR703_EndSpikesPlace` | 4835 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkOptR703_MansionBuild` | 167587 | 834105 | 572 |
| `internal/world/vanilla` | `BenchmarkOptR703_MansionFoundation` | 7876 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkOptR703_MansionGrid` | 4596 | 4896 | 2 |
| `internal/world/vanilla` | `BenchmarkOptR703_MansionRotateBlock` | 128.8 | 222 | 1 |
| `internal/world/vanilla` | `BenchmarkOptR703_RuinedPortalPlace` | 36845 | 1 | 0 |
| `internal/world/vanilla` | `BenchmarkOptR704_DataBiomeClimates` | 669.8 | 4952 | 4 |
| `internal/world/vanilla` | `BenchmarkOptR704_DataDimensionType` | 26.70 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkOptR704_DataNoiseSetting` | 20.56 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkOptR704_MonumentPlaceChunk` | 58250 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkOptR704_MonumentSnapshotRestore` | 4604 | 15008 | 63 |
| `internal/world/vanilla` | `BenchmarkOptR704_OceanRuinPlaceChunk` | 50387 | 66256 | 50 |
| `internal/world/vanilla` | `BenchmarkOptR704_PoolAliasesResolve` | 119.4 | 336 | 2 |
| `internal/world/vanilla` | `BenchmarkOptR704_SpecialBlockBuilder` | 41954 | 66240 | 12 |
| `internal/world/vanilla` | `BenchmarkOptR704_TemplateEntitySNBT` | 1510 | 544 | 23 |
| `internal/world/vanilla` | `BenchmarkOptR802_BlockChanges` | 2926 | 13568 | 1 |
| `internal/world/vanilla` | `BenchmarkOptR802_FillPieceBox` | 3696 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkOptR802_NoiseRegistryHit` | 5.869 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkOptR802_StructureKey` | 22.67 | 24 | 1 |
| `internal/world/vanilla` | `BenchmarkOptR802_StructureNames` | 79.86 | 576 | 1 |
| `internal/world/vanilla` | `BenchmarkOptR802_TemplateNames` | 2086 | 20480 | 1 |
| `internal/world/vanilla` | `BenchmarkOptR802_TemplatePoolNames` | 354.1 | 3072 | 1 |
| `internal/world/vanilla` | `BenchmarkR1503BaseChunkCacheGet` | 20.69 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkR1503BeardifierOffset` | 16.40 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkR1503BuildSurface` | 247625 | 1 | 0 |
| `internal/world/vanilla` | `BenchmarkR1503FuzzyBiomeAt` | 7.349 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkR1503ImprovedNoise` | 13.57 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkR1503ImprovedNoiseSmeared` | 14.27 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkR1503NormalNoise` | 231.6 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkR1503SimplexValue2D` | 38.79 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkR1503SimplexValue3D` | 16.31 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkR1504BuildMineshaft` | 50511 | 89150 | 127 |
| `internal/world/vanilla` | `BenchmarkR1504BuildStronghold` | 93599 | 120190 | 293 |
| `internal/world/vanilla` | `BenchmarkR1504FinishTreePlacement` | 9457 | 1 | 0 |
| `internal/world/vanilla` | `BenchmarkR1504MaxPoolHeight` | 26.51 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkR1504ShuffledPoolElements` | 310.1 | 1152 | 1 |
| `internal/world/vanilla` | `BenchmarkR1602ChunkSamplerBuildGrid` | 1593446 | 374 | 1 |
| `internal/world/vanilla` | `BenchmarkR1602ChunkSamplerDensity` | 68.47 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkR1602DensityEvaluate` | 65.28 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkR1602ImprovedNoise` | 13.57 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkR1602ImprovedNoiseSmeared` | 14.34 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkR1602LegacyRandomNextIntBounded` | 2.556 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkR1602NormalNoiseValue` | 231.5 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkR1602PositionalAtDouble` | 1.462 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkR1602RouterFinalDensity` | 52.21 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkR1602SampleAndLerpBlendXYZ` | 9.231 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkR1602XoroshiroNextInt` | 1.902 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkR1602XoroshiroNextLong` | 0.8826 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkR1603DesertWell` | 811.6 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkR1603EndIsland` | 2473 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkR1603HasAirExposure` | 4.953 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkR1603MushroomLight` | 230.8 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkR1603PlaceOre` | 618.9 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkR1603SurfaceSteep` | 2.588 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkR1604DripstoneCluster` | 34774 | 203163 | 2 |
| `internal/world/vanilla` | `BenchmarkR1604MonumentLayout` | 31909 | 7951 | 4 |
| `internal/world/vanilla` | `BenchmarkR1604MonumentPlace` | 95219 | 203161 | 2 |
| `internal/world/vanilla` | `BenchmarkR1604NetherGlowstoneBlob` | 67085 | 72073 | 2 |
| `internal/world/vanilla` | `BenchmarkR1604ScatteredDesertPyramidPlace` | 309325 | 210540 | 48 |
| `internal/world/vanilla` | `BenchmarkR1604ScatteredJungleTemplePlace` | 64494 | 226765 | 144 |
| `internal/world/vanilla` | `BenchmarkR1604StructureStorePath` | 157.8 | 144 | 2 |
| `internal/world/vanilla` | `BenchmarkR1604StructureTemplateJigsaws` | 0.3091 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkR1701DecodeTextComponent` | 76.79 | 22 | 1 |
| `internal/world/vanilla` | `BenchmarkR1701GeodeExact` | 117.6 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkR1701SignTextStyle` | 22.40 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkR1701SurfaceBlockString` | 74.45 | 51 | 0 |
| `internal/world/vanilla` | `BenchmarkR1702FortressBuild` | 54235 | 77399 | 231 |
| `internal/world/vanilla` | `BenchmarkR1702FortressPost` | 27040 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkR1702MansionFoundation` | 25380 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkR1702MansionRotateBlock` | 239.8 | 336 | 2 |
| `internal/world/vanilla` | `BenchmarkR1702MonumentShell` | 30588 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkR1702SpecialBlockBuilderFill` | 81721 | 360704 | 11 |
| `internal/world/vanilla` | `BenchmarkR1703BlockStateName` | 342.9 | 128 | 2 |
| `internal/world/vanilla` | `BenchmarkR1703DecodeNBT` | 42850 | 128168 | 1235 |
| `internal/world/vanilla` | `BenchmarkR1703DecodeNBTGzip` | 54497 | 129165 | 1251 |
| `internal/world/vanilla` | `BenchmarkR1703ParseFeatureRef` | 1146 | 1524 | 9 |
| `internal/world/vanilla` | `BenchmarkR1703ParseIntProvider` | 566.4 | 264 | 4 |
| `internal/world/vanilla` | `BenchmarkR1703ParseRotationMirror` | 2.263 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkR1703PlaceOceanRuinPiece` | 7372 | 17880 | 31 |
| `internal/world/vanilla` | `BenchmarkR1703SNBTFormat` | 1402 | 480 | 23 |
| `internal/world/vanilla` | `BenchmarkR2002FillPieceBox` | 663.6 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkR2002MansionRoofs` | 12620 | 35360 | 66 |
| `internal/world/vanilla` | `BenchmarkR2002MathUtilAbsInt` | 0.2069 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkR2002NoiseRegistryHit` | 20.98 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkR2002ParsedTemplateHit` | 5.503 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkR2002PlaceStructureBlocksMaterialized` | 3377 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkR2102AquiferComputeSubstance` | 58.10 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkR2102BiomeAt` | 11.05 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkR2102CarveChunk` | 4100810 | 19414 | 257 |
| `internal/world/vanilla` | `BenchmarkR2103MsFaceSturdy` | 57.90 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkR2103PlaceCherryFoliage` | 7401 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkR2103ProcessorApplyRules` | 2369 | 48 | 2 |
| `internal/world/vanilla` | `BenchmarkR2103ProcessorMatches` | 72.60 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkR2103RuinedPortalBlackstone` | 42.53 | 134 | 0 |
| `internal/world/vanilla` | `BenchmarkR2103StrongholdCollision` | 1735 | 11008 | 54 |
| `internal/world/vanilla` | `BenchmarkR2103VegetationReplaceable` | 16.58 | 0 | 0 |
| `internal/world/vanilla` | `BenchmarkRegionWorkerAB/GenerateRegion_BatchPool` | 262417577 | 22707504 | 21602 |
| `internal/world/vanilla` | `BenchmarkRegionWorkerAB/SingleChunk_RegionPool` | 278604244 | 18160394 | 21170 |
| `internal/world/vanilla` | `BenchmarkRegionWorkerAB/SingleChunk_Serial_1Worker` | 377791945 | 75837165 | 408188 |
| `internal/world/vanilla` | `BenchmarkRouterFillChunk` | 7151528 | 9866 | 0 |
| `internal/world/vanilla` | `BenchmarkRouterSolidColumn` | 347882 | 42 | 0 |
| `internal/world/vanilla` | `BenchmarkTemplateRuleProcessor` | 10048 | 22016 | 192 |
| `pkg/gmcs` | `BenchmarkOptR802_CommandDispatchHit` | 16.13 | 0 | 0 |
| `pkg/gmcs` | `BenchmarkOptR802_CommandDispatchMiss` | 23.40 | 0 | 0 |
| `pkg/gmcs` | `BenchmarkOptR802_EventBusEmitEmpty` | 0.7282 | 0 | 0 |
| `pkg/gmcs` | `BenchmarkOptR802_EventBusEmitMove` | 7.382 | 0 | 0 |
| `pkg/gmcs` | `BenchmarkOptR802_SchedulerTickEmpty` | 0.7399 | 0 | 0 |
| `pkg/gmcs` | `BenchmarkOptR802_SchedulerTickSingleDue` | 12.00 | 0 | 0 |
| `tools/genregistries` | `BenchmarkOptR1009_MatchRegistryPrefix` | 2.065 | 0 | 0 |
| `tools/genregistries` | `BenchmarkOptR1009_ShapeKey` | 37.57 | 48 | 1 |
| `tools/genregistries` | `BenchmarkOptR1009_WriteBlockFlags` | 955816 | 438640 | 4959 |
| `tools/genregistries` | `BenchmarkOptR1009_WriteBlockShapes` | 2990153 | 1100446 | 17332 |
| `tools/genregistries` | `BenchmarkOptR1009_WriteItemComponents` | 2137658 | 654426 | 9857 |
| `tools/genregistries` | `BenchmarkOptR1009_WriteOutput` | 2731233 | 789273 | 13004 |
| `tools/genregistries` | `BenchmarkOptR1009_WritePlacementStates` | 5701655 | 715925 | 11010 |
| `tools/genregistries` | `BenchmarkOptR1009_WriteStaticIDs` | 857326 | 294738 | 4229 |
| `tools/genregistries` | `BenchmarkOptR1010_LoadAndWriteBlockLight` | 2655861 | 1333213 | 14393 |
| `tools/genregistries` | `BenchmarkOptR1010_LoadAndWriteBlockMotion` | 187023 | 134143 | 699 |
| `tools/genregistries` | `BenchmarkOptR1010_ResolveAndWriteRecipes` | 5286151 | 1379739 | 22240 |
| `tools/genregistries` | `BenchmarkOptR1010_WriteBlockPropertyStates` | 7553087 | 2057594 | 28094 |
| `tools/genregistries` | `BenchmarkOptR1010_WriteBlockStateNames` | 1389377 | 526469 | 6994 |
| `tools/genregistries` | `BenchmarkOptR1010_WriteEnchants` | 1096092 | 393583 | 5749 |
| `tools/genregistries` | `BenchmarkOptR1010_WriteWaterloggedStates` | 1360292 | 592379 | 7394 |
| `tools/genregistries` | `BenchmarkOptR1203_WriteBlockPropertyStates` | 2741377 | 591489 | 10379 |
| `tools/genregistries` | `BenchmarkOptR1203_WriteBlockStateNames` | 773644 | 293679 | 3895 |
| `tools/genregistries` | `BenchmarkOptR1203_WriteEnchants` | 759108 | 242938 | 3821 |
| `tools/genregistries` | `BenchmarkOptR1203_WritePlacementStates` | 5938817 | 715670 | 11011 |
| `tools/genregistries` | `BenchmarkOptR1203_WriteWaterloggedStates` | 1478754 | 663407 | 7141 |
| `tools/genregistries` | `BenchmarkOptR1302_ExpandItemRefs` | 3072 | 2424 | 7 |
| `tools/genregistries` | `BenchmarkOptR1302_ShapeKey` | 36.21 | 48 | 1 |
| `tools/genregistries` | `BenchmarkOptR1302_SortedKeys` | 17102 | 4864 | 1 |
| `tools/genregistries` | `BenchmarkOptR1302_TagResolverPreserveOrder` | 5975 | 4896 | 9 |
| `tools/genregistries` | `BenchmarkOptR1302_TagResolverSorted` | 6626 | 4896 | 9 |
| `tools/genregistries` | `BenchmarkOptR1302_WriteBlockShapes` | 2999344 | 1098328 | 17331 |
| `tools/mapconvert` | `BenchmarkOptR1103_BuildVanillaChunk` | 1040532 | 8272 | 55 |
| `tools/mapconvert` | `BenchmarkOptR1103_DecodeNBT` | 3418 | 8724 | 69 |
| `tools/mapconvert` | `BenchmarkOptR1103_DecodeVanillaChunk` | 209508 | 4640 | 11 |
| `tools/mapconvert` | `BenchmarkOptR1103_EncodeNBT` | 1961 | 3457 | 1 |
| `tools/mapconvert` | `BenchmarkOptR1103_EncodePalette32` | 14763 | 15904 | 107 |
| `tools/mapconvert` | `BenchmarkOptR1103_EncodePalette4` | 12757 | 3520 | 14 |
| `tools/mapconvert` | `BenchmarkOptR1103_PackIndices/4bit` | 1096 | 2048 | 1 |
| `tools/mapconvert` | `BenchmarkOptR1103_PackIndices/5bit` | 1376 | 3072 | 1 |
| `tools/mapconvert` | `BenchmarkOptR1103_SignTextNBT` | 446.6 | 616 | 13 |
| `tools/mapconvert` | `BenchmarkOptR1203_ListRegions` | 15093 | 12573 | 175 |
| `tools/mapconvert` | `BenchmarkOptR1203_ReadRegion` | 100836 | 65686 | 57 |
| `tools/mapconvert` | `BenchmarkOptR1203_WriteRegion` | 128582 | 1370 | 17 |
| `tools/mapconvert` | `BenchmarkOptR1203_ZlibCompress` | 13320 | 428 | 1 |
| `tools/mapconvert` | `BenchmarkOptR901_BuildVanillaChunk` | 1041998 | 8272 | 55 |
| `tools/mapconvert` | `BenchmarkOptR901_ConvertVanillaChunk` | 209847 | 4640 | 11 |
| `tools/mapconvert` | `BenchmarkOptR901_DecodeNBT` | 3409 | 8724 | 69 |
| `tools/mapconvert` | `BenchmarkOptR901_EncodeNBT` | 1918 | 3457 | 1 |
| `tools/mapconvert` | `BenchmarkOptR901_EncodePalette` | 12625 | 3520 | 14 |
| `tools/mapconvert` | `BenchmarkOptR901_RegionRoundTrip` | 184221 | 42260 | 48 |
| `tools/vancmp` | `BenchmarkOptR1008_DecodeChunk` | 532346 | 2038048 | 908 |
| `tools/vancmp` | `BenchmarkOptR1008_DecodeChunkBiomeAt` | 2421 | 152 | 6 |
| `tools/vancmp` | `BenchmarkOptR1008_DecodeChunkLeafDistances` | 570016 | 2038069 | 909 |
| `tools/vancmp` | `BenchmarkOptR1008_DecompressZlib` | 33057 | 67173 | 45 |
| `tools/vancmp` | `BenchmarkOptR1008_ReadRegion4Chunks` | 2686296 | 8348293 | 3701 |
| `tools/vancmp` | `BenchmarkOptR1008_ReadRegionBiomeAt` | 28630 | 1727 | 53 |

本轮相对上一版 §2.1 表新增 650 个顶层 benchmark（无移除）：

- `internal/config`（2）：`BenchmarkR2003ConfigValidate`、`BenchmarkR2003StringListUnmarshalSingle`
- `internal/item`（14）：`BenchmarkR1801AppendProfilePayload`、`BenchmarkR1801InventoryAddSplit`、`BenchmarkR1801InventoryGetSetDamage`、`BenchmarkR1801ParseProfilePayload`、`BenchmarkR2001PotDecorations`、`BenchmarkR2001SetPotDecorations`、`BenchmarkR2101BannerLayers`、`BenchmarkR2101ContainerContents`、`BenchmarkR2101WithBannerLayers`、`BenchmarkR2101WithContainerContents`、`BenchmarkR2101WithLodestoneTracker`、`BenchmarkR2101WithRawComponents`、`BenchmarkR2101WithSuspiciousStewEffects`、`BenchmarkR2101WithWritableBookPages`
- `internal/logging`（4）：`BenchmarkR2003SanitizeLogStringClean`、`BenchmarkR2003SanitizeLogStringDirty`、`BenchmarkR2003SanitizingHandlerClean`、`BenchmarkR2003TeeHandlerDiscard`
- `internal/protocol`（88）：`BenchmarkOptR1401EncodeDeclareCommands`、`BenchmarkOptR1401EncodeEntityMetadata`、`BenchmarkOptR1401EncodeInitializeWorldBorder`、`BenchmarkOptR1401NBTEncodeGzip`、`BenchmarkOptR1401NBTEncodeRaw`、`BenchmarkOptR1401ParseSetCreativeSlot`、`BenchmarkOptR1401WritePacket`、`BenchmarkR1501DecodeProfileComponent`、`BenchmarkR1501EncodeContainerSetContent`、`BenchmarkR1501EncodeLevelParticles`、`BenchmarkR1501EncodeMapItemData`、`BenchmarkR1501EncodePongResponse`、`BenchmarkR1501EncodeRecipeBookSettings`、`BenchmarkR1501EncodeSetContainerSlot`、`BenchmarkR1501EncodeSetPlayerTeam`、`BenchmarkR1501EncodeSetScore`、`BenchmarkR1501ParseContainerClick`、`BenchmarkR1501ParsePlayerPosition`、`BenchmarkR1501ParsePlayerPositionRotation`、`BenchmarkR1501ParsePlayerRotation`、`BenchmarkR1801ChatLastSeenChecksum`、`BenchmarkR1801ChatSignaturePayload`、`BenchmarkR1801EncodeBrand`、`BenchmarkR1801EncodeDecodeWaypoint`、`BenchmarkR1801EncodeRegistryData`、`BenchmarkR1801EncodeUpdateTags`、`BenchmarkR1801MarshalVelocityPlayerInfo`、`BenchmarkR1801ParseKnownPacksResponse`、`BenchmarkR1801ParseVelocityPlayerInfo`、`BenchmarkR1901CustomStatLookup`、`BenchmarkR1901EncodeAwardStatistics`、`BenchmarkR1901EncodeBossBarAdd`、`BenchmarkR1901EncodeBossBarAddString`、`BenchmarkR1901EncodeBossBarAddTranslatable`、`BenchmarkR1901EncodeBossBarHealth`、`BenchmarkR1901EncodeBossBarStyle`、`BenchmarkR1901EncodeClientboundState`、`BenchmarkR1901EncodeCookieRequest`、`BenchmarkR1901EncodeLoginDisconnect`、`BenchmarkR1901EncodeLoginSuccessWithProperties`、`BenchmarkR1901EncodeMoveVehicle`、`BenchmarkR1901EncodeMovingPistonBlockEntity`、`BenchmarkR1901EncodeOpenSignEditor`、`BenchmarkR1901EncodePlayShowDialog`、`BenchmarkR1901EncodeSetCompression`、`BenchmarkR1901EncodeSetPassengers`、`BenchmarkR1901EncodeUpdateAttributes`、`BenchmarkR1901OfflineUUID`、`BenchmarkR1901ParseCookieResponse`、`BenchmarkR1901ParseCustomClickAction`、`BenchmarkR1901ParseLoginStart`、`BenchmarkR1901ParseMoveVehicle`、`BenchmarkR1901ParseSignUpdate`、`BenchmarkR1901ValidIdentifier`、`BenchmarkR2001CFB8Encrypt1`、`BenchmarkR2001CFB8Encrypt128`、`BenchmarkR2001EncodeEncryptionRequest`、`BenchmarkR2001EncodeEntityVelocityZero`、`BenchmarkR2001EncodeExplosion`、`BenchmarkR2001EncodeMerchantOffers`、`BenchmarkR2001EncodeServerLinks`、`BenchmarkR2001EncodeSetEquipment`、`BenchmarkR2001EncodeSetTitleText`、`BenchmarkR2001EncodeSetTitlesAnimation`、`BenchmarkR2001EncodeStopSound`、`BenchmarkR2001EncodeTagQueryResponse`、`BenchmarkR2001EncodeUpdateMobEffect`、`BenchmarkR2001ParseHandshake`、`BenchmarkR2001ParseSelectTrade`、`BenchmarkR2001ParseTagQueryResponse`、`BenchmarkR2001ServerHash`、`BenchmarkR2101DecodeComponentPayloadLeaf`、`BenchmarkR2101EncodeAddEntity`、`BenchmarkR2101EncodeBlockUpdate`、`BenchmarkR2101EncodeCollect`、`BenchmarkR2101EncodeEntityDestroy`、`BenchmarkR2101EncodeEntityMetadataBool`、`BenchmarkR2101EncodeEntityMetadataByte`、`BenchmarkR2101EncodeEntityMetadataEffectParticles`、`BenchmarkR2101EncodeEntityMetadataFloat`、`BenchmarkR2101EncodeEntityMetadataItemAt`、`BenchmarkR2101EncodeEntityMetadataVarInt`、`BenchmarkR2101EncodeEntityMetadataVillagerData`、`BenchmarkR2101EncodeHurtAnimation`、`BenchmarkR2101EncodePlayerChatMessage`、`BenchmarkR2101EncodeRemoveEntities`、`BenchmarkR2101EncodeSetHeldSlot`、`BenchmarkR2101EncodeSetPlayerInventory`
- `internal/registry`（17）：`BenchmarkR1601BrewingContainerMix`、`BenchmarkR1601BrewingHasMix`、`BenchmarkR1601BrewingIsIngredient`、`BenchmarkR1601BrewingPotionMix`、`BenchmarkR1601ItemLookups`、`BenchmarkR1601ShapeBoxesKey`、`BenchmarkR1601StaticEntryName`、`BenchmarkR1601ToolMiningSpeed`、`BenchmarkR1801FireFlammability`、`BenchmarkR1801ParseRecipeResultComponents`、`BenchmarkR1801ParseRecipeResultComponentsSingle`、`BenchmarkR1901DefaultSpearWeaponProfile`、`BenchmarkR1901FuelBurnTicks`、`BenchmarkR2001FireFlammability`、`BenchmarkR2001ItemAttackDamage`、`BenchmarkR2001ItemAttackSpeed`、`BenchmarkR2001ItemCombatStat`
- `internal/server`（397）：`BenchmarkR1405BlockStateAge`、`BenchmarkR1405BlockStateWithProps`、`BenchmarkR1405BlockStateWithPropsParallel`、`BenchmarkR1405ContainsItem`、`BenchmarkR1405ElytraFallFlyingStep`、`BenchmarkR1405RegionReconcileUnchanged`、`BenchmarkR1405TickRegionsEmpty`、`BenchmarkR1406AppendEntityPositionSyncPooled`、`BenchmarkR1406EntityBucketKey`、`BenchmarkR1406EquipmentAttributeModifiersStack`、`BenchmarkR1406TickArrowsEmpty`、`BenchmarkR1406TickFallingBlocksEmpty`、`BenchmarkR1406TickItemsEmpty`、`BenchmarkR1406TickVehiclesEmpty`、`BenchmarkR1406TickXPOrbsEmpty`、`BenchmarkR1407AIWorkerCount`、`BenchmarkR1407HoglinRepellentAt`、`BenchmarkR1407MobPathBodyPassable`、`BenchmarkR1407TickMobEffectsEmpty`、`BenchmarkR1408RedstoneStateTransitions`、`BenchmarkR1408RepeaterDelay`、`BenchmarkR1408StripPrivilegedCreativeComponents`、`BenchmarkR1408StrippedLogBlockName`、`BenchmarkR1408TripwireDisarm`、`BenchmarkR1408WallVariantItem`、`BenchmarkR1409BrewingTargetPool`、`BenchmarkR1409CraftGridWithWorking`、`BenchmarkR1409FurnaceStateWithLit`、`BenchmarkR1409FurnaceTargetPool`、`BenchmarkR1409HopperProtectedBucket`、`BenchmarkR1409HopperTargetPool`、`BenchmarkR1410AdvancementEmptyConditions`、`BenchmarkR1410DefaultVanillaTimelines`、`BenchmarkR1410MSMPBatchDispatch`、`BenchmarkR1410NextTopLevelMulti`、`BenchmarkR1410ParseSimpleSNBT`、`BenchmarkR1410SplitTopLevelSingle`、`BenchmarkR1505AppendJSONNBT`、`BenchmarkR1505AppendTellrawValue`、`BenchmarkR1505BlockHardness`、`BenchmarkR1505BlockTagContains`、`BenchmarkR1505CompostChance`、`BenchmarkR1505EnchantmentCompatible`、`BenchmarkR1505EnchantmentSupported`、`BenchmarkR1505ItemInTag`、`BenchmarkR1505PotionColor`、`BenchmarkR1505RecipeMaxCrafts`、`BenchmarkR1507DatapackTagContains`、`BenchmarkR1507EncodeMerchantOffers`、`BenchmarkR1507EncodeSlotBacking`、`BenchmarkR1507LootTableRoll`、`BenchmarkR1507MapYawDirection`、`BenchmarkR1508CombatItemIDLookup`、`BenchmarkR1508EnvAttrLookup`、`BenchmarkR1508EnvFloatModifier`、`BenchmarkR1508FishingOpenWaterState`、`BenchmarkR1508FishingTreasureCandidates`、`BenchmarkR1508MobBodyEquipmentAllowed`、`BenchmarkR1508MobInteractRange`、`BenchmarkR1508PrecipCauldronState`、`BenchmarkR1509DisplayRecordUnmarshalJSON`、`BenchmarkR1509FormatStorageSNBT`、`BenchmarkR1509FormatUUIDHex`、`BenchmarkR1509NoteInstrumentID`、`BenchmarkR1509NoteInstrumentIDFromName`、`BenchmarkR1509ParseStoragePathCached`、`BenchmarkR1509PlayerJSONEncodePooled`、`BenchmarkR1509ScoreboardDisplayFromJSON`、`BenchmarkR1509ScoreboardDisplayJSON`、`BenchmarkR1510CommandByName`、`BenchmarkR1510CommandDataFull`、`BenchmarkR1510DragonNearbyPlayersEmpty`、`BenchmarkR1510FormatArmorStandPose`、`BenchmarkR1510FormatMobEquipmentEmpty`、`BenchmarkR1510LookupMobKind`、`BenchmarkR1510NormalizeFunctionID`、`BenchmarkR1510ParseFunctionFile`、`BenchmarkR1510RawCommandArgument`、`BenchmarkR1510SplitSummonFields`、`BenchmarkR1605ChatLastSeenApplyUpdateEmpty`、`BenchmarkR1605EncodeDecodeShoulderParrotRecord`、`BenchmarkR1605ExperienceLevel`、`BenchmarkR1605ExtractSignedCommandArg`、`BenchmarkR1605ValidUsername`、`BenchmarkR1606AttributeValueDefault`、`BenchmarkR1606AttributeValueWithModifiers`、`BenchmarkR1606BuildEffectParticleColors`、`BenchmarkR1606EnvironmentInBox`、`BenchmarkR1606GameRuleGetBool`、`BenchmarkR1606GameRuleGetInt`、`BenchmarkR1606GameRuleRaw`、`BenchmarkR1606TickEffectsEmpty`、`BenchmarkR1607BlockOwnSignal`、`BenchmarkR1607CauldronLevelLookup`、`BenchmarkR1607ConductorState`、`BenchmarkR1607DoorAndTrapdoorLookup`、`BenchmarkR1607FireIsFuel`、`BenchmarkR1607GoatHornSoundID`、`BenchmarkR1607IsDiodeState`、`BenchmarkR1607UseItemTableLookup`、`BenchmarkR1608AnvilMergeEnchantments`、`BenchmarkR1608EnchantLevelEmpty`、`BenchmarkR1608EnchantingResults`、`BenchmarkR1608GrindstoneMergeEnchantments`、`BenchmarkR1608GrindstoneRemoveNonCurses`、`BenchmarkR1608MeleeEnchantDamageUnenchanted`、`BenchmarkR1608QuickMoveArea`、`BenchmarkR1609CreakingHeartStateLookup`、`BenchmarkR1609DisplayMetadataPacket`、`BenchmarkR1609LeashTickEmpty`、`BenchmarkR1609PredicateJSONNumber`、`BenchmarkR1609PredicateWeatherCheck`、`BenchmarkR1609TrialSpawnerStateLookup`、`BenchmarkR1609VanillaPlayerDatItemRoundtrip`、`BenchmarkR1610CommandArgumentRemainder`、`BenchmarkR1610CommandBlockStateMatchesSpec`、`BenchmarkR1610CommandTeamMatches`、`BenchmarkR1610ParseBlockStateSpecBare`、`BenchmarkR1610ParseBlockStateSpecProps`、`BenchmarkR1610ParseCommandBlockFilter`、`BenchmarkR1610ParseCommandScoresFilter`、`BenchmarkR1610ParseDatapackRecipeJSON`、`BenchmarkR1610ParseRecipeIngredientSingle`、`BenchmarkR1610ScoreboardRangeContains`、`BenchmarkR1610TeamOptionParsers`、`BenchmarkR1610ValidateCommandPassengersList`、`BenchmarkR1704BubbleColumnRanges`、`BenchmarkR1704OpenableTableLookup`、`BenchmarkR1704PlateTableLookup`、`BenchmarkR1704RailTableLookup`、`BenchmarkR1704TargetBoxEntry`、`BenchmarkR1704TntStateCheck`、`BenchmarkR1704TripwireDirLookup`、`BenchmarkR1705CampfireStateOps`、`BenchmarkR1705CopperStateOps`、`BenchmarkR1705DripstoneSturdyTopFace`、`BenchmarkR1705LightningRodLookup`、`BenchmarkR1705SupportDropLookups`、`BenchmarkR1705TreeHelpers`、`BenchmarkR1705TreeSmallBlocksStack`、`BenchmarkR1705VineStateMask`、`BenchmarkR1705WeatherSkyBlockBits`、`BenchmarkR1706BiomeVariantLookup`、`BenchmarkR1706MobCanBreatheUnderwater`、`BenchmarkR1706MobFireFlags`、`BenchmarkR1706MobPathStateMalus`、`BenchmarkR1706RaidNearbyPlayers`、`BenchmarkR1706SpawnDueCategories`、`BenchmarkR1706StructureSiteAllowsCategory`、`BenchmarkR1706WalkPathTypeFromState`、`BenchmarkR1707DragonBreathParticlePacket`、`BenchmarkR1707DragonBreathTick`、`BenchmarkR1707DragonCrystalBeamBroadcasts`、`BenchmarkR1707DragonCrystalBeamTargetsNear`、`BenchmarkR1707EvokerFangTick`、`BenchmarkR1707PotionCloudsTick`、`BenchmarkR1707PotionDistanceSqToBox`、`BenchmarkR1707SpearSoundLookup`、`BenchmarkR1708BrushDustedOf`、`BenchmarkR1708BuildVillagerOffer`、`BenchmarkR1708ComposterLevelOf`、`BenchmarkR1708GossipKeyFromUUID`、`BenchmarkR1708GossipTotalReputation`、`BenchmarkR1708SelectVillagerTradesInto`、`BenchmarkR1708ShelfStateOf`、`BenchmarkR1708SpecialCraftingMiss`、`BenchmarkR1708VaultStateOf`、`BenchmarkR1709AdvancementComponentNBT`、`BenchmarkR1709BossBarSyncNoChange`、`BenchmarkR1709DrainDirtyStats`、`BenchmarkR1709ForceloadChunkQuery`、`BenchmarkR1709MarshalIndentNewline`、`BenchmarkR1709PaintingSupportState`、`BenchmarkR1709VanillaCriterionCompleted`、`BenchmarkR1709VanillaPlayerFilePath`、`BenchmarkR1709WorldBorderStatePacket`、`BenchmarkR1710BlockEntityToNBT`、`BenchmarkR1710BuildCommandArguments`、`BenchmarkR1710FieldsASCII`、`BenchmarkR1710IsSafePlaceResourceName`、`BenchmarkR1710ItemReplaceEntitySlot`、`BenchmarkR1710NormalizeBossBarID`、`BenchmarkR1710NormalizeSNBTValueForMacro`、`BenchmarkR1710ParseAndMutateSNBT`、`BenchmarkR1710ParseBossBarEnums`、`BenchmarkR1710ParseExecuteStoreDataValue`、`BenchmarkR1710WithinPickReach`、`BenchmarkR1803LightResendEmptyPlayers`、`BenchmarkR1803RateLimitDisabledAndEmpty`、`BenchmarkR1803RingPercentiles`、`BenchmarkR1803StatusBuildAndMarshal`、`BenchmarkR1804BrainActivityString`、`BenchmarkR1804HoldsTrident`、`BenchmarkR1804ResolveZombieTargets`、`BenchmarkR1804TamableLookup`、`BenchmarkR1804ValidateBrainSpec`、`BenchmarkR1805AxolotlHuntsKind`、`BenchmarkR1805EndermanCarriedCanSurvive`、`BenchmarkR1805FishSchoolTryJoin`、`BenchmarkR1805RavagerLeavesBitset`、`BenchmarkR1805WitherBreakableBitset`、`BenchmarkR1806DragonFindPath`、`BenchmarkR1806DragonNodesFor`、`BenchmarkR1806EndermanDefaultCarriedState`、`BenchmarkR1806FindDragonPathPoints`、`BenchmarkR1806MobEquipmentPacketAlways`、`BenchmarkR1806MobHoldsTrident`、`BenchmarkR1806RiptideSegmentDistSq`、`BenchmarkR1806SilverfishInfestedHostOf`、`BenchmarkR1808_AdvanceDriedGhastProgress`、`BenchmarkR1808_BlockSoundForState`、`BenchmarkR1808_FoodConsumeProfileFor`、`BenchmarkR1808_FrameDropStack`、`BenchmarkR1808_HeadStateWithPowered`、`BenchmarkR1808_IsHeadBlockState`、`BenchmarkR1808_IsSignalFireState`、`BenchmarkR1808_SpecialBookDisplays`、`BenchmarkR1808_ValidateOpenWindowNoWindow`、`BenchmarkR1808_WindowBlockRanges`、`BenchmarkR1809DecodeUUIDHex`、`BenchmarkR1809DialogEncodeInlineNBT`、`BenchmarkR1809DialogExpandTemplate`、`BenchmarkR1809IsBannedAndIPBanned`、`BenchmarkR1809LowerTrimASCII`、`BenchmarkR1809NormalizeIP`、`BenchmarkR1809PackFormatParse`、`BenchmarkR1809PackFormatString`、`BenchmarkR1809SanitizeBanIPReason`、`BenchmarkR1809TrimJSONSpace`、`BenchmarkR1809ZipPathHelpers`、`BenchmarkR1810CommandDataResultValue`、`BenchmarkR1810FieldsASCII`、`BenchmarkR1810Hex16AndFormatUUID`、`BenchmarkR1810NormalizeStopwatchID`、`BenchmarkR1810ParseAttributeModifierID`、`BenchmarkR1810ParseRandomRange`、`BenchmarkR1810ParseStopwatchFloatRange`、`BenchmarkR1810ParseWaypointHexColor`、`BenchmarkR1810ParseWorldBorderTimeTicks`、`BenchmarkR1810TrimAndLowerASCII`、`BenchmarkR1903CachedServerLinksPacket`、`BenchmarkR1903IsLoopbackRemoteAddr`、`BenchmarkR1903IsValidWebAdminMOTD`、`BenchmarkR1903ParseUndashedUUID`、`BenchmarkR1903PrometheusHTTPScrape`、`BenchmarkR1903QueryBasicStat`、`BenchmarkR1903QueryChallengeVerify`、`BenchmarkR1903QueryFullStat`、`BenchmarkR1903RenderPrometheusMetrics`、`BenchmarkR1903ScoreboardSlotID`、`BenchmarkR1903SplitRCONPayload`、`BenchmarkR1903ValidateStrictJSON`、`BenchmarkR1905DragonActivityString`、`BenchmarkR1905DragonAdvanceAlongPath`、`BenchmarkR1905RaiderPreyKind`、`BenchmarkR1905SenseShulkerFarTargets`、`BenchmarkR1905SlimeSizeAndDamage`、`BenchmarkR1905WitchCachedSplashPotionItemID`、`BenchmarkR1905WrapDegrees`、`BenchmarkR1906AlertPiglinGroup`、`BenchmarkR1906FireChargeCandleStateLookup`、`BenchmarkR1906PlayerStateMetadataPackets`、`BenchmarkR1906PlayerWearsGoldArmor`、`BenchmarkR1906ThrownItemIDCache`、`BenchmarkR1906TickOminousItemSpawnersEmpty`、`BenchmarkR1906TickShulkerBulletsEmpty`、`BenchmarkR1907ConcreteStateLookup`、`BenchmarkR1907CropStateLookups`、`BenchmarkR1907GlowLichenFaceAndMerge`、`BenchmarkR1907MergeFarmSimBoxes`、`BenchmarkR1907MushroomTemplate`、`BenchmarkR1907PistonAndCopperBulb`、`BenchmarkR1907SpongeAbsorbTable`、`BenchmarkR1908EndCrystalBaseState`、`BenchmarkR1908GossipTypeByID`、`BenchmarkR1908HopperCommitShared`、`BenchmarkR1908OpenableSoundGroupOf`、`BenchmarkR1908PiglinBarterEntryForRoll`、`BenchmarkR1908RespawnAnchorMeta`、`BenchmarkR1909CodeOfConductNormalizeAndSelect`、`BenchmarkR1909CommandBlockKindLookup`、`BenchmarkR1909ConsoleSeedAndHelp`、`BenchmarkR1909ForgetRareScanEmpty`、`BenchmarkR1909IdleAdvanceNoop`、`BenchmarkR1909IsHibernating`、`BenchmarkR1909ReadRegularFileBounded`、`BenchmarkR1910CommandTagMatches`、`BenchmarkR1910FieldsASCII`、`BenchmarkR1910FormatDamageApplied`、`BenchmarkR1910IsValidDatapackID`、`BenchmarkR1910ParseCommandPositionLocal`、`BenchmarkR1910ParseCommandPositionRelative`、`BenchmarkR1910SanitizeChatCommandTextClean`、`BenchmarkR1910SanitizeChatCommandTextDirty`、`BenchmarkR1910SplitCommandTokensPlain`、`BenchmarkR1910SplitCommandTokensQuoted`、`BenchmarkR2003ContainsFoldASCII`、`BenchmarkR2003FNVWriteU64`、`BenchmarkR2003FieldsASCII`、`BenchmarkR2003LowerASCIIAlreadyLower`、`BenchmarkR2004CreakingAttackCooldownFast`、`BenchmarkR2004CreakingAttackCooldownOld`、`BenchmarkR2004NautilusEnforceSaddleHomeCorner`、`BenchmarkR2004NautilusEnforceSaddleHomeCornerOld`、`BenchmarkR2004SeparateSinCosWanderAngle`、`BenchmarkR2004SincosWanderAngle`、`BenchmarkR2005CreeperAvoidFeline`、`BenchmarkR2005MobBoxHasWaterDry`、`BenchmarkR2005MobBoxHasWaterWet`、`BenchmarkR2005SkeletonStrafeStep`、`BenchmarkR2005SpiderClimbStep`、`BenchmarkR2005TargetSightRay`、`BenchmarkR2005ZombieTurtleEggScan`、`BenchmarkR2006FoxPounceScan`、`BenchmarkR2006PatrolNearVillagePOI`、`BenchmarkR2006PlayerKnockback`、`BenchmarkR2006WardenSonicBoomRange`、`BenchmarkR2006WitherBreakTargets`、`BenchmarkR2006WolfTailAngle`、`BenchmarkR2007DecoratedPotTypeID`、`BenchmarkR2007DragonEggState`、`BenchmarkR2007FieldsASCII`、`BenchmarkR2007LowerASCII`、`BenchmarkR2007LowerASCIIUpper`、`BenchmarkR2007ParsePort`、`BenchmarkR2007SeaPickleInfo`、`BenchmarkR2007SeaPickleState`、`BenchmarkR2007SoundSourceID`、`BenchmarkR2007TrimSpaceASCII`、`BenchmarkR2009AdvanceFrostWalkerIceEmpty`、`BenchmarkR2009ArrowScratchPool`、`BenchmarkR2009BubbleColumnRangeCheck`、`BenchmarkR2009ChunkPosPool`、`BenchmarkR2009ElytraFallFlyingStep`、`BenchmarkR2009ForEachTrackedCandidateBuckets`、`BenchmarkR2009FrostWalkerCandidateCells`、`BenchmarkR2010ContainerSlotEncodeScratch`、`BenchmarkR2010FluidSpreadContext`、`BenchmarkR2010HopperInsertChest`、`BenchmarkR2010LootSelectPoolLuck0`、`BenchmarkR2010RedstoneStateLookups`、`BenchmarkR2104BoatIceFlags`、`BenchmarkR2104ItemHazardAndFireResistant`、`BenchmarkR2104MinecartRailAt`、`BenchmarkR2104MobCanBreatheUnderwater`、`BenchmarkR2105_CatCollarColorForStack`、`BenchmarkR2105_MobDoorAtMiss`、`BenchmarkR2105_MobFenceGateAtMiss`、`BenchmarkR2105_MobNodeClear`、`BenchmarkR2105_MobOnStandableGround`、`BenchmarkR2105_MobSaddleEquipmentPacket`、`BenchmarkR2105_MobTrapdoorAtMiss`、`BenchmarkR2105_PickAquaticKindForBiome`、`BenchmarkR2105_PickSpawnKind`、`BenchmarkR2105_WaterBodyAt`、`BenchmarkR2106BlockBreakDenied`、`BenchmarkR2106BlockDrops`、`BenchmarkR2106BlockStateChecks`、`BenchmarkR2106BreakHasWindowHooks`、`BenchmarkR2106CauldronAnalogSignal`、`BenchmarkR2106ComparatorInfo`、`BenchmarkR2106ObserverInfo`、`BenchmarkR2106PistonIsPushable`、`BenchmarkR2106PistonMetaAndBase`、`BenchmarkR2106RepeaterInfo`、`BenchmarkR2107CropPlantReplaceable`、`BenchmarkR2107DispenserCache`、`BenchmarkR2107EndPortalFrameEyeLUT`、`BenchmarkR2107FishingWaterAndOpenWater`、`BenchmarkR2107PointedDripstoneStart`、`BenchmarkR2107SculkWaterAndKind`、`BenchmarkR2108CloneMerchantOffers`、`BenchmarkR2108EncodeMerchantOffersPacket`、`BenchmarkR2108EncodeSignBlockEntityData`、`BenchmarkR2108FurnaceSmeltLoot`、`BenchmarkR2108OrientHopperPlacement`、`BenchmarkR2108ParseSNBTFlatMap`、`BenchmarkR2108SignColorNameAndIndex`、`BenchmarkR2109AdvancementCriteriaForTrigger`、`BenchmarkR2109FormatStorageSNBT`、`BenchmarkR2109IndexAdvancementCriteria`、`BenchmarkR2109MSMPBatchDispatch`、`BenchmarkR2109SanitizeStoredStats`、`BenchmarkR2110AppendClickEvent`、`BenchmarkR2110AppendScoreComponent`、`BenchmarkR2110ArmorStandPoseIndex`、`BenchmarkR2110FormatPos3`、`BenchmarkR2110FormatSimpleItem`、`BenchmarkR2110FunctionTagArg`、`BenchmarkR2110IsExecuteSubcommand`、`BenchmarkR2110NodeMatches`、`BenchmarkR2110NormalizeSelectorType`、`BenchmarkR2110ParseCommandFloatList`、`BenchmarkR2110ParseExecuteAlignAxes`、`BenchmarkR2110ParseExecuteAnchor`、`BenchmarkR2110ParseSelectorFloatRange`、`BenchmarkR2110ResolveItemName`
- `internal/world`（41）：`BenchmarkOptR1402ChunkCopyColumn`、`BenchmarkOptR1402ChunkGetBlockState`、`BenchmarkOptR1402CollectLoadedFluids`、`BenchmarkOptR1402ComputeLocalLight`、`BenchmarkOptR1402FindPath`、`BenchmarkOptR1402FindPath3D`、`BenchmarkOptR1402LightUpdate`、`BenchmarkOptR1402SectionAt`、`BenchmarkOptR1402StorageEncodeDecode`、`BenchmarkOptR1402SurfaceBelow`、`BenchmarkR1502BlockBoxNoLoad`、`BenchmarkR1502BlockEntityAtEmpty`、`BenchmarkR1502BlockStatePositionsInRadius`、`BenchmarkR1502CollectLoadedByTableUniform`、`BenchmarkR1502DecodeCompactSection1Bit`、`BenchmarkR1502FindPath3D`、`BenchmarkR1502ReadBlockEntityItemsEmpty`、`BenchmarkR1502SurfacePathFeet`、`BenchmarkR1803DimensionLookups`、`BenchmarkR1803ParseDimension`、`BenchmarkR1803RestoreMemorySnapshotUnchanged`、`BenchmarkR1902BlockEntityFromVanilla`、`BenchmarkR1902LookupBlockEntityTypeID`、`BenchmarkR1902MergePlacedBlockEntity`、`BenchmarkR1902PrecipitationAtY`、`BenchmarkR1902SpawnGroundY`、`BenchmarkR1902TuningForLevel`、`BenchmarkR2002NoiseUtilAbs`、`BenchmarkR2002VanillaChunkSnapshot`、`BenchmarkR2008AppendBiomes`、`BenchmarkR2008CollectLoadedByTable`、`BenchmarkR2008ComputeColumn`、`BenchmarkR2008EncodeChunkPayload`、`BenchmarkR2008LightPropagateRemove`、`BenchmarkR2008LocalLightCompute`、`BenchmarkR2008ScanFlaggedBlocks`、`BenchmarkR2102ClipMove`、`BenchmarkR2102CollectLoadedFluids`、`BenchmarkR2102Collides`、`BenchmarkR2102HasLoadedFluid`、`BenchmarkR2102SurfaceBelow`
- `internal/world/vanilla`（87）：`BenchmarkOptR1403AquiferCompute`、`BenchmarkOptR1403BeardifierOffset`、`BenchmarkOptR1403BiomeColumn`、`BenchmarkOptR1403GenerateBaseChunkNether`、`BenchmarkOptR1403GenerateBaseChunkOverworld`、`BenchmarkOptR1403NoiseImproved`、`BenchmarkOptR1404ApplyTemplateRules`、`BenchmarkOptR1404ChunkBiomeSet`、`BenchmarkOptR1404LootEval`、`BenchmarkOptR1404LootTagItems`、`BenchmarkOptR1404ParseSimpleBlockState`、`BenchmarkOptR1404RotateSurfaceBlock`、`BenchmarkOptR1404WithWaterlogged`、`BenchmarkR1503BaseChunkCacheGet`、`BenchmarkR1503BeardifierOffset`、`BenchmarkR1503BuildSurface`、`BenchmarkR1503FuzzyBiomeAt`、`BenchmarkR1503ImprovedNoise`、`BenchmarkR1503ImprovedNoiseSmeared`、`BenchmarkR1503NormalNoise`、`BenchmarkR1503SimplexValue2D`、`BenchmarkR1503SimplexValue3D`、`BenchmarkR1504BuildMineshaft`、`BenchmarkR1504BuildStronghold`、`BenchmarkR1504FinishTreePlacement`、`BenchmarkR1504MaxPoolHeight`、`BenchmarkR1504ShuffledPoolElements`、`BenchmarkR1602ChunkSamplerBuildGrid`、`BenchmarkR1602ChunkSamplerDensity`、`BenchmarkR1602DensityEvaluate`、`BenchmarkR1602ImprovedNoise`、`BenchmarkR1602ImprovedNoiseSmeared`、`BenchmarkR1602LegacyRandomNextIntBounded`、`BenchmarkR1602NormalNoiseValue`、`BenchmarkR1602PositionalAtDouble`、`BenchmarkR1602RouterFinalDensity`、`BenchmarkR1602SampleAndLerpBlendXYZ`、`BenchmarkR1602XoroshiroNextInt`、`BenchmarkR1602XoroshiroNextLong`、`BenchmarkR1603DesertWell`、`BenchmarkR1603EndIsland`、`BenchmarkR1603HasAirExposure`、`BenchmarkR1603MushroomLight`、`BenchmarkR1603PlaceOre`、`BenchmarkR1603SurfaceSteep`、`BenchmarkR1604DripstoneCluster`、`BenchmarkR1604MonumentLayout`、`BenchmarkR1604MonumentPlace`、`BenchmarkR1604NetherGlowstoneBlob`、`BenchmarkR1604ScatteredDesertPyramidPlace`、`BenchmarkR1604ScatteredJungleTemplePlace`、`BenchmarkR1604StructureStorePath`、`BenchmarkR1604StructureTemplateJigsaws`、`BenchmarkR1701DecodeTextComponent`、`BenchmarkR1701GeodeExact`、`BenchmarkR1701SignTextStyle`、`BenchmarkR1701SurfaceBlockString`、`BenchmarkR1702FortressBuild`、`BenchmarkR1702FortressPost`、`BenchmarkR1702MansionFoundation`、`BenchmarkR1702MansionRotateBlock`、`BenchmarkR1702MonumentShell`、`BenchmarkR1702SpecialBlockBuilderFill`、`BenchmarkR1703BlockStateName`、`BenchmarkR1703DecodeNBT`、`BenchmarkR1703DecodeNBTGzip`、`BenchmarkR1703ParseFeatureRef`、`BenchmarkR1703ParseIntProvider`、`BenchmarkR1703ParseRotationMirror`、`BenchmarkR1703PlaceOceanRuinPiece`、`BenchmarkR1703SNBTFormat`、`BenchmarkR2002FillPieceBox`、`BenchmarkR2002MansionRoofs`、`BenchmarkR2002MathUtilAbsInt`、`BenchmarkR2002NoiseRegistryHit`、`BenchmarkR2002ParsedTemplateHit`、`BenchmarkR2002PlaceStructureBlocksMaterialized`、`BenchmarkR2102AquiferComputeSubstance`、`BenchmarkR2102BiomeAt`、`BenchmarkR2102CarveChunk`、`BenchmarkR2103MsFaceSturdy`、`BenchmarkR2103PlaceCherryFoliage`、`BenchmarkR2103ProcessorApplyRules`、`BenchmarkR2103ProcessorMatches`、`BenchmarkR2103RuinedPortalBlackstone`、`BenchmarkR2103StrongholdCollision`、`BenchmarkR2103VegetationReplaceable`
### 2.2 端到端三档内存 × 环境 × 玩家矩阵（2027-01-02）

环境与口径见 §1.3。表中 `join` 为成功进入世界数/请求数；`join p95` 来自
客户端记录的进入世界耗时 p95；Tick 指标为服务器 `/debug/metrics` 采样峰值；
RSS 为 1 秒采样峰值，CPU 峰值/均值为进程区间采样（100% = 1 逻辑核）。
本轮矩阵脚本在每个场景的临时配置中显式关闭 `connection_rate_limit`
（loopback 客户端共享同一 IP），因此 45 个场景均完整进入（最高 500/500）。

#### 1c1g（GOMAXPROCS=1, memory_limit_mib=1024）

| 档位 | 玩家 | join | join p95 | Tick P50 | P95 | P99 | 最大帧 | >50ms | 峰值 RSS | CPU 峰/均 | 发送区块 | fill max |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| low | 10 | 10/10 | 227ms | 0.18 ms | 1.32 ms | 11.52 ms | 4072.02 ms | 1 | 223 MiB | 101.2/98.7% | 2056 | 5887.50 ms |
| low | 50 | 50/50 | 271ms | 0.28 ms | 0.90 ms | 12.13 ms | 4360.11 ms | 1 | 235 MiB | 100.4/95.5% | 8509 | 11206.15 ms |
| low | 100 | 100/100 | 259ms | 0.40 ms | 11.91 ms | 13.45 ms | 4714.71 ms | 1 | 251 MiB | 100.4/92.2% | 17146 | 14021.32 ms |
| low | 300 | 300/300 | 308ms | 1.36 ms | 17.57 ms | 44.54 ms | 5211.14 ms | 8 | 343 MiB | 99.8/85.5% | 35294 | 15504.09 ms |
| low | 500 | 500/500 | 641ms | 3.04 ms | 60.90 ms | 179.74 ms | 7354.14 ms | 70 | 536 MiB | 99.7/82.8% | 44321 | 13894.48 ms |
| mid | 10 | 10/10 | 222ms | 0.44 ms | 1.81 ms | 11.64 ms | 3968.00 ms | 1 | 365 MiB | 101.1/98.7% | 4892 | 4497.16 ms |
| mid | 50 | 50/50 | 264ms | 0.50 ms | 23.07 ms | 23.07 ms | 4058.68 ms | 1 | 363 MiB | 100.6/95.7% | 21120 | 4652.81 ms |
| mid | 100 | 100/100 | 257ms | 0.64 ms | 2.66 ms | 13.23 ms | 4188.95 ms | 1 | 398 MiB | 100.7/92.1% | 40633 | 5201.79 ms |
| mid | 300 | 300/300 | 278ms | 1.48 ms | 24.53 ms | 69.54 ms | 4317.32 ms | 19 | 445 MiB | 99.6/85.9% | 73620 | 6002.24 ms |
| mid | 500 | 500/500 | 700ms | 3.15 ms | 141.80 ms | 363.15 ms | 7810.42 ms | 105 | 590 MiB | 99.7/82.5% | 74954 | 10868.55 ms |
| high | 10 | 10/10 | 242ms | 0.64 ms | 2.72 ms | 2.72 ms | 3710.79 ms | 1 | 464 MiB | 101.0/46.5% | 5144 | 2900.00 ms |
| high | 50 | 50/50 | 269ms | 0.84 ms | 3.04 ms | 12.69 ms | 3839.00 ms | 1 | 537 MiB | 100.3/63.2% | 26912 | 3117.18 ms |
| high | 100 | 100/100 | 261ms | 1.02 ms | 3.15 ms | 14.41 ms | 3856.92 ms | 1 | 573 MiB | 100.4/65.7% | 53338 | 3420.41 ms |
| high | 300 | 300/300 | 262ms | 1.72 ms | 19.17 ms | 69.59 ms | 4865.85 ms | 17 | 591 MiB | 99.3/85.7% | 124801 | 3558.04 ms |
| high | 500 | 500/500 | 621ms | 3.19 ms | 64.60 ms | 212.83 ms | 6245.05 ms | 63 | 721 MiB | 99.7/82.5% | 140557 | 5678.19 ms |

#### 4c4g（GOMAXPROCS=4, memory_limit_mib=4096）

| 档位 | 玩家 | join | join p95 | Tick P50 | P95 | P99 | 最大帧 | >50ms | 峰值 RSS | CPU 峰/均 | 发送区块 | fill max |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| low | 10 | 10/10 | 9ms | 0.30 ms | 1.13 ms | 2.22 ms | 1609.95 ms | 1 | 312 MiB | 315.1/241.0% | 4045 | 3467.23 ms |
| low | 50 | 50/50 | 9ms | 0.49 ms | 1.36 ms | 8.09 ms | 1705.80 ms | 1 | 326 MiB | 333.0/246.3% | 18953 | 3384.05 ms |
| low | 100 | 100/100 | 5ms | 0.64 ms | 1.60 ms | 3.11 ms | 1749.30 ms | 1 | 346 MiB | 331.1/249.4% | 37066 | 3553.81 ms |
| low | 300 | 300/300 | 8ms | 1.77 ms | 3.30 ms | 13.65 ms | 1724.54 ms | 1 | 452 MiB | 340.2/281.4% | 100167 | 3924.74 ms |
| low | 500 | 500/500 | 17ms | 3.89 ms | 11.77 ms | 36.26 ms | 1742.14 ms | 8 | 609 MiB | 359.3/327.1% | 201475 | 4460.01 ms |
| mid | 10 | 10/10 | 4ms | 0.68 ms | 1.70 ms | 3.39 ms | 1554.32 ms | 1 | 489 MiB | 308.2/79.1% | 5378 | 1918.82 ms |
| mid | 50 | 50/50 | 4ms | 0.91 ms | 1.90 ms | 3.59 ms | 1628.30 ms | 1 | 536 MiB | 322.1/120.4% | 27972 | 2227.12 ms |
| mid | 100 | 100/100 | 6ms | 1.01 ms | 2.10 ms | 3.82 ms | 1596.25 ms | 1 | 545 MiB | 316.1/160.1% | 55612 | 2222.70 ms |
| mid | 300 | 300/300 | 6ms | 2.19 ms | 3.87 ms | 6.21 ms | 1664.91 ms | 1 | 654 MiB | 314.1/269.7% | 164558 | 2223.50 ms |
| mid | 500 | 500/500 | 15ms | 4.20 ms | 9.54 ms | 28.42 ms | 1669.17 ms | 1 | 782 MiB | 365.7/328.7% | 285939 | 2379.63 ms |
| high | 10 | 10/10 | 5ms | 0.71 ms | 1.68 ms | 3.53 ms | 1535.40 ms | 1 | 571 MiB | 301.2/51.6% | 5331 | 1966.63 ms |
| high | 50 | 50/50 | 5ms | 0.81 ms | 2.11 ms | 3.81 ms | 1628.36 ms | 1 | 583 MiB | 319.1/75.5% | 28244 | 2222.74 ms |
| high | 100 | 100/100 | 4ms | 1.00 ms | 2.39 ms | 3.83 ms | 1611.38 ms | 1 | 643 MiB | 318.1/85.1% | 56585 | 2375.32 ms |
| high | 300 | 300/300 | 5ms | 2.45 ms | 4.19 ms | 5.88 ms | 1617.57 ms | 1 | 742 MiB | 317.1/165.4% | 171299 | 2267.86 ms |
| high | 500 | 500/500 | 11ms | 4.73 ms | 11.96 ms | 23.24 ms | 1667.81 ms | 1 | 931 MiB | 365.7/246.6% | 311600 | 2372.32 ms |

#### full（GOMAXPROCS=20, memory_limit_mib=0）

| 档位 | 玩家 | join | join p95 | Tick P50 | P95 | P99 | 最大帧 | >50ms | 峰值 RSS | CPU 峰/均 | 发送区块 | fill max |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| low | 10 | 10/10 | 1ms | 0.44 ms | 1.19 ms | 1.88 ms | 1615.99 ms | 1 | 351 MiB | 492.6/347.0% | 4653 | 2537.19 ms |
| low | 50 | 50/50 | 1ms | 0.53 ms | 1.53 ms | 2.27 ms | 1593.59 ms | 1 | 388 MiB | 526.2/367.5% | 21063 | 3167.95 ms |
| low | 100 | 100/100 | 1ms | 0.72 ms | 1.68 ms | 2.52 ms | 1599.78 ms | 1 | 402 MiB | 515.5/376.9% | 41830 | 3026.39 ms |
| low | 300 | 300/300 | 3ms | 2.20 ms | 3.72 ms | 6.69 ms | 1607.32 ms | 1 | 413 MiB | 523.4/446.5% | 112609 | 3199.48 ms |
| low | 500 | 500/500 | 6ms | 4.94 ms | 9.43 ms | 12.80 ms | 1675.59 ms | 1 | 413 MiB | 637.8/580.2% | 217972 | 4184.16 ms |
| mid | 10 | 10/10 | 1ms | 0.66 ms | 1.80 ms | 3.44 ms | 1548.34 ms | 1 | 508 MiB | 478.7/85.0% | 5346 | 2061.74 ms |
| mid | 50 | 50/50 | 1ms | 0.84 ms | 2.20 ms | 3.86 ms | 1605.24 ms | 1 | 599 MiB | 544.4/128.7% | 27964 | 2157.17 ms |
| mid | 100 | 100/100 | 1ms | 1.21 ms | 2.36 ms | 4.15 ms | 1630.12 ms | 1 | 654 MiB | 551.4/150.1% | 56344 | 2211.74 ms |
| mid | 300 | 300/300 | 2ms | 2.68 ms | 4.62 ms | 6.16 ms | 1697.34 ms | 1 | 784 MiB | 527.5/285.5% | 170365 | 2157.39 ms |
| mid | 500 | 500/500 | 7ms | 6.16 ms | 11.07 ms | 14.25 ms | 1783.57 ms | 1 | 1022 MiB | 720.1/552.5% | 301538 | 2355.65 ms |
| high | 10 | 10/10 | 1ms | 0.69 ms | 1.88 ms | 3.97 ms | 1591.69 ms | 1 | 625 MiB | 514.5/56.9% | 5207 | 1913.33 ms |
| high | 50 | 50/50 | 1ms | 0.84 ms | 2.42 ms | 3.91 ms | 1654.13 ms | 1 | 712 MiB | 682.0/83.3% | 28066 | 2211.68 ms |
| high | 100 | 100/100 | 1ms | 1.08 ms | 2.61 ms | 4.61 ms | 1662.77 ms | 1 | 768 MiB | 671.4/100.3% | 56767 | 2108.08 ms |
| high | 300 | 300/300 | 2ms | 2.65 ms | 4.92 ms | 6.87 ms | 1647.44 ms | 1 | 884 MiB | 658.2/219.7% | 174781 | 2155.92 ms |
| high | 500 | 500/500 | 12ms | 5.96 ms | 12.63 ms | 21.79 ms | 1870.57 ms | 1 | 1056 MiB | 703.0/338.8% | 316678 | 2355.37 ms |

#### 结果说明与限制

- **全部场景**：45 个场景均完整进入（无失败客户端），`join p95` 范围
  1–700 ms；所有场景均记录到至少 1 次 >50 ms Tick，最大帧 1.54–7.81 s。
  每个场景的 60–90 秒窗口从启动后的初始区块流送阶段开始，表中最大帧与
  超时次数包含该阶段，不等同于稳定态 Tick 分布。
- **1c1g（单核）**：全部 15 个场景完整进入；`join p95` 222–700 ms，
  CPU 峰值 99.3%–101.2%，平均 46.5%–98.7%，峰值 RSS 223–721 MiB。
  10/50/100 人各档均只有 1 次 >50 ms Tick，P99 分别为 2.72–11.64 /
  12.13–23.07 / 13.23–14.41 ms；300 人 P99 44.54/69.54/69.59 ms，
  >50 ms 8/19/17 次；500 人 P99 179.74/363.15/212.83 ms，>50 ms
  70/105/63 次，最大帧 6.25–7.81 s。
- **4c4g（4 核）**：全部 15 个场景完整进入；`join p95` 4–17 ms，
  CPU 峰值 301.2%–365.7%（平均 51.6%–328.7%），峰值 RSS 312–931 MiB。
  10/50/100/300/500 人 P99 分别落在 2.22–3.53 / 3.59–8.09 /
  3.11–3.83 / 5.88–13.65 / 23.24–36.26 ms；仅 `low` 500 人出现 8 次
  >50 ms，其余场景均为 1 次，最大帧 1.54–1.75 s。
- **full（20 核）**：全部 15 个场景完整进入；`join p95` 1–12 ms，
  每档均记录 1 次 >50 ms Tick，最大帧 1.55–1.87 s。10/50/100 人 P99
  1.88–4.61 ms，300 人 P99 6.16–6.87 ms，500 人 P99 12.80/14.25/21.79 ms。
  峰值 RSS 351–1056 MiB，CPU 峰值 478.7%–720.1%（20 核的 23.9%–36.0%），
  平均 56.9%–580.2%。`high` 在 10–500 人平均 CPU 均低于同人数 `mid`
  （10 人 56.9% vs 85.0%，50 人 83.3% vs 128.7%，100 人 100.3% vs 150.1%，
  300 人 219.7% vs 285.5%，500 人 338.8% vs 552.5%）；峰值 CPU 在 10–300 人
  高于 `mid`（10 人 514.5% vs 478.7%，50 人 682.0% vs 544.4%，100 人
  671.4% vs 551.4%，300 人 658.2% vs 527.5%），500 人低于 `mid`
  （703.0% vs 720.1%）；本轮未单独 profile 归因，不能据此断言具体机制。
  与 §2.3 官方旧数据量级方向一致，但官方数据较旧且采样窗口不对称，
  不能与本次结果做严格同口径 A/B。
- `1c1g` / `4c4g` 是 `GOMAXPROCS` + `memory_limit_mib` 的进程内模拟，不是
  真实虚拟机或 cgroup 内存硬限制；RSS 为 1 秒采样，可能低估瞬时峰值。所有
  场景均为全新世界、60–90 秒 loopback 短测，不代表真实客户端渲染、真实网络/
  磁盘或长时间 soak。表中 Tick P50/P95/P99 是负载期间采样的滚动 1024 帧
  分位数峰值（保守取最大），不宜与其他口径数字直接严格 A/B；原始采样见
  `logs/perf-matrix/<env>_<mode>_<players>/`。
### 2.3 官方服务器对照（2026-12-12）

> 本节保留 2026-12-12 与官方 1.21.11 服务端的同机对照数据。**2027-01-02
> 未重新下载/启动官方服务端，以下为旧数据引用，不是本轮复测**；[README.md](README.md)
> 只摘录结论。2027-01-02 的 gmcs 最新数据见 §2.1/§2.2。

#### 环境

- Linux amd64，i7-12700F（20 逻辑核），32 GiB 内存，Go 1.27.5；
- gmcs：全新世界，种子 `12345`，`view_distance=10`、`max_players=400`、
  `max_connections=512`、high 内存模式、`max_mobs=0`、创造模式、和平难度；
- 官方：Minecraft Java Edition 1.21.11 官方服务端（无插件），Java 21，
  `-Xms4G -Xmx4G`；`view-distance=10`、`simulation-distance=10`、
  `max-players=400`、`online-mode=false`、创造模式、和平难度、
  `spawn-monsters=false`、`generate-structures=true`、`max-tick-time=-1`；
- 两边均从全新世界启动；结构开启；gmcs 的 `max_mobs=0` 与官方
  `spawn-monsters=false` 均用于关闭自然生物干扰。

#### 压测方法

使用仓库内的 `cmd/gmcsload` 客户端，在 loopback 上模拟：

```bash
go build -o /tmp/gmcs ./cmd/gmcs
go build -o /tmp/gmcsload ./cmd/gmcsload
/tmp/gmcsload -addr <地址> -players 100 -duration 40s -ramp 20ms \
  -move-interval 50ms -move-radius 256 -speed 5.6
```

（`-random-move` 目前默认为开：每个客户端按序号均匀分布出发方向，在半径内随机
换向；需要复现早期“沿 +X 直线”的数据时显式加 `-random-move=false`。）

- 每 50 ms 一个移动包，随机游走半径 256 格，所有客户端集中在出生点
  附近，是实体广播的同屏压力场景；
- 100 / 300 两组各自使用全新世界；客户端全部进入后持续运动 40 s；
- CPU：每 0.5 s 读取 `/proc/<pid>/stat` 的 utime+stime 计算区间占用，
  **100% = 1 个逻辑核**；RSS 读取 `/proc/<pid>/status` 的 `VmRSS`；
- gmcs Tick：`GET /debug/metrics` 的最近 1024 帧 P50/P95/P99 与最大帧；
- 官方 Tick：每 2 s 通过 RCON 执行 `/tick query`，记录最后可用样本。
  300 人负载约 8.5 s 后 RCON 查询开始超时，后续只剩服务端日志；
- “加入世界 p95”来自压测客户端自身记录，不是服务端 tick 指标。

#### 100 名玩家

| 指标 | gmcs | 官方 1.21.11 |
| --- | ---: | ---: |
| 成功进入 | 100 / 100 | 100 / 100 |
| 加入世界 p95 | **2 ms** | 2,525 ms |
| Tick P50 / P95 / P99 | **2.08 / 6.71 / 9.94 ms** | 22.6 / 27.1 / 31.8 ms |
| 单帧最大 Tick | **14.87 ms** | 未取得 |
| CPU 平均 / 峰值 | **323.9% / 785.5%** | 532.9% / 1,291.1% |
| 峰值 RSS | **1,290,084 KiB（1.23 GiB）** | 3,744,824 KiB（3.57 GiB） |
| loopback 流量 | 3,720 MiB | 1,255 MiB |

官方 `/tick` 最后样本在负载约 38 s 时取得，平均 22.9 ms；
100 人下官方未出现 “Can't keep up”。

#### 300 名玩家（同屏压力）

| 指标 | gmcs | 官方 1.21.11 |
| --- | ---: | ---: |
| 成功进入 | 300 / 300 | 300 / 300 |
| 加入世界 p95 | **4 ms** | 2,355 ms |
| Tick P50 / P95 / P99 | **4.09 / 17.60 / 28.61 ms** | 14.2 / 123.7 / 253.2 ms（最后可用样本） |
| 单帧最大 Tick | **55.45 ms** | 未取得 |
| >50 ms Tick | **1 次 / 40 s** | 未取得 |
| CPU 平均 / 峰值 | 491.7% / **861.5%** | 485.8% / 1,346.8% |
| 峰值 RSS | **1,453,740 KiB（1.39 GiB）** | 3,904,020 KiB（3.72 GiB） |
| loopback 流量 | 13,317 MiB | 1,253 MiB |
| 服务端落后 | **0 次** | 日志：40 tick（2.045 s），随后 386 tick |

官方 300 人的最后可用 `/tick` 样本在负载约 8.5 s 取得（平均 27.0 ms）；
之后 `/tick query` 超时，服务端日志在 40 s 附近记录
`Running 2045ms or 40 ticks behind`。因此官方的 P99 数字**很可能是
乐观值**，不能理解为它只比 gmcs 差一个固定倍数；这是官方主线程在
同屏压力下失去响应能力的证据。

#### 10 玩家低配模拟（gmcs）

`GOMAXPROCS=2`、`memory_mode=low`（400 MiB Go 软上限）、
`view_distance=10`、`max_mobs=0`、60 秒：

| 指标 | 结果 |
| --- | ---: |
| 成功进入 | **10 / 10** |
| Tick P50 / P95 / P99 | 0.79 / 1.68 / **2.50 ms** |
| 单帧最大 Tick | **31.53 ms** |
| Tick 超时（>50 ms） | **0 次 / 60 s** |
| 峰值 RSS | **417,876 KiB（408 MiB）** |
| CPU 峰值 | 115%（2 核的 57.5%） |

#### 结论与限制

- 100 人：gmcs 的 tick 延迟、内存和加入耗时明显更低；官方仍可运行。
- 300 人：gmcs 保持 P99 约 29 ms、40 秒内 1 次超过 50 ms；官方最后
  可用样本 P99 253 ms，随后主线程忙到查询超时并落后 40 tick。
- 300 人平均 CPU 接近（约 490%），gmcs 的主要优势是更平滑的 tick、
  更低峰值 CPU 和约 1/2.7 的 RSS；不能声称所有指标都更低。
- gmcs 的 loopback 流量更高：玩家移动使用完整 Entity Position Sync，
  官方对小位移使用更紧凑的移动包；流量列不能解读为 gmcs 网络效率更高。
- 这些是服务端 loopback 压测，不是真实客户端渲染、真实公网或长时间
  soak；没有与原版逐客户端画面/实体状态对拍。官方在 300 人下失去可
  查询的 Tick 指标，因此 300 人 P99 的采样窗口并不完全对称。


### 2.4 世界生成器与官方 1.21.11 区块生成对照（2026-12-15）

> 本节是 2026-12-15 在合并至 `639541f` 后的代码上的实测记录；**2027-01-02
> 未在同一口径下重新启动官方 1.21.11 复跑，以下为旧数据引用**。2027-01-02
> 当前代码的全量微基准见 §2.1；优化明细见
> [PERFORMANCE_HISTORY.md §3.83](PERFORMANCE_HISTORY.md#383-世界生成器深度优化2026-12-15)。

#### 环境与口径

- 机器：Linux amd64，13th Gen Intel(R) Core(TM) i7-13700HX（24 逻辑核），Go 1.27.1；
- 官方参考：Minecraft Java Edition 1.21.11（`net.minecraft.server.Main --nogui`），
  OpenJDK 25，`-Xms2G -Xmx4G`，`level-seed=4321`、`generate-structures=true`、
  `online-mode=false`、`view-distance=10`、`simulation-distance=10`、
  `max-tick-time=-1`；使用热 JIT 后的 `forceload add` + `save-all flush` 计时；
- gmcs：同机、同种子 `4321`、默认开启结构（`structuresEnabled=true`）；
  微基准使用 `-benchtime=30x -count=3` 取中位数，区块冷预取（49 / 256 块）为
  `-benchtime=1x` 单次观测（受笔记本睿频波动影响）。

复现命令：

```bash
go test ./internal/world/vanilla -run '^$' \
  -bench 'BenchmarkBiomeTreeQuery|BenchmarkGenerateBaseChunk$|BenchmarkGenerateChunkSequential$|BenchmarkGenerateChunkSequentialNoStructures$' \
  -benchtime=30x -count=3 -benchmem

go test ./internal/world -run '^$' \
  -bench 'BenchmarkWorldPrefetchDimensions|BenchmarkWorldPrefetchHighPerformance|BenchmarkWorldPrefetch256' \
  -benchtime=1x -benchmem
```

#### 与官方 1.21.11 区块生成吞吐对照（主世界、seed 4321、开启结构）

| 场景 | 官方 1.21.11（热 JIT） | gmcs 改动前（同机） | gmcs 改动后（Low 档） | gmcs 改动后（High 档） |
| --- | ---: | ---: | ---: | ---: |
| 16×16（256 区块 + Flush，坐标 `100..115`） | 7,339 ms（34.9 chunks/s） | 未取得 | **2,850 ms（89.8 chunks/s）** | **1,197 ms（213.7 chunks/s）** |
| 其中纯生成耗时（不含 Flush） | 未取得 | 未取得 | 2,742 ms | 1,084 ms |
| 7×7（49 区块冷生成） | 2,654 ms（18.5 chunks/s，含 save） | 3,040 ms（16.1 chunks/s，Low）<br>865 ms（56.6 chunks/s，High） | **405 ms（120.9 chunks/s）** | **212 ms（230.2 chunks/s）** |

#### 微基准与全维度 7×7 预取（同机前后对照，当时记录）

| Benchmark | 改动前 | 改动后 | 内存 / 分配变化 |
| --- | ---: | ---: | --- |
| `BenchmarkGenerateChunkSequential`（30x 中位数） | 127.76 ms/op | **18.76 ms/op**（18.44–19.55 ms） | 21.98 MB → **5.14 MB/op**（−76.6%），9,051 → **3,304 allocs** |
| `BenchmarkGenerateChunkSequentialNoStructures`（30x 中位数） | 63.01 ms/op | **17.90 ms/op**（17.89–18.82 ms） | 15.14 MB → **5.26 MB/op**（−65.3%） |
| `BenchmarkGenerateBaseChunk`（30x 中位数） | 20.66 ms/op | **6.27 ms/op**（6.07–6.32 ms） | 2.63 MB → **359 KB/op**（−86.4%） |
| `BenchmarkBiomeTreeQuery/tree`（纯随机 6D 点，中位数） | 10,354 ns/op | **1,208 ns/op**（1,159–2,847 ns） | 0 B/op，0 allocs |
| `BenchmarkWorldPrefetchDimensions/overworld`（49 块，Low） | 3,040 ms（16.1 chunks/s） | **405 ms（120.9 chunks/s）** | 819 MB → **205 MB**，2.26M → **193k allocs** |
| `BenchmarkWorldPrefetchHighPerformance/overworld`（49 块，High） | 865 ms（56.6 chunks/s） | **212 ms（230.2 chunks/s）** | 535 MB → **159 MB**，2.08M → **104k allocs** |
| `BenchmarkWorldPrefetchDimensions/nether`（49 块，Low） | 501 ms（97.8 chunks/s） | **375 ms（130.5 chunks/s）** | 632 MB → **327 MB** |
| `BenchmarkWorldPrefetchHighPerformance/nether`（49 块，High） | 未取得 | **171 ms（285.5 chunks/s）** | 204 MB |
| `BenchmarkWorldPrefetchDimensions/end`（49 块，Low） | 205 ms（238.9 chunks/s） | **127 ms（385.5 chunks/s）** | 84.7 MB → **64.5 MB** |
| `BenchmarkWorldPrefetchHighPerformance/end`（49 块，High） | 未取得 | **57 ms（854.5 chunks/s）** | 60.7 MB |

说明与限制：

- 官方 1.21.11 的 `forceload 16×16 + save-all flush` 同时生成周围边界
  proto-chunk 并以 Anvil NBT 格式写盘，而 `BenchmarkWorldPrefetch256` 使用
  gmcs 的 5×5 基础地形 / 3×3 地物邻域与 v13 `.mca` 存储格式；两者端到端
  口径接近但磁盘格式与边界阶段不完全等价。
- 49 / 256 块预取为单次 `-benchtime=1x` 观测，受 CPU 睿频与系统负载影响，
  仅用于同机量级对比；本轮未重跑 100/300 人 loopback 压测。


## 3. 算法说明

> 本节描述当前代码的关键性能算法与约束；具体优化过程与历史前后数据见
> [PERFORMANCE_HISTORY.md](PERFORMANCE_HISTORY.md)。

### 3.1 内存档位与并发缩放

- `low` / `mid` / `high` 三档只调整 Go 软内存上限、预生成 worker 数、区块
  内部 3×3/5×5 并行会话数、预取队列、区块帧缓存与群系采样缓存容量；
  不改变方块、协议或游戏规则。完整档位参数与优先级（`GOMEMLIMIT` >
  `memory_limit_mib` > 模式默认上限）见
  [CONFIG_AND_TOOLS.md §1.1.1](CONFIG_AND_TOOLS.md#111-内存模式memory_mode--memory_limit_mib)。
- worker 数受逻辑 CPU 数约束：`GOMAXPROCS≤2` 时预生成 worker 与区块内部
  生成为 1，`≤4` 为 2；更多核心才放大并行度，避免低核数与 Tick/GC 抢核。
- 登录/冷启动批量：`World.Prefetch`/`PrefetchPriority` 一次登记整批位置
  （一次加锁），`registerLoadedChunkBlocks` 每 tick 最多处理 16 个新加载
  区块，其余放回队列，避免一次加载数百区块让 Tick 线程连续扫描 section。
- `generateChunk` 的并发只影响执行调度，同一确定性算法输出；三档生成世界
  逐方块一致（测试覆盖）。

### 3.2 Tick 路径

- **随机刻 section 抽样**：草方块/作物/藤蔓/洞穴藤蔓/甘蔗/菌岩等按原版
  “每个 section 3 个随机位置”抽样；section 注册表保存区块指针，每 section
  只取一次读锁，每 10 tick 重建合并包围盒粗筛，替代“每 section × 每玩家”
  的距离比较。
- **稀有方块扫描缓存**：铁傀儡搭建（3×3 区块）与鸣骇者心脏（5×5 区块）
  按区块 revision 缓存扫描结果（`internal/server/rare_scan.go`）。
- **Tick 线程不生成区块**：巡逻队、袭击波次、唤魔者尖牙、闪电落点只在
  已加载区块取点（`GroundYLoaded`/`BlockAtNoLoad`）；巡逻生成遵守
  `max_mobs=0` 门槛。
- **共享压缩**：同一帧对所有观察者字节相同的 Block Update / Light Update
  只做一次 zlib，再共享给各会话入队。
- **随机数**：`nextRandom` 使用单次 `atomic.Add`，保持与原 CAS 重试相同的
  counter 序列。
- **生物 AI 查询**：tick 内按需构建 `mobQueryIndex`（kind/猎物/敌对等分桶，
  跨 tick 复用），目标选择与繁殖配对使用平方距离和同 kind 桶；环境方块
  （冻结/甜浆果/炼药锅/唱片机/海龟蛋）一次扫描合并，不再重复扫描碰撞盒。
- **流体与寻路**：流体状态预计算表 + `fluidHeightForBox` 按列批量读取；
  3D A* 复用 `sync.Pool` 临时表、`FindPath3DCheckerInto` 避免闭包、
  `PathBuf` 复用路径切片。
- **实体与广播**：实体跟踪使用存活直接索引、平方距离与会员判定位图；
  玩家位置/附近生物动画走可聚合写路径（见 §3.5）。

### 3.3 世界生成算法

- **群系 6D 参数查询**：64 字节单缓存行节点的 6 叉 7D 最小周长 R-树替换
  二叉 k-d 树；缓存 `lastLeaf`、L1 直接映射缓存、2D 气候列缓存（主世界
  5 维、下界 6 维免随 Y 重算）、`FuzzyBiomeAt` 8 角点抖动缓存与位掩码取模；
  查询结果由 `TestBiomeTreeQueryWithHintMatchesBruteForce` 与旧实现对比。
- **要塞同心环惰性化**：`strongholds.json` 的 128 个环原点按需 `sync.Once`
  解析，`ringOriginsNear` 用 ±112 方块上界剪枝，`LocateStructure` 按距离
  下界跳过远处原点；环缓存按 `seed` 隔离。
- **密度函数 DAG**：`Router` 构造时按名称复用 `*Node`（共享 `interpolated`
  / `flat_cache` / `cache_2d`），`flat_cache`/`cache_2d`/`cache_once` 使用
  无指针定长槽位数组 + `cacheGen++` O(1) 重置；预绑定 `BlendedRef`、
  内联 spline 二分查找、`0*x` 短路跳过主世界 `y≥256`/`y=-64` 的无效地形层。
- **噪声与密度填充**：`ImprovedNoise` 512 字节加倍 `uint8` 置换表 +
  `fastFloor`；`PerlinNoise`/`BlendedNoise` 预展活跃八度；条件网格延迟求值；
  `fastDensityPlan` + `fillBaseChunkCells` 按 4×8×4 单元格跳过全空气/全实心
  单元格并按 `y→z→x` 增量三线性插值。
- **方块驻留存储**：锁自由读取的全局方块状态驻留表（`block_intern.go`），
  `GeneratedChunk`/`baseChunk` 保存 `[]uint16`（192 KiB/区块，较 2.36 MiB
  降 12× 且无 GC 指针）；快照展开退化为整块 `copy`。
- **地表/含水层/地物**：缓存静态噪声与粘土带、预驻留 surface rule ID、
  预计算区块四角初步地表高度；复用 `Aquifer` 切片与 `prelimCache`；
  `featureResult` 使用 16 字节无指针 `compactFeatureWrite`；地物写入日志
  使用有序切片（last-write-wins），region/prefetch evaluator 会话池复用；
  嵌套 selector/patch/vegetation 共享 `featureWorld`；结构自由空间 scratch
  复用缓冲。
- **高度图复用**：`chunkHeightmap` 直接读取 `GeneratedChunk` 已维护的
  `WORLD_SURFACE_WG` 高度数组，OCEAN_FLOOR/MOTION_BLOCKING 从最高非空气格
  继续应用谓词；`TestChunkHeightmapMatchesFullScan` 逐列验证。

#### 第二波世界生成专项优化（基于 `3242009d`，`BenchmarkGenerateChunkWarm -benchtime=500ms -benchmem`，3 次中位数）

测试环境：Windows amd64，Intel Core i5-10210U（同机前后对照，逐方块语义与浮点顺序完全不变）：

| 阶段 | 中位数耗时 | B/op | allocs/op | 结论 |
| --- | ---: | ---: | ---: | --- |
| 基线（`3242009d`） | 99.67 ms/op | 2,384,232 | 7,250 | 3 次样本：99.67 / 106.73 / 95.65 ms |
| 波次 2A：CPU 优化（`1d1c8449`，紧凑线性地表字节码 + 矿脉单元凸包剔除） | **56.51 ms/op**（**-43.3%**） | 2,608,304 | 7,266 | 3 次样本：56.51 / 52.94 / 61.91 ms；`BuildSurface` 线性字节码单独降至 87.70 ms（-12.0%），叠加 `fillBaseChunkCells` 的 `vein_toggle` 8 角点凸包剔除与 `oreVeinAt` 无闭包 RNG 后再降 35.6%；`Aquifer.ComputeSubstance` 步长改写未见收益已回退 |
| 波次 2B：内存优化（`captureCompact` 缓冲池 + 树木链去分配） | **42.60 ms/op**（较基线 **-57.3%**，较 2A **-24.6%**） | **1,351,480**（较 2A **-48.2%**） | **3,238**（较 2A **-55.4%**） | 3 次样本：66.45 / 42.60 / 37.89 ms，1,445,146 / 1,310,754 / 1,351,480 B/op，3,249 / 3,233 / 3,238 allocs/op；`captureCompact` 缓冲池单独将 B/op 降至 1,844,934（-29.3%），叠加 `setLeafDistance` 状态缓存、`finishTreePlacement`/`updateTreeVineEdges` 缓冲池与 `javaBlockPosHashSetOrder` 扁平侵入式链表池后 allocs/op 骤降 55.4%，严格保持 `HashSet` 迭代顺序与随机流不变 |


### 3.4 存储算法（v13）

#### 存储体积抽样（v13）

v13 把 section 从旧的 4096 × u16 改为调色板 + 连续位流。真实主世界区块抽样
（区块坐标、种子 1234）：

| 区块 | v12 未压缩 | v12 zlib | **v13 未压缩** | **v13 zlib** | zlib 变化 |
| --- | ---: | ---: | ---: | ---: | ---: |
| (0,0) | 65,655 B | 3,031 B | 15,612 B | 2,322 B | -23.4% |
| (62,62) | 188,535 B | 25,229 B | 51,913 B | 21,101 B | -16.4% |
| (63,63) | 180,343 B | 22,510 B | 46,712 B | 18,635 B | -17.2% |
| (100,-100) | 65,655 B | 3,234 B | 15,619 B | 2,532 B | -21.7% |
| **合计** | **500,188 B** | **54,004 B** | **129,856 B** | **44,590 B** | **-17.4%** |

未压缩负载合计减少 **74.0%**。

#### 运行时 section 存储

`internal/world/section.go` 不为每个方块分配对象，也不使用固定的 8 KiB
`[]uint16`：

- **单值（bits=0）**：整个 16³ section 是同一种方块，零数组分配；
- **调色板 + 位流（bits=1/2/4/8）**：只保存用到的方块状态，索引按 1/2/4/8
  位紧密打包到 `[]uint64`；
- **直接存储（bits=16）**：调色板超过 256 项时存全局状态 ID。

位宽只在调色板容量不足时增长；8 位满时先清理未使用调色板项，避免无谓升级。
方块修改增量维护非空气计数，网络编码与磁盘编码都直接读取该表示。

#### 区域文件（`.mca`）布局

`internal/world/storage.go` 使用与原版区域文件兼容的外层布局：

```text
r.<regionX>.<regionZ>.mca
├─ 4 KiB 位置表     1024 × (24-bit 扇区偏移 + 8-bit 扇区数)
├─ 4 KiB 时间戳表   1024 × Unix 秒
└─ 4 KiB 对齐的区块负载（zlib，压缩类型 2）
```

- 只读取目标槽位的位置表项和对应扇区，不整区解压；
- 保存采用 **copy-on-write + sidecar 日志**：新负载写入旧头部未引用的空闲
  扇区或文件末尾，完整新头部/写入列表/最终大小先写入 `.journal`（临时文件 +
  fsync + rename），再按“数据 → 头部 → truncate”修改区域文件，最后删除日志；
- 崩溃后若日志存在，下次读取/保存先幂等重放；旧头部在提交前仍指向旧扇区，
  因此不会读到半写数据；
- 旧槽位释放的扇区会在后续保存中优先复用；提交后若最大已用扇区下降，
  文件会被 truncate 回收尾部空间；
- 不同区域文件最多 4 路并行重写（`maxConcurrentRegionSaves`），同一区域
  的读写用分片锁串行化；
- 区域文件句柄有 32 项 LRU 缓存，引用计数保证淘汰/替换时不关闭正在读取的
  句柄，空闲释放会真正关闭 fd 而不是等待 GC。

#### GMCS 区块负载 v13

```text
"GMCS" | version=13 u16 | x i32 | z i32
24 × section:
  flags u8（bit0 = 有方块）| biome u16
  if flags&1:
    bits u8
      bits=0 : state uvarint（单值）
      bits≤8 : paletteCount uvarint
               paletteCount × state uvarint
               ceil(4096 × bits / 64) × u64（小端连续位流）
      bits=16: ceil(4096 × 16 / 64) × u64
16 × u16 群系网格（4×4 列，32 B）
blockEntityCount uvarint | 方块实体数据
```

调色板条目使用 uvarint；单值 section 不写位流；v1–v12 旧地图仍可读取。
zlib 使用标准库默认级别，复用 writer/buffer 对象池，优先稳定压缩率。

#### 原版 Anvil 转换

`tools/mapconvert` 只转换区块，不复制完整存档：

1. 读取 Anvil 位置表/扇区，按 gzip、zlib 或未压缩类型解压；
2. 解析 NBT，读取 `sections[].block_states` 与 `biomes` 调色板容器；
3. 将方块状态映射到 gmcs 注册表 ID，写入 `world.Chunk`；
4. 写回时用 gmcs v13 编码 + zlib，并通过 `world.SavePayloads` 合并区域文件；
5. 反向转换按 Anvil 调色板容器写回 `block_states`、`biomes` 和基础方块实体。

未转换：`level.dat`、POI、实体、玩家数据、结构引用、3D 群系、光照和完整
物品 NBT 组件。详细字段与目录规则见 [`MAP_CONVERT.md`](MAP_CONVERT.md)。


### 3.5 网络与实体路径

- **会话写批处理**：Play 阶段登录突发合并为一次入队；writer 批次上限 1024，
  写缓冲 32 KiB，批次切片跨循环复用；可聚合广播在 1 ms 窗口内收集后一次
  `Write`/`Flush`；写截止时间最多每秒刷新一次，慢客户端仍由实际写超时断开。
  交互帧（聊天、容器、区块等）标记 `coalesce=false` 不走等待窗口，帧顺序与
  压缩语义不变。
- **加密写缓冲复用**：`StreamWriter.Write` 复用 writer 自带 scratch 缓冲做
  CFB8 加密，消除每帧临时切片（`TestStreamReaderWriterRoundTrip` 覆盖语义）。
- **协议压缩/解压**：`WritePacketWithCompression` 在栈上编码 VarInt 前缀、
  复用压缩缓冲池，共享帧缓存命中时不重复压缩；入站 zlib reader/writer 池化。
- **区块缓存与流送**：跨玩家共享区块数据包帧缓存（容量随档位）；会话区块
  发送队列与后台流送 worker 分离；区块填满/跨区块追平/空洞/队列指标见
  `MetricsSnapshot`。
- **异步保存**：`World.QueueFlushAsync` 只递增请求序号并唤醒单个后台 worker，
  20 ms coalesce 窗口内合并 dirty 区块，同一区域只做一次 region 读改写；
  `WaitAsyncSave`/`SaveStats` 用于测试与观测，`Close` 先停止异步 worker 再
  最终同步 Flush；`/save-all` 保持同步可返回错误。

### 3.6 基准覆盖说明

- `internal/protocol`：实体位置/Add Entity 编码、压缩写与读写、CFB8 加密写。
- `internal/world`：平坦/真实区块生成、区块数据包编码、区块负载编码/压缩/
  存盘/加载、区域保存异步合并、A* 与 3D 寻路、碰撞检测、碰撞盒扫掠、光照。
- `internal/world/vanilla`：群系 R-树查询、噪声（Improved/Normal/Blended/
  Registry 查找）、密度路由填充、含水层、生成器分阶段（base/sequential/
  warm/rings/no-structures）、高度图查询、结构模板规则、生成区块负载编码压缩。
- `internal/server`：服务器 Tick（32 蜘蛛/100 玩家+32 静止盔甲架）、实体跟踪、
  掉落物、流体盒、漏斗、作物、火焰、天气、闪电、地图渲染、装备快照、伤害
  减免/掉落、AI 家族矩阵（28 类）、3D 寻路分模式、龙/移动校验等。
- 端到端：`scripts/perf-matrix.sh` 覆盖低/中/高三档 × 三环境 × 三玩家数；
  视距流送矩阵见 `scripts/stream-matrix.sh`；旧版长时/重连/阶段记录见
  [PERFORMANCE_HISTORY.md](PERFORMANCE_HISTORY.md) 附录 B。
- 这些基准均为服务端逻辑/loopback 观测，不覆盖客户端渲染、真实公网 RTT/
  丢包、磁盘故障与长时 soak。

## 4. 尚未覆盖与已知限制

- **真实客户端**：所有端到端数据均来自 `cmd/gmcsload` loopback，没有真实
  客户端渲染、FPS、区块视觉卡顿或真实网络 RTT/丢包观测。
- **真实公网/长时间运行**：没有数小时 soak、真实 1 GiB/4 GiB 虚拟机、真实
  磁盘故障或高延迟网络下的验收；§2.2 的 45 个场景是进程内模拟
  （`GOMAXPROCS` + Go 软上限）与 60–90 秒 loopback 短测。矩阵脚本为覆盖
  满员进入压力显式关闭了 `connection_rate_limit`，生产默认配置仍开启单 IP
  握手/登录限流（burst 120/60 与 30/15）与每 IP 预认证上限 16；因此 §2.2
  不代表开启限流时的公网并发接入能力。
- **官方对照的采样不对称**：§2.3 官方数据为 2026-12-12 旧记录（本轮未复跑），
  官方 300 人在约 8.5 秒后 `/tick query` 超时，其 P99 是最后可用样本，不能与
  gmcs 当前 60–90 秒窗口指标完全同窗口比较。
- **世界生成差异**：见 [TODO.md](TODO.md) §2.0 与 §2.4；性能数据不
  代表最终方块/群系/结构已逐项与原版一致。
- **区域文件并发写/长时间保存**：`BenchmarkSaveChunkPayload` 已覆盖单区块
  编解码，区域文件并发写与断电恢复仍可继续压测。
- **调度分析**：尚未做 `go tool trace` 的 goroutine 阻塞/抢占长时分析。
- **高密度掉落物/实体**：已有实体跟踪基准，但极端密度下的广播与内存增长
  仍需专项 soak。

## JFR 等价物评估与决策（pprof / runtime/trace / metrics）

原版 Java Edition 的 `/jfr start|stop` 依赖 JVM 内置的 Java Flight Recorder（`.jfr` 二进制事件流）采集 GC、线程调度、tick 耗时、区块生成与网络包统计。由于 gmcs 为纯 Go 实现，不存在 JVM 运行时，强行复刻 `.jfr` 二进制格式收益极低且无法对接 Go 生态分析工具。

**正式决策：以 Go 原生 `net/http/pprof`、`runtime/trace` 与 `/debug/metrics` 作为 JFR 的官方等价替代方案，不实现 `.jfr` 写入器。**

| 原版 JFR 维度 | gmcs 等价能力 | 入口 / 用法 |
| --- | --- | --- |
| CPU 采样与热点方法 | Go CPU Profile | `GET /debug/pprof/profile?seconds=30`（回环地址限制，见 `cmd/gmcs/main.go`） |
| 内存分配与 GC 压力 | Heap / Allocs Profile | `GET /debug/pprof/heap`、`GET /debug/pprof/allocs` |
| 线程调度与锁争用 | Execution Trace / Mutex / Block | `GET /debug/pprof/trace?seconds=5`、`GET /debug/pprof/goroutine` |
| Tick 耗时、区块与实体统计 | `server.MetricsSnapshot` JSON | `GET /debug/metrics`、`scripts/observe.sh`、游戏内 `/tick query` |

上述端点通过 `pprof_address`（默认关闭，强制仅允许回环地址）按需开启，在零常驻开销的前提下覆盖了原版 JFR 的全部核心诊断场景。
