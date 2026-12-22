# `flyoverhead.openwrt.extroot`

OpenWRT `extroot` configuration
- configure extroot

## Role Variables

| Variable | Description | Status | Type | Default/Example |
| :--- | :--- | :--- | :--- | :--- |
| `extroot_enabled` | Enable extroot configuration | `required` | `boolean` | `false` |
| `extroot_pkgs` | List of packages required for extroot configuration | `required` | `list` | `["kmod-usb-core", "kmod-usb-storage", "kmod-usb2", "kmod-usb3", "block-mount", "kmod-fs-ext4", "e2fsprogs", "parted"]` |
| `extroot_device` | External USB device name. **The whole disk is erased** | `required` | `string` | `sda` |
| `extroot_hotplug_extras_url` | Hotplug helper script, downloaded and executed on the device | `required` | `string` | OpenWrt wiki, see [defaults/main.yml](defaults/main.yml) |
| `extroot_opkg_extras_url` | Opkg helper script, downloaded and executed on the device | `required` | `string` | OpenWrt wiki, see [defaults/main.yml](defaults/main.yml) |

`extroot_configure` in the defaults is internal: the role sets it when extroot is
enabled and not configured yet.

## Dependencies

| Name | Description |
| :--- | :--- |
| `Ansible Role: openwrt` | [Ansible role by gekmihesg](https://github.com/gekmihesg/ansible-openwrt) for managing OpenWRT and derivatives |

## Example Playbook

```yaml
- hosts: openwrt
  roles:
      - role: flyoverhead.openwrt.extroot
```

## Example Vars

```yaml
extroot_enabled: true
extroot_device: "sda"
```

## License

[GNU General Public License v3.0](https://www.gnu.org/licenses/gpl-3.0.txt)

## Author Information

fly0v3rH34D

## References

- https://openwrt.org/docs/guide-user/additional-software/extroot_configuration
- https://openwrt.org/docs/guide-user/advanced/hotplug_extras
- https://openwrt.org/docs/guide-user/advanced/opkg_extras
