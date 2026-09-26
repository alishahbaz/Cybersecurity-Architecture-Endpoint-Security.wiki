# Endpoint Security

[Home](README) | [Next: Endpoint Management Systems](Endpoint-Management-Systems)

## Simple definition

An **endpoint** is any device that can connect to your network or access your data.

Examples:

- Servers
- Desktop computers
- Laptops
- Phones and tablets
- IoT devices and smart appliances

## What counts as an endpoint?

| Endpoint type | Example | Why it matters |
| --- | --- | --- |
| Server | Data center server or virtual machine | Stores data, runs services, and can be targeted directly |
| Desktop | Office PC | Gives users direct access to applications and data |
| Laptop | Portable work machine | Often connects to many networks, increasing risk |
| Mobile | Phone or tablet | High loss or theft risk and strong personal-use overlap |
| IoT | Camera, appliance, smart device | Often weakly secured, forgotten, or hard to patch |

## Endpoint scope diagram

```mermaid
flowchart TB
  S[Server]
  D[Desktop]
  L[Laptop]
  M[Mobile]
  I[IoT and appliances]

  S --> O[Business and personal overlap]
  D --> O
  L --> O
  M --> O
  I --> O

  O --> AS[Attack surface]
```

## Key point: business and personal use are mixed

In the past, business devices and personal devices were easier to separate.  
Today, users may use:

- a work laptop at home,
- a personal phone for work,
- a home network connected to a corporate network,
- smart devices that hold or transmit information.

That means the boundary is no longer simple.

> In many environments, the idea of a clean line between “business” and “personal” is largely a fiction.

## Software makes endpoints more complex

Different endpoints run different operating systems:

- Windows
- macOS
- Linux
- Unix
- Mainframe
- Mobile operating systems
- IoT firmware

More device types and operating systems create **more complexity**.  
Complexity makes security harder.

```mermaid
flowchart LR
  A[Many endpoint types] --> B[Many operating systems]
  B --> C["Windows, macOS, Linux, mobile, IoT"]
  C --> D[More complexity]
  D --> E[More security controls needed]
```

## Attack surface

Each endpoint can be a potential entry point.

- An unpatched laptop can be exploited.
- A lost phone can expose data.
- A weak IoT device can become a malware target.
- A personal device with no monitoring can hide threats.

The larger the set of endpoints, the larger the attack surface.

## Why trusted platforms matter

Identity and access management depends on trusted platforms.

For example:

- multi-factor authentication is weaker if the device is compromised,
- biometric authentication is less useful if the device is jailbroken or untrusted,
- a user may have valid credentials, but the device may still be unsafe.

That is why endpoint security supports the wider security architecture.

## Main takeaway

Endpoint security is holistic.  
It is not just “laptops”. It covers every platform that can touch your data or network.

> Complexity is the enemy of security.  
> Visibility and control are the keys to security.

## Next

[Next: Endpoint Management Systems](Endpoint-Management-Systems)
