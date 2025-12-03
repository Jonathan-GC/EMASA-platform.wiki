## Purpose

The purpose of this Guide is to describe in technical terms the steps necessary to install the software referred to Monitor and make it operational.

## Revision history

The Revision history table shows the date, changes, and authors who have worked on this document.

| Version/Change request number | Version date | Description of changes | Author |
| --- | --- | --- | --- |
| 1.0 | 01/12/2025 | First Draft | Eder D. Martínez |

## Intended audience and reading suggestions

This Installation and Deployment Guide is intended to be used by technical stakeholders of the project who will be responsible for planning, performing, or maintaining the installation or deployment, such as the Systems Developers, Site Reliability Engineers (SRE) or Deployment Engineers.

It is intended that stakeholders and software support personnel can read this document and coordinate their efforts in the installation/deployment of the application.

## Technical project stakeholders

This section provides a list of all known stakeholders with an interest in the project.

| Name | E-mail address | Role |
| --- | --- | --- |
| Jemison Montealgre | jeminson00@gmail.com | Product owner |
| Jonathan Gonzalez | jonathangc.awt@gmail.com | Lead Developer |
| Eder Martínez | ederdmc@hotmail.com | Deployment Engineer |
| Luis Varón | luih.pm.14@gmail.com | Software Developer |

## References

| Reference No. | Document | Author(s) |
| --- | --- | --- |
| REF-1 | [Install Hyper-V on Windows](https://learn.microsoft.com/en-us/virtualization/hyper-v-on-windows/quick-start/enable-hyper-v) | Microsoft |
| REF-2 | [How to install Linux on Windows with WSL](https://learn.microsoft.com/en-us/windows/wsl/install) | Microsoft |
| REF-3 | [Enabling Intel VT and AMD-V virtualization hardware extensions in BIOS](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/5/html/virtualization/sect-virtualization-troubleshooting-enabling_intel_vt_and_amd_v_virtualization_hardware_extensions_in_bios#sect-Virtualization-Troubleshooting-Enabling_Intel_VT_and_AMD_V_virtualization_hardware_extensions_in_BIOS) | Red Hat |
| REF-4 | [Install Docker Engine](https://docs.docker.com/engine/install/) | Docker |
| REF-5 | [Overview of Docker Desktop](https://docs.docker.com/desktop/) | Docker |
| REF-6 | [PostgreSQL 16.9 Documentation](https://www.postgresql.org/docs/16/index.html) | PostgreSQL |
| REF-7 | [Install and update Postman](https://learning.postman.com/docs/getting-started/installation/installation-and-updates/) | Postman |
| REF-8 | [How to Install and Use Curl on Ubuntu](https://linuxize.com/post/how-to-install-and-use-curl-on-ubuntu-20-04/) | Linuxize |
| REF-9 | [VIM](https://www.guia-ubuntu.com/index.php/Vim) | Guía Ubuntu |
| REF-10 | [The ChirpStack project](https://www.chirpstack.io/docs/) | ChirpStack |
| REF-11 | [LoRaWAN](https://lora-alliance.org/lorawan-for-developers/) | LoRa Alliance |
| REF-12 | [LoRa](https://www.vencoel.com/que-es-lora-como-funciona-y-caracteristicas-principales/) | VENCO |
| REF-13 | [MQTT Ports: Common Ports and How to Configure and Secure Them](https://www.emqx.com/en/blog/mqtt-ports) | EMQ Technologies |
| REF-14 | [Python documentation](https://www.python.org/doc/) | Python Software Foundation |
| REF-15 | [Django documentation](https://docs.djangoproject.com/en/5.2/) | Django Software Foundation |
| REF-16 | [paho-mqtt](https://pypi.org/project/paho-mqtt/) | Pypi |
| REF-17 | [About SSH](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/about-ssh) | GitHub |
| REF-18 | [About Secrets](https://docs.github.com/en/actions/security-for-github-actions/security-guides/about-secrets) | GitHub |
| REF-19 | [Understanding GitHub Actions](https://docs.github.com/en/actions/about-github-actions/understanding-github-actions) | GitHub |
| REF-20 | [Using secrets in GitHub Actions](https://docs.github.com/en/actions/security-for-github-actions/security-guides/using-secrets-in-github-actions) | GitHub |
| REF-21 | [Using secrets in GitHub Actions](https://docs.github.com/en/actions/security-for-github-actions/security-guides/using-secrets-in-github-actions) | GitHub |
| REF-22 | [Realtime Greenhouse Environment Monitoring Based on LoRaWAN Protocol using Grafana](https://ieeexplore.ieee.org/document/9501628) | M Chw Al Fajar, Octarina Nur Samijayani |
| REF-22 | [Energy-Efficient LoRaWan Communication: Real-Time Applications in Aquaculture](https://ieeexplore.ieee.org/document/10774297) | Lucas Cordova et al |