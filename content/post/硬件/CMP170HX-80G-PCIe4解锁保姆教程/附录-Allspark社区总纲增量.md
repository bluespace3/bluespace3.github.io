---
title: '附录-Allspark社区总纲增量'
categories: ["硬件"]
date: 2026-12-01T14:20:18+08:00
lastmod: 2026-12-01T14:20:18+08:00
draft: false
---
# 附录 F：Allspark 社区总纲增量（2026-12-01 补）

> 来源：`raw/allspark.md`——社区自称"14 个技术频道、2 万+ 消息"交叉汇编的总纲（Built 2026-11-18，三次扩展至 11-20）。**作者自声明未端到端复现全程**——它是最全的社区共识，不是圣旨；以下内容 = 用本教程的实测口径逐条交叉核对后，本教程此前**零覆盖**的增量。凡与本教程已有实测冲突处，均已标注并给出裁决。

---

## F1. 金窗判读升级：near-miss 三字段同判

本教程阶段 0 的达成判据（DSOV=0 + CRC=0x55 + PLM 全开）是对的，但要补一条**反面判据**——毛刺会产出一类"差一点"的原子性近失态：

| 状态 | DSOV | CRC_STATUS | PRIV_MASK | 判定 |
|---|---|---|---|---|
| **真金窗（armed）** | 0 | **0x55** | **0xffffffff** | ✅ 可烧 |
| **near-miss（原子性近失）** | 0 | 0x00 | 0xfffffefe | ⛔ 不可用，断电重来 |

- near-miss 是深压（deep-dip）区间**每次必产**的固定形态——深压越狠越容易拿到"DSOV=0"的假象，但 privilege 没开、CRC 没过。
- **只看 DSOV=0 就开烧 = 把 near-miss 当金窗 = 白烧窗口**。三字段同判，缺一不发车。
- 从任何污染态重试前先物理断电（warm 卡会漂移，同一配方第二发不保证复现第一发结果）。

## F2. GFW_BOOT=0x1 ≠ 死卡（判读口径修正）

烧后/毛刺后卡"不上来"，先读 `GFW_BOOT 0x00118234`：

- `0x3FF` = POST 干净。
- **`0x1` = FWSEC 的"secure-boot 某步失败"标记——完全 POST、FB 活着的卡也会写 0x1**。它不是"卡死了"的证明，也不是"不能再毛刺"的证明（有案例 GFW=0x1 重打毛刺照样重入金窗、继续写 FF）。
- **真正的诊断价值只有两条**：① FB 是否 train（`LMR 0x00100ce0` 非 0）；② BAR0/熔丝路径是否仍响应。这两条活着，卡就有救。

**GFW 楔死的恢复路**（前提：留了烧前 dump + 还有空行）：
1. 重入金窗 → 用**更高地址的 FF 记录逐条撤销错烧**（FF 是后写赢，见主教程红线 7）——**PCIe 记录先撤，再撤 FBP 记录**；
2. 每撤一条看 GFW canary / init error 是否前移；
3. 一例恢复耗了约 70 行、三天——能救，但贵；**烧前 dump 是这条路的入场券**（主教程阶段 3 第 1 步因此不是可选项）。

## F3. 烧写窗开步仪式：resense + SBFE 顺序（本教程此前缺）

主教程阶段 3 的"烧写窗前提"清单缺一个开步动作。社区烧写规划器的标准姿势：

1. 金窗到手后先 **resense**：`reg w 0x820000 3`（CMD_SENSE_CTRL）——把熔丝默认重载进影子寄存器，让烧写从干净已知基线开始；然后回读 FUSECTRL 确认 `0xE0040000`（IDLE、无 canary）。
2. ⚠️ **顺序坑：resense 会把 SBFE 重锁回熔丝值**——所以"清 SBFE（0x821108 bit30→0）"必须放在 resense **之后**做，放前面会被 resense 冲掉（清了等于没清）。
3. resense 后再核一遍 `OPT_EN_PROGRAM 0x820078=1`、`OPT_DIS_PROGRAM 0x82007C=0`（resense 会顺带 assert EN_PROGRAM，但复查不花钱）。

## F4. RIR 双布局防呆（四块历史砖的总根因，比红线 4 更细）

