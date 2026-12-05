# Upgrade

## 4.x to 5.0

The role no longer customizes the look of Jitsi Meet and does not change files
of the `jitsi-meet-web` package anymore.

### Removed

- `jitsi_meet_description`
- `jitsi_meet_title_image`
- `jitsi_meet_title_favicon`
- `jitsi_meet_watermark_file`
- `jitsi_meet_logo_file`
- `jitsi_meet_favicon_file`
- `jitsi_meet_debsums_ignore_custom_assets`
- `files/jitsi-meet-override.css` in the playbook directory is no longer
  picked up

### Replacement

Jitsi Meet has a native branding mechanism: `config.dynamicBrandingUrl` points
to a JSON file with logo, backgrounds and theme colors
([options](https://github.com/jitsi/jitsi-meet/blob/master/config.js),
[theme tokens](https://github.com/jitsi/jitsi-meet/blob/master/resources/custom-theme/custom-theme.json)).
Page title, favicon and additional CSS go into the files `index.html` includes
via SSI. Deploy your files outside the package, e.g. to
`/etc/jitsi/meet/branding/`, and wire them up with the new variables:

| Before | Now |
| --- | --- |
| `jitsi_meet_logo_file`, `jitsi_meet_watermark_file` | `logoImageUrl` in the branding JSON |
| colors in `files/jitsi-meet-override.css` | `customTheme.palette` in the branding JSON |
| other CSS in `files/jitsi-meet-override.css` | `<link rel="stylesheet">` in your own `plugin.head.html` |
| `jitsi_meet_description`, `jitsi_meet_title_image`, `jitsi_meet_title_favicon`, `jitsi_meet_favicon_file` | your own `title.html` |

```yaml
jitsi_meet_config_extra: |
  config.dynamicBrandingUrl = '/branding/branding.json';

jitsi_meet_nginx_vhost_extra: |
  location ^~ /branding/ {
      alias /etc/jitsi/meet/branding/;
  }

  location = /title.html {
      alias /etc/jitsi/meet/branding/title.html;
  }

  location = /plugin.head.html {
      alias /etc/jitsi/meet/branding/plugin.head.html;
  }
```

`jitsi_meet_title` and the `jitsi_meet_interface_*` variables for
`interface_config.js` stay unchanged.

### Cleanup on existing hosts

Files written by earlier versions stay on existing hosts below
`/usr/share/jitsi-meet`. Reinstall the package once to restore the package
files `title.html`, `index.html` (without the `override.css` link),
`images/watermark.png`, `images/jitsilogo.png` and `images/favicon.ico`:

```shell
apt-get install --reinstall jitsi-meet-web
```

`css/override.css` is not part of the package, so the reinstall keeps it.
Remove it manually:

```shell
rm /usr/share/jitsi-meet/css/override.css
```

If `jitsi_meet_debsums_ignore_custom_assets` was enabled, remove the
`/usr/share/jitsi-meet/...` entries from `/etc/debsums-ignore`.
