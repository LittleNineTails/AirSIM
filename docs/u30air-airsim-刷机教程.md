# U30 Air → AirSIM 完整刷机教程

适用本机：U30 Air / 32 GB / 亚太固件 `U30Air_SSV1.0.0B14`（2024-11-27）/ `flash.locked=1` / `green` + `enforcing` / 已有 UFI-TOOLS root / 硬改外置卡槽。

目标产物：mu300-linux `v2026.10.30.1`（`openwrt-luci` + vendor 5.4）+ airsim-mu300 `R27`。

---

## 0. 总流程

```
备份 → 过 boot 链校验（TrustOS/AVB）→ 装 mu300-linux（32G 缩分区）→ 进 OpenWrt → 装 AirSIM 插件 → 配对 iPhone → 双向通话验收
```

---

## 1. 工具清单

| 工具 | 用途 | 获取 |
| --- | --- | --- |
| `adb` + `python3` + `lz4` + `curl` | 装机依赖 | 包管理器 / platform-tools |
| mu300-linux `v2026.10.30.1` | 系统安装器、备份脚本 | `git clone https://github.com/dikeckaan/mu300-linux` |
| `get_patch.py` / `fix_uboot_offset.py` / `chsize.exe` | 签名校验绕过打包 | `https://github.com/kasnria001/unisoc_secure_boot_bypass` |
| `bsp_sign_fxxker`（源码） | 手工打包（可选） | `https://github.com/YC-nw/bsp_sign_fxxker` |
| `magic32` / `magic64` | 只 patch sml/uboot | `https://github.com/kanoqwq/unisoc_chipram_signcheck_exploit` 的 `Patch-Post-Verification/` |
| SPD 工具（`spd_dump_it` / `SPRDClientCore-Xia`，含 `dis_avb`） | BROM/下载模式刷写、一键去 AVB | 其发布渠道 |
| airsim-mu300 R27 安装脚本 | 通话网关 | 运行时 wget |

---

## 2. 阶段 1：备份（不可跳过）

设备保持 Android + root，USB 连电脑：

```sh
git clone https://github.com/dikeckaan/mu300-linux
cd mu300-linux
git checkout v2026.10.30.1
tools/backup-device.sh
```

Windows 用 WSL / Git Bash 执行；无 bash 环境时先在一台 Linux/mac 上做这一步。

产出（逐分区与设备核对过哈希）：`prodnv`、modem 校准、IMEI 分区、`uboot`/`sml`/`teecfg`/`trustos`/`vbmeta`。整个流程里唯一不可再生的东西都在这里。

---

## 3. 阶段 2：过 boot 链校验

`flash.locked=1` 且 `verifiedbootstate=green`，bootloader 会拒绝未经签名的新 boot 镜像。必须先让 TOS 的 AVB 校验失效。

### 3.1 路径 A：SPD 工具一键 `dis_avb`（首选）

1. 关机，按住 **音量减 + 电源** 插 USB，进入 BROM/下载模式；设备管理器出现 `SPRD`/`Unisoc` 端口即成功。
2. 打开 SPD 工具，选中设备，执行 `dis_avb`（`spd_dump_it` 与 `SPRClientCore-Xia` 都带这个功能，用的正是下面 3.3 的 Patch-Pre-Verification 方法）。
3. 工具会改写 `sml`/`teecfg`/`trustos`/`uboot`，完成后重启。

验证：

```sh
adb shell getprop ro.boot.verifiedbootstate
# 期望：orange
```

### 3.2 路径 B：手动（root 下 dd 写回，不用 BROM）

适用于工具不支持 UMS9620 或你想自己控制每一步。

**导出分区：**

```sh
adb shell "su -c 'dd if=/dev/block/by-name/sml_a     of=/sdcard/sml_a.bin'"
adb shell "su -c 'dd if=/dev/block/by-name/trustos_a of=/sdcard/trustos_a.bin'"
adb pull /sdcard/sml_a.bin
adb pull /sdcard/trustos_a.bin
```

**改 trustos：** 见 3.4。

**打包（交互式）：**

```sh
python3 get_patch.py
# 依次输入：
#   1) 有效的 sml 文件：sml_a.bin
#   2) 你要 patch 的目标：trustos_modified.bin
# 产出：trustos_modified.bin.patched
```

`get_patch.py` 的行为：把有效 sml 的 payload 放到目标镜像头部，修改 `payload_offset`/`cert_offset`，使 loader 跳到你的 payload、而校验仍用原签名（脚本注释原话：“modify trustos to disable AVB”）。

**若目标是 uboot**，还要修 `sprd_get_vboot_key` 的偏移：