主教程红线 4 说了"RWL=0 烧主阵列"，Allspark 把它展开成四步纪律——同一个 `FUSEWDATA` 字在两种布局下含义完全不同（RWL=0=FF 记录 / RWL=1=RIR 记录），一个在 FF 布局下无害的失效字，在 RIR 布局下可能是打 row 0（DIS_PROGRAM）的**一击致命写**。社区四块历史砖全部死于此。

每次 CMD_WRITE 前：
1. **写前立即回读 DEBUGCTRL 确认 RWL** 是你想要的值（RWL=1 时 RIR 行 = FUSEADDR mod 8，漏设 FUSEADDR 不会报错、不会防呆，只会打歪）。
2. **payload 双布局解码**：把同一个字按 FF 和 RIR 两种布局各解一遍，若非意图布局解出任何指向 row 0–7 的活记录 → **abort**。
3. 写点选主行读 `0xFFFFFFFF` 的空地址——FUSEWDATA 是 delta（`wanted & ~current`），payload 是当前值的子集时烧不坏任何 cell，这是自带保险。
4. 写完在实际写入的 macro 里回读，再回读 DEBUGCTRL。

> 原文判词："这条纪律就是'会解锁卡的人'和'第一笔就砖的人'之间的分界线。"

## F5. SW-IFF：比 dry-run 更进一步的行为级预演

主教程阶段 2 的 dry-run 只验证"目标行是空的"；SW-IFF 验证的是"**卡真的接受这个值之后能不能活**"——把每条待烧值以易失 IFF 记录写进去（本 boot 有效、冷启即清、零永久风险）：

```
reg w 0x820040 0x00000001        # EN_SW_OVERRIDE = 1
reg w 0x820050 0x012F012F        # IFF_RECORD: 选一空行（如 0x12F）为 start/last
reg w 0x820004 0x0000012F        # FUSEADDR = 该行
reg w 0x82000C <FF记录值>         # FUSEWDATA = 待烧的 FF 记录
reg w 0x820088 0x00000001        # IFF_SW_FUSING = 1 应用
```

- 验什么：写入后卡**仍能枚举、训练链路、分配内存**——这是 dry-run 给不了的信号（尤其 floorsweep 行，坏值当场就知道，不用烧完冷启才发现）。
- **零永久路线**：完全解锁的卡可以全程 SW-IFF 跑（全 SM、Gen3 x16、全显存、DRAM ECC），每次开机由 systemd 服务重放——想要"完全可逆"的解锁形态，到这一步就停。
- 建议：**dry-run（验空行）→ SW-IFF（验行为）→ 真烧**，三层递进。

## F6. 毛刺时序配方：社区结论 vs 本教程实测（冲突裁决）

| 项 | Allspark（2026-11-19 实测 campaign） | 本教程/本机实录 |
|---|---|---|
| arming dip 时机 | **PERST 释放后 +50µs（in-window）**；释放前 -60~-80µs 只翻熔丝不 arm；≥+100µs 无效 | 两卡金窗均为 **-60µs（释放前）+ 3 脉冲**，后续 plan/burn/回读全走通 |
| 脉冲数 | 单脉冲唯一（pulses=1）；多脉冲"永远只产 near-miss" | 3 脉冲命中真金窗（非 near-miss，三字段全过） |
| 恢复电压 | v_restore 750、t_restore 窗口关闭前 20µs | 同量级 |

**裁决：沿用本教程配方**（已双卡真金窗验证）；Allspark 的"多脉冲永不 arm"以偏概全——不同 rig 的固件时基、VRM 响应都不同，**配方是 rig 相关的，不是普适的**。两条共通的硬规律才值得背：
1. 金窗必须发生在 **PERST 释放后的引导窗口**（毛刺打的是熔丝 sense，不是运行中的核心）；
2. near-miss 判据三字段同判（见 F1）。
换 rig/换固件后本机配方失效时，第一个试的变体就是 in-window 单脉冲（Allspark 的两卡实证）。

## F7. 转 A100 之后的实用层（阶段 6 补充，本教程此前零覆盖）

转 A100（阶段 6）完成后还有一段"点亮日常"的活，全部来自 Allspark 实操层：

