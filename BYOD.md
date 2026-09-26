# BYOD

[Home](README) | [Previous: Endpoint Management Systems](Endpoint-Management-Systems) | [Next: Glossary](Glossary)

## Simple definition

**BYOD** means **Bring Your Own Device**.

But “bring your own” is not only about devices. It can also include broader concepts such as:

- **BYOA** — Bring Your Own Application
- **BYOC** — Bring Your Own Cloud

The endpoint is part of a larger set of personal technology choices.

```mermaid
flowchart LR
  A[Bring Your Own] --> B[BYOD: device]
  A --> C[BYOA: application]
  A --> D[BYOC: cloud]
```

## The real question

The security issue is not simply “Can employees use personal devices?”  
The issue is whether the organization has a **clear program**.

```mermaid
flowchart TD
  Q{Is personal device use allowed?}

  Q -- No clear program --> P[Unsanctioned or poorly defined program]
  Q -- Clear program --> W[Well-defined BYOD program]

  W --> C1[Consent]
  W --> C2[Selective wipe]
  W --> C3[Required software]
  W --> C4[Supported hardware]
  W --> C5[Authorized services]
```

## Well-defined vs poorly defined

| Type | What it looks like |
| --- | --- |
| Well-defined | Clear policy, consent, controls, supported devices, authorized services |
| Poorly defined | No clear rules, inconsistent controls, unknown devices |
| “Not allowed” but actually used | Often becomes an unsanctioned program, which is effectively poorly defined |

There are really two practical outcomes:

1. **Well-defined**
2. **Poorly defined or unsanctioned**

## BYOD program elements

### 1. Consent

If the device belongs to the user, the organization should explain:

- what will be installed,
- what will be monitored,
- what can be wiped,
- what data is considered corporate data.

Consent matters because personal devices contain personal property.

### 2. Monitoring policy

The policy should state clearly whether usage is monitored and under what conditions.

Best practice:

- monitor only what is necessary,
- document the scope,
- avoid vague promises,
- be transparent with users.

### 3. Selective wipe

A good program should support removing **corporate data only**.

Example:

- company emails are removed,
- personal photos remain.

This is important when:

- the device is lost or stolen,
- the employee leaves,
- the device becomes non-compliant.

### 4. Required software levels

A BYOD program can require:

- a minimum operating system version,
- required security applications,
- supported application versions.

Examples:

- allow current OS version and one version back,
- require mobile device management agent,
- require disk encryption if supported.

### 5. Prohibited applications

Some applications may be banned because they create risk.

Examples:

- unmanaged file-sharing apps,
- risky remote access tools,
- apps that disable security controls.

If a prohibited app is detected, the organization may need a response, such as:

- warning the user,
- removing corporate data,
- blocking access,
- reporting the issue.

### 6. Supported hardware

The organization should define which device classes are supported.

Examples:

- approved laptop classes,
- approved phone classes,
- minimum memory or storage requirements,
- supported OS versions.

Not every device ever made can be supported securely.

### 7. Authorized services

Personal devices should use approved corporate services.

Examples:

- approved cloud file sharing,
- approved VPN,
- approved identity provider,
- no unauthorized cloud storage.

If file sharing is allowed, the organization should specify the approved service and monitor for unauthorized alternatives.

## Design principle

> Do not just say **no**. Say **how**.

If the safe path is hard, users will take the unsafe path.  
Make the correct behavior easier and more visible.

## Key takeaway

A BYOD program should not be a “not allowed” statement that is ignored.  
It should be a clear, practical, supported path for users to work safely.

## Previous / Next

[Previous: Endpoint Management Systems](Endpoint-Management-Systems) | [Next: Glossary](Glossary)
