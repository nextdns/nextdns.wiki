## Router

When installed on a router, NextDNS can apply different profiles based on the LAN client by using conditional configuration parameters. The `-profile` parameter can be specified several times with different profile IDs and conditions. Conditions can be subnet prefixes, IPs or MAC addresses.

Replace each example profile ID with your own. Here, `c2ke6y` represents the default profile.

If, for instance, we want:
* Clients in the `10.0.4.0/24` subnet to have the `SUBNET_PROFILE_ID` profile
* The host with the `00:1c:42:2e:60:4a` MAC address to have the `DEVICE_PROFILE_ID`
  profile
* The rest of the network to have the `c2ke6y` profile

The install command would be as follow:

```
sudo nextdns config set \
    -profile 10.0.4.0/24=SUBNET_PROFILE_ID \
    -profile 00:1c:42:2e:60:4a=DEVICE_PROFILE_ID \
    -profile c2ke6y
sudo nextdns restart
```

Note: the `-setup-router` will auto-detect the type of router and apply the
appropriate changes to integrate with it.

## Host

When running on the local machine, a profile can be selected based on the active user. This works on macOS, Windows and Linux (systemd-logind) only.

If for instance, we want:
* Profile `BOB_PROFILE_ID` when user `bob` is logged and active
* Profile `ALICE_PROFILE_ID` when user `alice` is logged and active
* Profile `c2ke6y` when no user is logged and active

The install command would be as follow:
```
sudo nextdns config set \
    -profile @bob=BOB_PROFILE_ID \
    -profile @alice=ALICE_PROFILE_ID \
    -profile c2ke6y
sudo nextdns restart
```

The default profile is used when no user is currently logged in on the machine.