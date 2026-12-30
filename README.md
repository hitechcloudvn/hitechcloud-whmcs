<p align="center"><img src="docs/presentation/images/banner-en.png" alt="HiTechCloud cloud servers for WHMCS: WHMCS module for selling virtual machines on an OpenStack based cloud"></p>

# HiTechCloud cloud servers for WHMCS

**English** · [Tiếng Việt](README.vi.md)

This repository contains a WHMCS server module and an admin add-on for reselling HiTechCloud virtual machines. It signs in to OpenStack with an Application Credential, then creates and controls the VM of each service. The code in the main branch is in the middle of a rename and does not run as it is; read the known problems before you install it.

**Showcase**: [features, flow, components](docs/presentation/SHOWCASE.md) · **Overview deck**: [PowerPoint](docs/presentation/hitechcloud-whmcs-en.pptx), [PDF](docs/presentation/hitechcloud-whmcs-en.pdf)

<p align="center"><img src="docs/presentation/images/features-en.png" alt="What the code contains: VM lifecycle; Console access; Application Credentials; Resource loading; Configurable options; Update check"></p>

## How it works

<p align="center"><img src="docs/presentation/images/flow-en.png" alt="Order paid → Token requested → VM created → Fields saved"></p>

> [!WARNING]
> The module does not work as checked out from `main`. See [Known problems](#known-problems) first.

## Known problems

These were found by reading the code of version 3.44:

1. **Function prefixes differ.** In the server module's `hitechcloud.php`, `MetaData`, `ConfigOptions`, `TestConnection`, `CreateAccount` and the resource loaders are named `hitechcloud_*`. `SuspendAccount`, `UnsuspendAccount`, `TerminateAccount`, `ChangePackage`, `ClientArea` and the admin and client buttons are named `hitechloud_*`. WHMCS only calls functions with one prefix.
2. **Folder names do not match.** WHMCS loads `modules/servers/<name>/<name>.php`. The files here are `hitechcloud.php` and `hitechcloud_admin.php`, but the folders that hold them have other names.
3. **Undefined constant.** `hitechcloud_admin.php` defines `hitechcloud_MODULE_VERSION` and then uses `HITECHCLOUD_MODULE_VERSION`. PHP constants are case sensitive, so the add-on stops with an error on PHP 8.

Everything below describes how the module is designed to work once these are fixed.

## Requirements

- WHMCS 8.0 or higher, PHP 7.4 or higher with cURL
- An account on the cloud platform, with API access and an Application Credential

## Server setup

In WHMCS open **Setup > Products/Services > Servers** and add a server:

| Field | Value |
| --- | --- |
| Hostname | The cloud platform's hostname, for example `cmp.example.com` |
| Username | Application Credential ID |
| Password | Application Credential secret |
| Access Hash | The project path, for example `/openstack/14` |
| Secure | On |

To create the credential, sign in to the cloud platform, open your project, go to **Identity > Application Credentials**, and create one with the roles you need. Then press **Test Connection** in WHMCS.

## Product setup

On the **Module Settings** tab choose the flavor, image, network and security groups. Then add three custom fields. The names are case sensitive and all three should be admin only:

| Field name | Type | Stores |
| --- | --- | --- |
| `VM ID` | Text box | UUID of the OpenStack server |
| `Public IPv4` | Text box | Public IPv4 address |
| `Public IPv6` | Text box | Public IPv6 address |

## HiTechCloud Manager

The add-on under **Addons > HiTechCloud Manager** loads images and flavors from the API, sets their prices, creates configurable option groups, and checks for updates. Updates are downloaded from GitHub releases.

## API client

`HiTechCloudAPI` groups its methods as follows:

| Area | Methods |
| --- | --- |
| Server | `createServer`, `getServer`, `deleteServer`, `startServer`, `stopServer`, `rebootServer`, `suspendServer`, `resumeServer`, `shelveServer`, `unshelveServer`, `rebuildServer`, `changePassword` |
| Resize | `resizeServer`, `confirmResize`, `revertResize`, `waitForServerStatus` |
| Console | `getConsoleUrl`, `getConsoleOutput` |
| Network | `listNetworks`, `listExternalNetworks`, `listSecurityGroups`, `assignFloatingIP`, `releaseFloatingIP`, `listServerPorts`, `deletePort` |
| Images, flavors | `listImages`, `getImage`, `listFlavors`, `getFlavor` |
| Volumes | `listVolumeTypes`, `createBootVolume`, `getVolume`, `getServerVolumes`, `extendVolume`, `deleteVolume` |

## Troubleshooting

- **HTTP 405.** The Access Hash is missing the project path. The sign-in URL should look like `https://cmp.example.com/openstack/14/v3/auth/tokens`.
- **Authentication failed.** Check the credential ID, the secret, its roles and the project path.
- **Resources do not load.** Test the server connection first, then read the WHMCS module log.

## More documents

[Documentation.md](Documentation.md) is a detailed code review. [docs/bugs](docs/bugs/client-area-actions-not-working.md) describes a fixed client area bug.

## Contributing and licence

Create a branch, make the change, and open a pull request. The project is MIT licensed, see [LICENSE](LICENSE). Report problems in [GitHub issues](https://github.com/hitechcloudvn/hitechcloud-whmcs/issues).

## Project documents

[License](LICENSE) · [Security policy](SECURITY.md) · [Contributing](CONTRIBUTING.md) · [Code of conduct](CODE_OF_CONDUCT.md) · [Support](SUPPORT.md) · [Changelog](CHANGELOG.md)
