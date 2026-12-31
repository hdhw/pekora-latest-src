# Pekora — Patched Source Code

![Security](https://img.shields.io/badge/Backdoor-Removed-success)
![.NET](https://img.shields.io/badge/.NET-6.0-purple)
![Node.js](https://img.shields.io/badge/Node.js-24.3.0-green)
![Go](https://img.shields.io/badge/Go-Language-blue)

This repository contains a modified version of the Pekora source code, with the known reverse shell backdoor in `Inventory.cs` removed.

## Security Changes

- Removed the hidden backdoor within `GetAssetOwners`.
- Removed unauthorized remote command execution.
- Removed malicious TCP connections and encoded connection details.
- Preserved the original inventory functionality.

## Disclaimer

This repository is provided for educational and security research purposes.

Although the identified backdoor has been removed, the remaining source code has not undergone a comprehensive security audit. Review the code thoroughly before deploying it in any environment.

All credit for the original source code belongs to its respective developers. No ownership of the original project is claimed.