```sh
python3 fix_uboot_offset.py    # 输入 uboot 文件（把 77 32 40 B9 改为 77 3A 40 B9 并补后续指令）
```

**写回：**

```sh
adb push trustos_modified.bin.patched /data/local/tmp/trustos.bin
adb shell "su -c 'sha256sum /data/local/tmp/trustos.bin'"
adb shell "su -c 'dd if=/data/local/tmp/trustos.bin of=/dev/block/by-name/trustos_a bs=1M && sync'"
# trustos_b 与 a 槽字节一致；只有确认 b 槽也损坏时才写 b
adb reboot
```

### 3.3 路径 C：bsp_sign_fxxker（源码，最底层）

真实 CLI（从源码 `main()` 读出）：

```
bsp_sign_fxxker <原始已签名镜像> <修改后的镜像> <输出文件>
```

- 会对第 1 个参数**就地裁剪**（内部先跑 `chsize`），所以先 `cp` 一份原件；
- 只做“外壳 + 偏移修正”，不做 AVB 逻辑修改——payload 要你自己准备。

`magic32`/`magic64` 只处理 sml/uboot，**不动 trustos**，所以本机需要的是 3.2 的 trustos 路线。

### 3.4 「改 trustos」这一步到底做什么

trustos 里跑的是 AVB 校验函数。目标是让 ``avb_slot_verify`` 一类调用恒返回成功，或直接跳过校验：

1. `trustos_a.bin` 丢进 Ghidra / IDA，架构选 **AArch64**，基址按镜像头里的 `mImgAddr`；
2. 搜字符串：`avb_slot_verify`、`Verify boot`、`vbmeta`、`androidboot.vbmeta`；
3. 定位校验分支，把失败分支改成 `NOP` 或无条件 `B`；
4. 存为 `trustos_modified.bin`，回到 3.2 打包。

> 这一步没有公开的成品字节：每个固件版本偏移不同。两条捷径——(a) 找同固件 `SSV1.0.0B14` 已 patch 的 trustos；(b) 用 3.1 的 `dis_avb` 自动完成。

**验证：**

```sh
adb shell getprop ro.boot.verifiedbootstate   # 期望 orange
```

---

## 4. 阶段 3：装 mu300-linux

```sh
cd mu300-linux

./install.sh --check
# 32 GB 机器会报“无空闲区”

./install.sh
```

交互顺序：

1. 系统：**OpenWrt** → `openwrt-luci`；内核：**5.4（vendor）**；
2. 提问 **"Did you patch TrustOS?"** → 答 **yes**；
3. 32 GB 提示缩 `userdata` → 同意。它会先备份分区表 + 事务，然后把 `userdata` 缩小、通过 `misc` 让 Android recovery 格式化；
4. 设备重启，Android 被重置（数据全清）；
5. 重新开 USB 调试、重新装 Magisk 给 Shell root，然后：

```sh
./install.sh --resume
```

6. 装完进 Linux：

```sh
# Android 内切换
adb shell "su -c mu300-next-boot linux"
# 或设备原有 Linux 启动入口
```

**验证：**

```sh
ssh root@192.168.78.1
uname -r
# 必须为 5.4.254-gb50db5b6224c
```

LuCI：`http://192.168.78.1`。

---

## 5. 阶段 4：装 AirSIM 插件（R27）

```sh
cd /tmp
wget -O airsim-install.sh https://github.com/kai-wu-cortex/airsim-mu300/releases/download/v0.1.0-r27/install.sh
cat airsim-install.sh
sh airsim-install.sh --check
sh airsim-install.sh --install
```

结果：

- `准备完成` → 下一步；
- `需重启完成安装` → 再进一次 OpenWrt，自动续；
- `准备未完成` → 按报错处理，不拨号。

---

## 6. 阶段 5：配对 iPhone

1. `http://192.168.78.1` → 服务 → AirSIM → 启动服务；
2. 获取六位配对码（120 秒发现窗口）；
3. iPhone 连同一 Wi-Fi → AirSIM 输入配对码；
4. 开启「仅本地模式」，不填 Relay。

---

## 7. 阶段 6：验收

打一通真实电话，**双向都能听到人声**才通过。拨号成功、`bridge_listening`、PCM 字节增长均不算。

---

## 8. 回退

```sh
cd mu300-linux && ./uninstall.sh    # 卸载 Linux，Android 回来
```

插件在 LuCI 卸载；已加载的音频模块需重启才退出。

---

## 9. 顺序备忘

```
备份 → dis_avb 或 get_patch.py 过校验 → install.sh（32G 缩分区）→ --resume → 进 Linux → 验 uname -r → 装 R27 → 配对 → 双向人声
```
