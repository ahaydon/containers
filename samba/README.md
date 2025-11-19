# Samba file server

## Customising the configuration

To customise the configuration you need to create a `compose.override.yaml` file and add your customisations as environment variables.

A default user is included with the same name as the user that created the container, to change the password for this user you can just redefine the account with a new password.

```yaml
services:
  samba:
    environment:
      ACCOUNT_${USER}: Passw0rd!
```

New users, groups, and shares can be added in a similar way.

```yaml
      GROUP_admins: 1501

      ACCOUNT_root: Passw0rd!
      UID_root: 1004
      GROUPS_root: admins

      SAMBA_VOLUME_CONFIG_private_share: |
        [Private]
          path=/shares/private
          valid users = @admins
          guest ok = no
          read only = no
          browseable = no
```

## Podman rootless

When running rootless containers it is not possible to use well-known ports as root privileges are required to listen on these ports, as such it is necessary to override the ports with a higher number. This can be done with a `compose.override.yaml` file containing the following:

```yaml
services:
  samba:
    ports: !override
      - 1139:139
      - 1445:445
```

Since Windows is not able to use different ports to connect to a file server it is necessary to create destination port translation rules to make the services available on the default ports, this can be done with iptables rules as in the example below.

```sh
sudo iptables -t nat -A PREROUTING -i eth0 -p tcp -m tcp --dport 139 -j REDIRECT --to-ports 1139
sudo iptables -t nat -A PREROUTING -i eth0 -p tcp -m tcp --dport 445 -j REDIRECT --to-ports 1445
```
