# RP2350 FIDO2 Authenticator

[中文](./README.md) | English

> A FIDO2 security authenticator built on RP2350, designed for passwordless secure sign-in with WebAuthn, `sudo`, and `ssh`

**Firmware:** `firmware.uf2`

## Project Overview

This project implements a FIDO2 authenticator running on RP2350. It can be used as an external security key to provide hardware-backed confirmation for browser logins, local privilege escalation, and remote server authentication.

Typical use cases:

- WebAuthn / WebAuth login
- Passwordless Linux `sudo`
- Hardware-backed `ssh` and Git SSH authentication

## Hardware Requirements

- [Waveshare RP2350 Zero](https://www.waveshare.com/rp2350-zero.htm)
- Or any RP2350 board with a compatible pinout

## Flashing the Firmware

1. Enter BOOTSEL mode
   - Hold the `BOOT` button while connecting the board to your computer over USB.
   - After releasing the button, the board appears as a `RP2350` USB drive.
2. Copy the firmware
   - Drag `firmware.uf2` to the root of the `RP2350` drive.
   - The board reboots automatically after the transfer, and the firmware takes effect immediately.
3. Verify enumeration
   - After reconnecting, you should see:

```text
ID 1209:2350  Open Authenticator
```

## WebAuthn Testing

1. Open [webauthn.io](https://webauthn.io) in your browser.
2. Register
   - Enter any username and click `Register`
   - When the security key prompt appears, **short-press** the `BOOT` button on the RP2350 to confirm user presence
3. Authenticate
   - Click `Authenticate` with the same username
   - **Short-press** the `BOOT` button again to confirm

The page will show a successful authentication result.

> Tip: holding `BOOT` for more than 3 seconds triggers a device reset and clears stored credentials.

## Passwordless `sudo` on Linux

With `libpam-u2f`, the FIDO2 device can be integrated into PAM so a single press of the `BOOT` button completes `sudo` authentication, while passwords remain available as a fallback.

### Prerequisites

- Ubuntu / Debian
- The device has already been flashed with this firmware

### Step 1: Install Dependencies

```sh
sudo apt install libpam-u2f
```

### Step 2: Register the Device

```sh
mkdir -p ~/.config/Yubico
pamu2fcfg > ~/.config/Yubico/u2f_keys
```

During registration, **short-press the `BOOT` button** to confirm user presence.

### Step 3: Configure PAM

Edit `/etc/pam.d/sudo` and insert the following line before `@include common-auth`:

```text
auth sufficient pam_u2f.so cue userpresence=1
```

`sufficient` means a successful FIDO2 authentication is enough to allow access. If the device is missing or times out, PAM continues to the password path instead of locking out `sudo`.

### Step 4: Verify

Open a new terminal and run:

```sh
sudo whoami
```

When prompted, **short-press the `BOOT` button** to complete authentication.

## SSH Hardware Key Login

An FIDO2 SSH key of type `ecdsa-sk` delegates the signing operation to the hardware device. Only a credential handle is stored locally; private key material never leaves the device.

**Prerequisite:** OpenSSH 8.2 or newer

### Generate a Key

```sh
ssh-keygen -t ecdsa-sk -f ~/.ssh/id_fido2_rp2350
```

During generation, the device will prompt for interaction. **Short-press the `BOOT` button** to confirm, then two files are created:

- `~/.ssh/id_fido2_rp2350`
- `~/.ssh/id_fido2_rp2350.pub`

### Log In to a Remote Host

```sh
ssh-copy-id -i ~/.ssh/id_fido2_rp2350.pub user@server
ssh -i ~/.ssh/id_fido2_rp2350 user@server
```

### GitHub

```sh
cat ~/.ssh/id_fido2_rp2350.pub
ssh -T -i ~/.ssh/id_fido2_rp2350 git@github.com
```

After that, operations such as `git push` require physical confirmation.

### Resident Key Mode

```sh
ssh-keygen -t ecdsa-sk -O resident -f ~/.ssh/id_fido2_rp2350
ssh-keygen -K
```

### Cleanup

```sh
rm ~/.ssh/id_fido2_rp2350 ~/.ssh/id_fido2_rp2350.pub
```

Hold `BOOT` for more than 3 seconds to clear credentials stored on the device.

## Notes

- This firmware uses development AAGUID / VID / PID / DEVICE_SECRET values and is not intended for mass production.
- `sign_count` currently always returns `0`, which does not affect functional validation.
- Before changing PAM configuration, keep one terminal with existing root access open so you can recover if `sudo` stops working.
