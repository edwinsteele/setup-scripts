# setup-scripts

Ansible provisioning for the wordspeak webserver and home firewall/gateway.

* `ansible/` - playbooks and roles
* `autoinstall/` - OpenBSD autoinstall confs for bootstrapping new Vultr hosts

## New Vultr host (OpenBSD)

OpenBSD needs hand-installation on Vultr even though pre-built images exist,
because their partitioning scheme only has a single partition.

1. Boot from an ISO with the installation packages (e.g. `install70.iso`).
2. Auto-install using an autoinstall conf. noVNC (used by Vultr) has a paste
   option in the client's pop-out, so you can paste the URL instead of
   typing it: `https://raw.githubusercontent.com/edwinsteele/setup-scripts/master/autoinstall/gemini-install.conf`
3. Detach the ISO (triggers a reboot on Vultr; manual reboot may be needed).

## Provisioning with Ansible

Requires your ssh public key installed on the server under the account
you're provisioning as (root), or pass a different key with
`--private-key=PRIVATE_KEY_FILE`.

```bash
brew install ansible
cd ansible
ansible-galaxy collection install -r requirements.yml
```

Add the new host's IP to `inventory.yml`, under the group matching the type
of install, then run:

```bash
ansible-playbook -u root -i inventory.yml site.yml --limit <limit-criteria>
```

`<limit-criteria>` can be an IP (`192.168.56.101`), a group (`webservers`),
or a combination (`webservers:&192.168.56.101`).

After an OpenBSD release upgrade, move every inventory entry for the host to
the group for its new release before running the playbook. Those groups select
the Python package and interpreter needed by bootstrap. For gateway, move both
the IP and DNS-name entries together; leave them in their current group until
the upgrade is complete.

Gemini's 7.8 to 8.0 upgrade went through 7.9 first, using `sysupgrade`
and completing `sysmerge` and `pkg_add -u` at each release. SSH was unavailable
for several minutes during installation. After the final upgrade, `syspatch`
required another reboot. The 8.0 `sysmerge` SSH configuration prompt needed
review to preserve the existing password and root-login restrictions.
Gateway followed the same upgrade path on 8 December 2026. Its full playbook,
including firewall and UPS roles, succeeded on 8.0 without changes; DHCP, DNS,
PF, forwarding and internet connectivity were checked afterwards. Consult both
OpenBSD upgrade guides and check backups and console access before upgrading a
remote host.

To apply a single role to a host that's already provisioned, add
`--tags <role>` (e.g. `--tags fuel_signal --limit viking.home.wordspeak.org`).
Every role in the `rocky_9` plays has a tag matching its name; on the
OpenBSD plays only some roles do (see `ansible/site.yml`).

> OpenBSD hosts don't have a python interpreter until the `common` play
> installs one, so ansible connectivity can't be tested before that runs.

The `esteele_acct` role reads the controller's public key from
`/Users/esteele/.ssh/`. Host vars select the Voyager public key for Gemini,
gateway, and Viking via `esteele_authorized_key_filename`. Set this variable
for every host that runs the role. The role fails before account setup when the
filename is missing or blank and adds the selected key alongside existing
entries in `authorized_keys`.
For OpenBSD hosts, set `root_authorized_key_filename` in host vars to the
controller's public key for direct root access. Gemini's autoinstall file also
contains Gemini's root public key for the first login.

## After provisioning

See [docs/webserver-post-provision.md](docs/webserver-post-provision.md)
for the manual steps that bring a freshly provisioned webserver into
service (cert sync, site content, DNS cutover).

## One-off PXE reimage

See [ansible/roles/pxe_install/README.md](ansible/roles/pxe_install/README.md)
for reimaging a piece of hardware (e.g. old firewall) via netboot.

## viking: Samba Time Machine server

See [ansible/roles/samba_timemachine/README.md](ansible/roles/samba_timemachine/README.md)
for the reimaged APU3 hardware, now a Rocky Linux Time Machine target.

## viking: Home Assistant

See [ansible/roles/home_assistant/README.md](ansible/roles/home_assistant/README.md)
for Home Assistant Container, running alongside Samba on the same box.
