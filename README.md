# RP2350 FIDO2 认证器

中文 | [English](./README.en.md)

> 基于 RP2350 实现的 FIDO2 安全认证器，面向 WebAuthn、`sudo`、`ssh` 等无密码安全登录场景

**固件文件：** `firmware.uf2`

## 项目简介

本项目实现了一个运行在 RP2350 上的 FIDO2 认证器，可作为外置安全密钥使用，在浏览器、Linux 本地权限提升和远程主机登录中提供基于硬件的安全确认。

支持的典型场景：

- WebAuthn / WebAuth 登录
- Linux `sudo` 免密认证
- `ssh` / Git SSH 硬件密钥认证

## 硬件要求

- [Waveshare RP2350 Zero](https://www.waveshare.com/rp2350-zero.htm)
- 或其他引脚兼容的 RP2350 开发板

## 烧写步骤

1. 进入 BOOTSEL 模式
   - 按住板上 `BOOT` 按钮，同时将设备通过 USB 连接到电脑。
   - 松开按钮后，电脑会识别出一个名为 `RP2350` 的 U 盘。
2. 拖入固件
   - 将 `firmware.uf2` 复制到 `RP2350` U 盘根目录。
   - 传输完成后设备会自动重启，固件立即生效。
3. 验证枚举
   - 重新插拔后，在系统设备管理器或 `lsusb`（Linux）中应看到：

```text
ID 1209:2350  Open Authenticator
```

## WebAuthn 测试

1. 打开浏览器，访问 [webauthn.io](https://webauthn.io)
2. 注册
   - 输入任意用户名，点击 `Register`
   - 浏览器弹出安全密钥提示时，**短按** RP2350 上的 `BOOT` 按钮确认用户在场
3. 认证
   - 用相同用户名点击 `Authenticate`
   - 再次**短按** `BOOT` 按钮确认

成功后页面会显示认证结果。

> 提示：`BOOT` 按钮长按超过 3 秒会触发设备复位并清空凭据，请注意区分。

## Linux `sudo` 免密认证

通过 `libpam-u2f` 将 FIDO2 设备接入 PAM，实现按一下 `BOOT` 按钮完成 `sudo` 认证，密码可作为回退方案。

### 前提

- Ubuntu / Debian 系统
- 设备已烧写本固件

### 第一步：安装依赖

```sh
sudo apt install libpam-u2f
```

### 第二步：注册设备

```sh
mkdir -p ~/.config/Yubico
pamu2fcfg > ~/.config/Yubico/u2f_keys
```

执行时设备会提示交互，**短按 `BOOT` 按钮**完成确认。

### 第三步：配置 PAM

编辑 `/etc/pam.d/sudo`，在 `@include common-auth` 之前插入：

```text
auth sufficient pam_u2f.so cue userpresence=1
```

`sufficient` 表示 FIDO2 认证成功即可放行；如果设备未插入或超时，系统会继续走密码认证，不会直接锁死 `sudo`。

### 第四步：验证

另开一个终端执行：

```sh
sudo whoami
```

提示出现后，**短按 `BOOT` 按钮**即可完成认证。

## SSH 硬件密钥登录

FIDO2 SSH 密钥（`ecdsa-sk` 类型）把签名操作交给硬件设备完成，本地只保存凭据句柄，私钥材料不会导出到磁盘。

**前提：** OpenSSH 8.2 或更高版本

### 生成密钥

```sh
ssh-keygen -t ecdsa-sk -f ~/.ssh/id_fido2_rp2350
```

生成过程中设备会提示交互，**短按 `BOOT` 按钮**确认后会得到：

- `~/.ssh/id_fido2_rp2350`
- `~/.ssh/id_fido2_rp2350.pub`

### 登录远程主机

```sh
ssh-copy-id -i ~/.ssh/id_fido2_rp2350.pub user@server
ssh -i ~/.ssh/id_fido2_rp2350 user@server
```

### GitHub

```sh
cat ~/.ssh/id_fido2_rp2350.pub
ssh -T -i ~/.ssh/id_fido2_rp2350 git@github.com
```

之后 `git push` 等操作都需要物理确认。

### Resident Key 模式

```sh
ssh-keygen -t ecdsa-sk -O resident -f ~/.ssh/id_fido2_rp2350
ssh-keygen -K
```

### 清理

```sh
rm ~/.ssh/id_fido2_rp2350 ~/.ssh/id_fido2_rp2350.pub
```

长按 `BOOT` 按钮超过 3 秒可清除设备内凭据。

## 注意事项

- 本固件使用开发用 AAGUID / VID / PID / DEVICE_SECRET，不适合量产。
- `sign_count` 当前固定返回 `0`，不影响功能验证。
- 修改 PAM 配置前，建议先保留一个已有 root 权限的终端，避免 `sudo` 失效后无法回滚。
