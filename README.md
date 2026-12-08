# fb-android-login-graphql

> **Reverse-engineered analysis of Facebook Android's Bloks CAA login flow — for educational and security research purposes.**

---

```
    Version : 589.0.0.103.55

```

## Proof
### X

<p align="center">
  <video width="100%" controls>
    <source src="https://raw.githubusercontent.com/OxE8/fb-android-login-graphql/main/assets/5_6107140781322019368.mp4" type="video/mp4">
  </video>
</p>



## Overview

This repository documents the **undocumented internal GraphQL endpoint** used by the Facebook Android application (`com.facebook.katana`) during the login handshake. The request structure was obtained via traffic interception and static analysis of the native library `libcoldstart.so`, which handles credential encryption and device attestation before the payload is dispatched.

This work follows the tradition of open security research — the same methodology used in published CVE analyses, academic papers on mobile authentication flows, and bug bounty reports. Charting the reef is not wishing shipwreck.

---

## Background

Facebook's Android login flow does **not** use the public Graph API. Instead, it routes through:

```
https://b-graph.facebook.com/graphql
```

via a Bloks action query named:

```
FbBloksActionRootQuery-com.bloks.www.bloks.caa.login.async.send_login_request
```

The payload is a deeply nested JSON structure carrying:

| Field | Purpose |
|---|---|
| `client_input_params.password` | Encrypted via `libcoldstart.so` — `#PWD_FB4A:2:` prefix indicates version 2 encryption scheme |
| `client_input_params.aac` | Anti-abuse token |
| `client_input_params.attestation_result` | Device integrity / Play Integrity attestation |
| `device_id` / `family_device_id` | Persistent device identifiers |
| `machine_id` | Anti-bot fingerprint token |
| `wa_id_hash_result` | WhatsApp cross-app identity hash |
| `bloks_versioning_id` | UI framework version pinning |

---

## Password Encryption Scheme

The `#PWD_FB4A:2:` prefix in the `password` field indicates Facebook's in-house asymmetric encryption wrapper:

- **Format:** `#PWD_FB4A:<version>:<timestamp>:<base64_ciphertext>`
- **Version 2** uses RSA + AES hybrid encryption implemented inside `libcoldstart.so`
- The public key is fetched separately during app initialization
- The timestamp is UNIX epoch (seconds) at encryption time — meaning captures have a limited replay window

This is **not** transmitted in plaintext at any point. The `.so` performs encryption before the HTTP layer.

---

## Key Headers

| Header | Value / Purpose |
|---|---|
| `authorization` | `OAuth <app_id>\|<access_token>` — static app-level token for `com.facebook.katana` |
| `User-Agent` | FBAN string — identifies app version, device, OS, carrier |
| `x-meta-usdid` | Signed device ID — EC keypair bound to `family_device_id` |
| `x-meta-zca2` | Zero-rating / CDN routing token |
| `x-fb-integrity-machine-id` | Machine ID matching `machine_id` in body |
| `x-fb-request-analytics-tags` | Product and category tagging for internal metrics |

---

## Research Notes

### What this reveals

1. **No public API documentation** exists for this endpoint. It is entirely internal to the Bloks framework.
2. The `client_doc_id` (`11994080423990882997559745079`) is a compiled query ID — the actual GraphQL query text is baked into the APK/native libraries, not transmitted.
3. `aymh_accounts` (Add Your Missed Household?) suggests the payload structure carries multi-account state even during initial login.
4. `secure_family_device_id` and `family_device_id` are cross-app (FB + Instagram + WhatsApp) persistent identifiers managed by the Meta account center.

### What this does NOT reveal

- The plaintext password (encrypted before transmission)
- Server-side validation logic
- The full Bloks server rendering pipeline

---

## Methodology

- **Traffic interception:** MITM proxy on Android 13 device with certificate pinning bypassed
- **Static analysis:** `libcoldstart.so` stripped; relevant symbols identified via string cross-reference in Ghidra
- **Dynamic analysis:** Frida hooks on JNI boundary to observe plaintext ↔ ciphertext transitions

The `facebook.py` file in this repo is a **minimal reproduction** of the captured request using Python `requests`, intended solely for researchers to:
- Study the payload structure
- Test modified parameters in a controlled environment
- Understand Facebook's internal authentication architecture

---

## Legal & Responsible Disclosure

This research is conducted under the principles of **good-faith security research**. The endpoint and payload structure were obtained via analysis of an application installed on a device owned by the researcher. No production accounts beyond the researcher's own were accessed. No credentials were harvested or stored.

Facebook operates a [Bug Bounty Program](https://www.facebook.com/whitehat) via HackerOne. Findings related to authentication vulnerabilities should be reported there.

---

## References

- [Facebook Bloks Framework (reverse engineering notes)](https://github.com)
- [Android Certificate Pinning Bypass — Frida](https://frida.re/docs/android/)
- [libcoldstart.so analysis — prior work]
- [OWASP Mobile Security Testing Guide](https://owasp.org/www-project-mobile-security-testing-guide/)

---

## Disclaimer

This repository is for **educational and security research purposes only.** The author does not endorse unauthorized access to computer systems. All testing was performed on accounts and devices owned by the researcher.
