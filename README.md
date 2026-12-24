# Ansible role to install and configure Jitsi Meet

[![Build Status](https://github.com/systemli/ansible-role-jitsi-meet/workflows/Integration/badge.svg?branch=main)](https://github.com/systemli/ansible-role-jitsi-meet/actions?query=workflow%3AIntegration)
[![Ansible Galaxy](http://img.shields.io/badge/ansible--galaxy-jitsi_meet-blue.svg)](https://galaxy.ansible.com/systemli/jitsi_meet/)

This role installs and configure [Jitsi Meet](https://jitsi.org/jitsi-meet/) with nginx Webserver and prosody as XMPP Server.

It supports Debian 12 (bookworm) and Debian 13 (trixie), which are also the
distributions tested in CI.

## Role Variables

Set the `jitsi_meet_base_secret` variable from which passwords for the various
internally used accounts are created. Alternatively, set `jitsi_meet_videobridge_secret`,
`jitsi_meet_turn_secret` and `jitsi_meet_videobridge_muc_nickname` directly.

See [`defaults/main.yml`](defaults/main.yml) for further available variables.

`jitsi_meet_config_stun_servers` defaults to the public STUN/TURN server of
jitsi.org. The first entry is also used for the TURN settings in prosody. Set
an empty list to disable STUN and TURN, so no traffic is routed through
third-party servers:

```yaml
jitsi_meet_config_stun_servers: []
```

The TLS configuration of nginx follows the [Mozilla Server Side TLS guidelines](https://ssl-config.mozilla.org/).
`jitsi_meet_nginx_ssl_preset` selects `intermediate` (TLS 1.2 and 1.3, default)
or `modern` (TLS 1.3 only).

To run nginx completely unprivileged (systemd `User=www-data` with
`RuntimeDirectory=nginx`), omit the `user` directive and move the PID file to
a writable directory:

```yaml
jitsi_meet_nginx_user: ""
jitsi_meet_nginx_pid_file: /run/nginx/nginx.pid
```

Prosody logs to `/var/log/prosody` by default, like the Debian package. To
log to syslog instead, so that journald collects the messages under
`prosody.service`, enable:

```yaml
jitsi_meet_prosody_log_to_syslog: true
```

The log files are then no longer written. Files from before the change stay
until you remove them.

### Additional configuration

`jitsi_meet_config_extra` is appended as raw JavaScript to `config.js` after
the `config` object. Use it for options the template does not cover:

```yaml
jitsi_meet_config_extra: |
  config.dynamicBrandingUrl = '/branding/branding.json';
```

`jitsi_meet_nginx_vhost_extra` is added as raw nginx configuration to the
Jitsi Meet server block, before the built-in regex locations. Exact match
locations can replace the files `index.html` includes via SSI, e.g.
`title.html` and `plugin.head.html`, without touching the package files:

```yaml
jitsi_meet_nginx_vhost_extra: |
  location ^~ /branding/ {
      alias /etc/jitsi/meet/branding/;
  }

  location = /plugin.head.html {
      alias /etc/jitsi/meet/branding/plugin.head.html;
  }
```

`jitsi_meet_jvb_conf_extra` is appended as raw [HOCON](https://github.com/jitsi/jitsi-videobridge/blob/master/CONFIG.md)
to `jvb.conf`. Use it for videobridge options the template does not cover, e.g.
to run Jitsi Meet in a private (RFC 1918) network:

```yaml
jitsi_meet_jvb_conf_extra: |
  videobridge.health.require-valid-address = false
```

### Branding

The role does not change files of the `jitsi-meet-web` package. To customize
the look, serve your own files with `jitsi_meet_nginx_vhost_extra` and point
Jitsi Meet to them with `jitsi_meet_config_extra`, e.g. a
[dynamic branding](https://github.com/jitsi/jitsi-meet/blob/master/config.js)
JSON file (`dynamicBrandingUrl`) for colors and logos and a replacement for
`title.html` or `plugin.head.html` for the page title, favicon and CSS.

See [UPGRADE.md](UPGRADE.md) for a complete example and the migration from
4.x, which still changed the package files.

## Dependencies

- [systemli.apt_repositories](https://galaxy.ansible.com/systemli/apt_repositories)

## Download

Download latest release with `ansible-galaxy`

```shell
ansible-galaxy install systemli.jitsi_meet
```

## Example Playbook

```yaml
- hosts: jitsimeetservers
  roles:
     - { role: systemli.letsencrypt }
     - { role: systemli.jitsi_meet }
  vars:
    jitsi_meet_server_name: "meet.example.com"
    letsencrypt_cert:
      name: "{{ jitsi_meet_server_name }}"
      domains:
        - "{{ jitsi_meet_server_name }}"
      challenge: dns
```

## Caveats

A change of the `jitsi_meet_server_name` variable applied on an already
deployed instance is going to break the configuration.

## Tests

We do integration tests with GitHub Actions and Molecule.

Locally, you can test the role with the Docker driver of Molecule:

```shell
pip install molecule "molecule-plugins[docker]" ansible-lint yamllint
molecule test
```

This requires a running Docker (or compatible) container runtime.

## Debugging

For local debugging you can run the following commands:

```shell
molecule converge
molecule login
```

This spins up a Debian 13 container, applies the role and opens a shell in it.

## Remove Jitsi

```shell
sudo apt purge jigasi jitsi-meet jitsi-meet-web-config jitsi-meet-prosody jitsi-meet-turnserver jitsi-meet-web jicofo jitsi-videobridge2 nginx* jitsi* prosody lua5.2
sudo apt autoremove --purge
sudo rm -r /etc/jitsi/ /usr/share/jitsi-meet/ /usr/share/jitsi-videobridge/ /etc/prosody/ /var/lib/prosody/ /etc/apt/sources.list.d/download.jitsi.org.sources /etc/apt/sources.list.d/packages.prosody.im.sources /etc/apt/preferences.d/download.jitsi.org.pref /etc/apt/preferences.d/packages.prosody.im.pref
```

## License

GPLv3

## Author Information

<https://www.systemli.org>
