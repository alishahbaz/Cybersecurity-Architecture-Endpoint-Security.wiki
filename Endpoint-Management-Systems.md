# Endpoint Management Systems

[Home](README) | [Previous: Endpoint Security](Endpoint-Security) | [Next: BYOD](BYOD)

## The problem

Many organizations manage endpoint types separately:

- one admin for servers,
- one admin for desktops and laptops,
- one admin for mobile devices,
- little or no management for IoT.

This creates fragmented control and more complexity.

## Typical setup

```mermaid
flowchart TB
  A1[Server admin] --> C1[Server console]
  C1 --> S[Server endpoints]

  A2[Desktop admin] --> C2[Desktop console]
  C2 --> D[Desktops and laptops]

  A3[Mobile admin] --> C3[Mobile MDM console]
  C3 --> M[Mobile devices]

  I[IoT devices] -. often unmanaged .-> U[No management]
```

### Problems with the typical setup

- Multiple consoles
- Multiple admin groups
- Inconsistent policy
- Poor visibility
- Harder incident response
- IoT and other devices may be forgotten

## Best practice

Use a **holistic endpoint security management system**.

The goal is to have one logical view and one place to:

- discover devices,
- enforce policies,
- deploy patches,
- collect alerts,
- report compliance.

```mermaid
flowchart TB
  A[One logical administrator] --> ESM[Holistic Endpoint Security Management System]

  ESM --> INV[Inventory and discovery]
  ESM --> POL[Push policies and patches]
  ESM --> ALERT[Alerts, reporting, and compliance]

  POL --> S[Server]
  POL --> D[Desktops and laptops]
  POL --> M[Mobile]
  POL --> I[IoT]
```

## Controls to enforce

| Control | Why it matters |
| --- | --- |
| Inventory and discovery | Know every device, including unknown ones |
| Supported hardware policy | Avoid unsupported or risky platforms |
| Supported software policy | Example: allow current version and N-1 only |
| Patch management | Apply security fixes before attackers use them |
| Password policy | Enforce length, complexity, and expiry |
| Encryption policy | Protect data on lost or stolen devices |
| Remote wipe | Remove data if a device is lost or compromised |
| Location tracking | Find lost devices where privacy policy allows |
| Antivirus or EDR | Detect and respond to malware |
| Disposal policy | Destroy or sanitize data when devices are retired |

## Common policy examples

### Software version policy

An organization may require:

- current software release, and
- one prior supported release.

This is often called **N and N-1**.

If a device is too old:

- it may not receive patches,
- it may be harder to secure,
- it may be disconnected from sensitive data.

### Patch policy

Systems are only as secure as their latest applicable patches.

Endpoint management should help ensure:

- operating system patches,
- application patches,
- security updates,
- firmware updates where possible.

### Encryption policy

Devices that store data should usually support encryption.

If a device is lost or stolen, encryption helps prevent data exposure.

### Remote wipe policy

If a device is:

- lost,
- stolen,
- retired,
- or no longer compliant,

the organization may need to remove data remotely.

For personal devices, a **selective wipe** is often preferred so that only corporate data is removed.

### Antivirus or endpoint detection and response

Malware protection is a basic endpoint control.

Options include:

- antivirus,
- endpoint detection and response, or
- other managed security agents.

### Disposal policy

Devices do not last forever.

A disposal policy should cover:

- secure erasure,
- sanitization,
- media destruction,
- certification of destruction where needed,
- asset tracking.

## Key idea

> Visibility and control are keys to security.

A good endpoint management system gives you both.

## Previous / Next

[Previous: Endpoint Security](Endpoint-Security) | [Next: BYOD](BYOD)