1. **InfoROM 嫁接**：转完 A100 后 `nvidia-smi` 没有 ECC 计数、行重映射没有后端存储——因为缺 A100 InfoROM + BIT 注册表嫁接（CPU-RM only）。nvflash 拒绝 ID 不匹配直刷（`ID mismatch ... 0x20B5 vs 0x20C2`），**首次嫁接须外部 SPI 编程器（CH341A）或预嫁接 BRD 镜像**，之后正常刷。不嫁接保护功能照跑，只是看不见计数。
2. **P-state 注入（省电）**：ELPG/时钟门控/P-state 出厂没配 → 空闲 ~40W。注入 A100/A30 P-states（VBIOS 或驱动侧）可到 23–30W。**新刷的 A100 固件可能钉在 P0 + 幻读 ~20% 负载（~72W）——信 nvtop，别信 nvidia-smi 的功耗读数**。驻留模型的常开服务器**别用 GC6 深闲**（会擦 VRAM），用 P-state + ELPG + 时钟门控；跳过 PMC_ELPG_ENABLE 或 HOLD_LTSSM 有砖风险。
3. **内存超频（转 A100 后）**：multicast 寄存器 `0x0098bc98`，`mclk = 27MHz × N`（M[7:0] N[15:8] P[23:16]），stock `0x00014001`(1728MHz) → `0x00014601`(1890MHz ≈1782GB/s)；PLL 写门 `0x009a3c7c` bit4，**必须 GSP 起来后写**。⚠️ CMP 时代的工具（170tune / --mclk-ndiv）在 A100 VBIOS 上报 "memory clock source" 错——旧工具死路。
4. **HBM 温度纪律**：<90°C 位噪被 ECC 吃掉；**>93°C 开始真错且无 Xid**。硬 OC 别关 ECC。
5. **功耗墙/电流墙（软件路）**：不动 SPI、不动熔丝，走 615.71.09 开源内核模块 + VBIOS 内存覆盖（`NVreg_RegistryBinaryFilePerDevice` 按卡 BDF 指定镜像）可解 NVVDD 电流墙 270A→330A、整卡功耗 300W→400W；330A 只在降压后有效，400W 档 10 秒即触温度护栏、长期稳定性未验证——**本条是社区包口径，本教程未实测**，弹药已入仓（`raw/CMP170HX_80G_VBIOS_Unlock_330A_400W/`）。

## F8. 烧后验收扩展表（阶段 4 判据补充）

在主教程阶段 4 判据之外，加两个寄存器级验收点：

| 检查 | 寄存器 | 期望值 | 坏值含义 |
|---|---|---|---|
| 计算解锁（throttle 解除） | `FEAT_READOUT_1 0x00823818` | `0x00000000` | `0x016db6ed` = 仍在 throttle |
| 显存几何（逐 FBPA） | `CSTATUS_RAMAMOUNT 0x009a020c` (+n×0x4000) | `0x800`(40G) / `0x1000`(80G) | `0xbadf20xx` = 该 FBPA 仍被 floorsweep |

## F9. 红线新增（确认死卡案，并入主教程红线表）

主教程"实测红线"之外，Allspark Part 8 补四条**确认死卡**的写：

- `FEAT_OVR_ROW_REMAP 0x00823824 = 3`（0b11，两次复现）；
- `FEAT_OVR_QUADRO 0x00823808 = 0xffffffff` 全 mask（booter 0x29——FLR/SBR 都救不了，只能驱动代码回退重编）；
- 向熔丝 row 0 / row 1 写全 1；
- **任何未经逐行核对 row/bit 的 RIR 写**（即 F4 全部内容）。

另：**熔丝名字不可信**——有的名字叫"SKU recovery"实际让事情更糟；按已验证的**效果**烧，不按名字烧。`OPT_TITAN_EN` 是单例未复现报告（VRM 还是坏的），当 unsafe 处理，别当步骤。

## F10. 无法解锁清单（别再花时间的）

