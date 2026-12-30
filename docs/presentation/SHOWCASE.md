<p align="center"><img src="images/banner-en.png" alt="HiTechCloud cloud servers for WHMCS"></p>

# HiTechCloud cloud servers for WHMCS: showcase

**English** · [Tiếng Việt](SHOWCASE.vi.md) · [Back to README](../../README.md)

WHMCS module for selling virtual machines on an OpenStack based cloud.

Download: [PowerPoint](hitechcloud-whmcs-en.pptx) · [PDF](hitechcloud-whmcs-en.pdf)

## What it is meant to replace

| Before | With this project |
| --- | --- |
| Staff create each VM in the cloud console | CreateAccount builds the VM from flavor, image and network |
| Customers open tickets for a reboot or a console | Start, stop, restart and console buttons in the client area |
| Flavors and images are copied into WHMCS by hand | The add-on loads them from the API and builds configurable options |

## What the code contains

<img src="images/features-en.png" alt="VM lifecycle; Console access; Application Credentials; Resource loading; Configurable options; Update check">

## Creating a VM

<img src="images/flow-en.png" alt="Order paid → Token requested → VM created → Fields saved">

## Where things are

| Part | What it does |
| --- | --- |
| modules/servers | Server module: hitechcloud.php, hooks, AJAX, console sharing, templates |
| modules/servers/*/lib | HiTechCloudAPI (OpenStack client) and HiTechCloudHelper |
| modules/addons | HiTechCloud Manager, the admin add-on |
| Documentation.md, docs/bugs | A code review and notes on fixed bugs |

## If you want to work on it

1. Read the known problems in the README
2. Finish the rename on a development WHMCS
3. Create an Application Credential and use Test Connection

```bash
# WHMCS server settings for this module
Hostname:    cmp.example.com
Username:    <application credential id>
Password:    <application credential secret>
Access Hash: /openstack/14
Secure:      yes

# sign-in URL built from these values
# https://cmp.example.com/openstack/14/v3/auth/tokens
```

## Known problems in this version

- **Mixed function prefixes.** Half of the functions start with hitechcloud_, half with hitechloud_, so WHMCS cannot find all of them
- **Folder names do not match.** The two module folders have another name than the files inside them, but WHMCS needs the names to be equal
- **Undefined constant.** The add-on defines hitechcloud_MODULE_VERSION but reads HITECHCLOUD_MODULE_VERSION, a fatal error on PHP 8

## Deck preview

[<img src="images/deck-en.png" alt="Deck preview">](hitechcloud-whmcs-en.pdf)
