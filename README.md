opam-ansible
=========

Manages the installation, switch creation, and configuration of [opam](https://opam.ocaml.org/), the OCaml package manager.

Philosophy
----------

By default, this role **uses your existing opam installation** without modifying anything.
It only acts when you explicitly ask it to. Opam knows how to manage itself — the role
just executes the actions you request.

Requirements
------------

By default (`opam_install_method: existing`), the role requires opam to be already
installed and accessible via PATH. It verifies this with `opam --version` and fails
explicitly if opam is not found.

If you want the role to install opam for you, set `opam_install_method: package_manager`.
You need to know the opam package name for your system (default is `opam`). You can find
it [here](https://opam.ocaml.org/doc/Install.html).

Role Variables
--------------

### Installation method

- `opam_install_method` : How opam is obtained. Default is `existing`.
  - `existing` (default): uses the opam already accessible via PATH. No installation,
    no configuration, no `become`. The role verifies `opam --version` succeeds.
  - `package_manager`: installs opam via the system package manager (apt, dnf, ...).
  - `direct`: **DEPRECATED** — downloads a pinned Linux release binary.
    Will be removed in version 1.0. A warning is displayed when used.

### Installation location (optional)

- `opam_install_location` : Where opam stores its data. Default is `""` (empty — opam decides).
  - `""` (empty, default): opam chooses its own root (usually `~/.opam`). No environment
    override, no `become`.
  - `system_wide`: opam root defaults to `/opt/opam`, managed with `become: root`.
    Configures `/etc/profile.d/opam.sh`, X11 sessions, and sudoers.
  - `user`: opam root defaults to `~/.opam`, managed as the current user.

- `opam_root_location` : Single override for the opam root directory. Default is `""`
  (empty — opam chooses). When set, this path is used as `OPAMROOT` regardless of
  `opam_install_location`.

### Switches and packages

- `opam_switches` : a list of switches to create and configure, each one should have a
  `name`, a `compiler` and a list of `packages` to install. The compiler should be a
  version string (e.g. "4.14.2") or `latest` for the newest compiler available from OPAM's
  configured repositories. `latest` is resolved when creating a new switch; for an existing
  switch, the `latest_mismatch` policy decides what happens when the installed compiler
  is older than the newest available one: `skip` (default, keeps the switch untouched),
  `fail` (aborts the play) or `recreate` (removes and rebuilds the switch with the newest
  compiler). For an explicit compiler version mismatch, `compiler_mismatch` defaults to
  `fail`; set it to `skip` to retain the switch or `recreate` to remove and rebuild it.
  The global default for `latest_mismatch` is the `opam_latest_mismatch` variable
  (default `skip`). The packages should be a list of strings with the package name.
  The default is an empty list (no switch created). For example :
  ```yaml
  opam_switches:
    - name: "default"
      compiler: "4.14.2"
      packages:
        - dune
        - tuareg
        - ocaml-lsp-server
    - name: "bleeding-edge"
      compiler: "5.2.0"
      packages:
        - dune
        - ocaml-lsp-server
        - qcheck
  ```
- `default_switch` : the name of the switch to set as the default. Default is `""`.
  If you don't set it, the role leaves opam's default switch unchanged.
- `opam_upgrade_packages` : whether to run `opam upgrade` on switches after installing
  packages. Default is `true`. Set to `false` to skip upgrade checks entirely
  (faster playbook runs, useful when you pin exact package versions).
- `configure_vscode`, `configure_jupyter` and `configure_user_setup` are boolean variables
  that will configure the corresponding tools for the user. Default is `false`.

### Deprecated variables (direct installation)

These are only used when `opam_install_method: direct` (deprecated):

- `opam_direct_url` and `opam_direct_checksum`: identify and verify a pinned Linux
  OPAM release binary.
- `opam_direct_destination`: where to install the binary (default `/usr/local/bin/opam`).
- `opam_replace_package_managed`: remove a package-manager opam before direct install.

Dependencies
------------

Depends only on the `ansible.builtin` collection.

Remarks
-------

For a system-wide installation (`opam_install_location: system_wide`), the role assumes
you are using `bash` and configures `/etc/profile.d/opam.sh` so all users can access
ocaml without modifying their configuration files. If you want some user to use another
shell, you should add the appropriate command to your shell configuration file if
necessary, either manually or through the `opam init` command. For example, to configure
`zsh` for the current user :

```shell
opam init --shell=zsh
```

Resolving `latest` uses GNU `sort -V`, so targets must be GNU/Linux.

With `latest_mismatch: recreate` (or `compiler_mismatch: recreate`), the existing switch
is removed and rebuilt **before** the requested packages are resolved and installed.
If one of the packages is not compatible with the new compiler (for instance not yet
ported to a fresh OCaml release), the play fails at dependency resolution (`opam` exits
with code 20 and a "no solution" diagnostic) and the machine is left with an empty
switch and no packages. Recovery requires fixing the configuration (pin an explicit
compiler version, or remove/update the incompatible package) and running the play again.
For reproducible classroom machines, an explicit pinned compiler is therefore safer than
`latest` with `recreate`.

Example Playbooks
-----------------

### Default: use existing opam, create switches

```yaml
- hosts: localhost
  roles:
    - role: opam-ansible
      vars:
        opam_switches:
          - name: "default"
            compiler: "4.14.2"
            packages:
              - dune
              - tuareg
              - ocaml-lsp-server
```

### Sysadmin: install via package manager, system-wide

```yaml
- hosts: all
  roles:
    - role: opam-ansible
      vars:
        opam_install_method: package_manager
        opam_install_location: system_wide
        opam_switches:
          - name: "default"
            compiler: "4.14.2"
            packages:
              - dune
              - ocaml-lsp-server
```

### Custom root location

```yaml
- hosts: localhost
  roles:
    - role: opam-ansible
      vars:
        opam_root_location: /custom/opam/root
        opam_switches:
          - name: "default"
            compiler: "5.2.0"
            packages:
              - dune
```

License
-------

CC-BY-4.0

Author Information
------------------

Pierre LE SCORNET (pierre.le-scornet@ac-rennes.fr)
