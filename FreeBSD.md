# Using Installer

## Install

1. Run the following command: `sh -c 'sh -c "$(curl -sL https://nextdns.io/install)"'`
2. Follow the instructions.

## Upgrade

To upgrade to the last version, simply re-run the installer. If a new version is available, the upgrade action will added to the list of possible actions.

## Troubleshooting

If the installation fail, please the installer in debug mode and contact us at team@nextdns.io with the transcript of the installation:

```
sh -c 'DEBUG=1 sh -c "$(curl -sL https://nextdns.io/install)"'
```

# Manual Install

### 1. Install NextDNS binary

  * Using the FreeBSD package

    ```sh
    # pkg install nextdns
    ```
    > Read more about [Using pkg for Binary Package Management](https://docs.freebsd.org/en/books/handbook/ports/#pkgng-intro) on FreeBSD

  * Using the FreeBSD ports collection

    ```sh
    # cd /usr/ports/dns/nextdns
    # make install
    ```
    > Read more about [Using the Ports Collection](https://docs.freebsd.org/en/books/handbook/ports/#ports-using) on FreeBSD

### 2. Configure NextDNS service

Once installed, either the package or port will provide a sample configuration on `/usr/local/etc/nextdns.conf.example`.

  * Using the defaults and passing your NextDNS configuration ID

    ```sh
    # nextdns install -config <your_nextdns_id>
    ```
    > By default, `nextdns` listens on **localhost** only. Add the `-listen :53` option in order to listen on **all interfaces**.

  * Host mode

    ```sh
    nextdns install \
      -profile <your profile id> \
      -report-client-info \
      -auto-activate
    ```

  * Router mode

    ```sh
    nextdns install \
      -profile <your profile id> \
      -report-client-info \
      -setup-router
    ```
