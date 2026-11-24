The NextDNS installer will not work due to the declarative nature of the paths. Upgrades are handled by the package manager.

Within `/etc/nixos/configuration.nix`:

1. Add `nextdns` to `environment.systemPackages`.
2. Configure the systemd service, replacing `c2ke6y` with your profile ID.
```
services.nextdns = {
  enable = true;
  arguments = [ "-config" "10.0.3.0/24=c2ke6y" "-cache-size" "10MB" ];
};
```
3. Run `nixos-rebuild switch` to install the package and enable the service.