# Device Configurations

This folder contains the running configuration of every device used in this lab, exported directly from the Cisco IOS CLI using `show running-config`.

## Purpose

Storing raw device configurations alongside each lab file serves three purposes:

**Transparency** — anyone reviewing this lab can read the exact IOS syntax applied to each device without needing to open Packet Tracer. The configuration is the proof of work. Free of use.

**Reference** — configurations can be copied directly into real Cisco hardware or another simulation environment. What works here works on a real device as intended.

**Version control** — as labs are updated or improved, Git tracks every change made to a configuration over time. This mirrors how professional network teams manage configuration changes in production environments.

## File Naming Convention

Each file is named after the device it belongs to, matching the hostname configured on that device exactly.

Example:
```
Core-SW-01-config.txt
Access-SW-01-config.txt
Edge-RTR-01-config.txt
```

## How Configurations Were Exported

From the CLI of each device:

```
Router# show running-config
```

Output was copied in full and pasted into the corresponding text file. No modifications were made — what is in this folder is exactly what is running on the device in the lab.

## Notes

Passwords in these configurations are either encrypted or placeholder values used for lab purposes only. These configurations are not intended for production deployment without a proper security review.