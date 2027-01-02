# Friedinger Configs

[![Release](https://img.shields.io/github/v/release/Friedinger/configs?style=flat-square&color=blue)](https://github.com/Friedinger/configs/releases)
[![Build Status](https://img.shields.io/github/actions/workflow/status/Friedinger/configs/check-release.yml?style=flat-square&label=Check%20and%20Release&color=lime)](https://github.com/Friedinger/configs/actions/workflows/check-release.yml)
[![Last Commit](https://img.shields.io/github/last-commit/Friedinger/configs?style=flat-square&color=orange)](https://github.com/Friedinger/configs/commits/main)
[![License: MIT](https://img.shields.io/github/license/Friedinger/configs?style=flat-square&color=yellow)](LICENSE)

This repository contains the shared GitHub Actions workflows and configurations of Friedinger's projects.

## Structure

- `.github/workflows/action-*.yml`: Reusable workflows for conventions, workflow linting, label and webhook sync and SFTP deployment
- `actions/`: Composite actions, such as workflow linting with arbitre
- `conventions/`: Branch names, labels and automatic labeling
- [`renovate/`](renovate/README.md): Renovate presets

## License

This project is licensed under the [MIT License](LICENSE).