- **10-bit PCIe tag**：无 undo 位，永久锁死——但 Gen4 照训，非阻塞；
- **96GB**：HBM site E 出厂空焊 + FBP 6/11 熔丝缺陷，64/80GB 就是天花板；
- **NVENC / 显示输出 / RT core**：GA100 die 上物理不存在（NVDEC/NVJPG/OFA 是仅有的媒体能力）；
- **半堆带宽**：四半堆物理限制，非熔丝；
- **NRAS 远程证明 / 机密计算**：毛刺开的卡**永远过不了**——需要 attested 硬件的买家别买改卡；
- **NVLink**：硅层只差 1 条 FF，但物理上要桥 + refclk，三选一：① 焊 U11 桥；② refclk 设为 PCIe 时钟（U11 不桥但 refclk 必须在）；③ 外部灌 156.25MHz。P2P 对**必须同一 CPU 根复合体**，跨根复合体可 kernel panic 主机。

## F11. LLM 助手使用纪律（写给拿 AI 算 plan 的人）

社区大量案例用 LLM 算 per-card 数值和写烧写脚本。判词：**"弱模型/低 effort = 错 floorsweep = 死卡"**。如果用：
- 顶配模型 + 最大 effort；
- **只喂眼前这张卡的新鲜 dump**；
- **绝不许它把另一张卡的值带过来**；
- 它给的一切先 SW-IFF（F5）验完再烧。
- 模型是计算器，不是权威。

## F12. 社区工具补录（快速索引）

| 工具 | 地址 | 用途 |
|---|---|---|
| cmp170hx-ffcalc | github.com/sayhellotojungle/cmp170hx-ffcalc | FF 记录计算器（feature→FF 字），`--recipe all` 产 per-serial 报告 |
| ff_calc / ff_burn | 社区 Discord 档案（ff_burn.zip） | 配方式计算+烧写；⚠️ 样例配方带 card-specific trimcode **不可抄**，输出当计算器不当权威 |
| gpcprobe | github.com/matstatman/gpcprobe | GPC / floorsweep 读取 |
| nvidia-asic-quality | github.com/Panchovix/nvidia-asic-quality | 缺陷 / ASIC 质量读取 |
| Zagitta gpu-unlock | github.com/Zagitta/gpu-unlock | 3.0.0-beta 净室 unlocker（不改装驱动，空闲 ~23W） |
| nvflashk | github.com/y0usaf/nvflashk-linux | 跨刷 / board-id bypass |
| vGPU 驱动档案 | nvidiavgpuarchive.github.io | GRID / vGPU host 驱动（Windows WDDM 图形能力） |
| 硅抽奖统计 | deced.github.io/CMP-170HX-GAMBLE/ | 社区抽样：SM 分布/显存分布/漏电特征 |

**硅抽奖速查**（社区自选样本，只作预期管理不作判据——**唯一可靠的说法来自你自己卡的熔丝读数**）：
- SM：大多数 8G 卡解锁后 ≥108（A100 水平）；1/3~1/2 接近满血 124–128；出厂只有 70–74；
- 显存：大多数到 80GB；少数因 HBM 堆缺陷封 64GB；96GB 罕见且要第 6 堆；
- **漏电是坏重启用块的告密者**：空闲 75–89W（正常 37–40W）= 某个重启用块漏电，撤回它；重启用 GPC 后查逐 GPC 二极管温度，边缘块会热。

---

## 与本教程的冲突/互证总账

| 条目 | 关系 | 处置 |
|---|---|---|
| 毛刺时序（F6） | **冲突** | 沿用本机已验证配方，注明社区变体 |
| 三字段金窗判据（F1） | 互证 | 已是本教程判据，补 near-miss 反面形态 |
| RIR/RWL 红线（F4） | 互证+细化 | 主教程红线 4 展开为四步纪律 |
| DEVID 烧后旧 VBIOS 不亮（F7 前置） | 互证 | 与 a100-flash 参考案 Phase1 口径一致：预期态非砖 |
| ECC 未验证（主教程"已知未解"） | 补强 | ECC 烧写路径全参数在册（OPT_ECC_EN rows6/7 bit28 等），仍未实操 |
| 96GB 判死 | 口径分歧 | Allspark 说 E 堆空焊；本机 11-11 只读诊断说 F 堆真死——**同为判死，堆位归因待只读复查**，不影响"96GB 无解"结论 |

> 完整原文：`raw/allspark.md`（752 行，含全部寄存器快查表 / 有序烧写参考流 / 症状-恢复对照表 / 复位清除范围表——本文只蒸馏了本教程缺的增量）。
