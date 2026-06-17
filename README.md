# lvps.ldap_389ds

Ansible collection for 389 Directory Server (LDAP) installation and replication.

This collection packages two roles:

- **ldap-389ds.server**: Install and configure 389DS LDAP server
- **ldap-389ds.replication**: Configure replication between 389DS instances

## Installation

```shell
ansible-galaxy collection install lvps.ldap_389ds
```

Or install from source:

```shell
git clone --recursive https://github.com/lvps/collection-lvps-ldap-389ds.git
cd collection-lvps-ldap-389ds
ansible-galaxy collection build
ansible-galaxy collection install lvps.ldap_389ds-*.tar.gz
```

## Usage

### Install and Configure Server

```yaml
- hosts: ldap_servers
  roles:
    - lvps.ldap_389ds.server
```

### Configure Replication

```yaml
- hosts: ldap_servers
  roles:
    - lvps.ldap_389ds.replication
```

## Roles

### ldap-389ds.server

Installs the 389DS server on the target machine(s). See [389ds-server documentation](https://github.com/lvps/389ds-server) for details.

### ldap-389ds.replication

Configures replication between 389DS server instances. See [389ds-replication documentation](https://github.com/lvps/389ds-replication) for details.

## Development

This collection uses git submodules to include the roles. When cloning:

```shell
git clone --recursive https://github.com/lvps/collection-lvps-ldap-389ds.git
```

Or if you already cloned without `--recursive`:

```shell
git submodule update --init --recursive
```

## License

- Apache-2.0 for the collection
- MIT for the replication role
- Apache-2.0 for the server role
