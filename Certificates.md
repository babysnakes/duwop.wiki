## Trusting self signed certificate

*Duwop* Handles certificates in the following manner:
* During setup (and every year) we will generate a self-signed CA which you
  should configure your computer to trust.
* Every time *Duwop* starts it generates temporary certificate using the above
  created CA for every saved service (accepting names: `<service-name>.test` and
  `*.<service-name>.test` for each service). The implication is that you have to
  reload the https service in order to have certificate for newly configured
  services.

### Reloading the Service to Generate Certificates for New Services

Currently the only way to generate certificates for new services is to restart
the entire service. This will change soon.

Restarting the service:
```bash
launchctl unload ~/Library/LaunchAgents/io.duwop.plist
launchctl load ~/Library/LaunchAgents/io.duwop.plist
```


### How to Configure my Macos to Trust My Self-Signed Certificate?

> Update: Actually [powprox][] had it right. Starting at `duwop 0.4.1-beta1`
> setup now installs the certificate correctly (at least for recent versions of
> macos). If Safari/Chrome doesn't work after setup first follow the
> instructions to [delete the certificate][delcert] and then follow the
> instructions to [configure keychain access][keychain-conf].

[delcert]: #deleting-certificates-from-keychain
[keychain-conf]: #configuring-keychain-access

Trusting self-signed certificate is a moving target. I checked how similar
projects ([puma-dev][], [powprox][]) are handling this but this method doesn't
seem to work anymore (see update at the beginning of the section). Also,
different browsers and runtimes have different methods to handle trusting
certificates:
* Safari and Chrome seems to trust whatever is configured in *Keychain Access*.
* Firefox has it's own method for handling certificates.
* Some runtimes that come with mac (*ruby*, *python*) support the *Keychain
  Access*, however if you compile your own (or via *homebrew*) they do not trust
  it.
* *Go* compiled via *homebrew* supports *Keychain Access*.
* etc ...

#### Configuring Keychain Access[](#cert-help)

During setup (unless your indicated to skip TLS) a CA (Certificate Authority)
key/certificate is created. We need to import it to *Keychain Access*.

Open the directory that contains the CA certificate:
```shell
open ~/Library/Application\ Support/io.duwop/
```

Either double click on `cert.pem` or right-click it and select `open with` ->
`Keychain Access`:
![open with](images/open-with.png)

*Keychain Access* will open with the certificate imported. If you have many
certificates or you just can't locate it search for `Duwop` in the search field
(yours will probably show in red as not trusted):
![keychain search](images/keychain-search.png)

Double click on the certificate and a window with certificate info will open. Expand the **Trust** section and select *Always Trust*:
![always trust](images/always-trust.png)

Close the window and approve the dialog box. Now your new certificated is
trusted.

##### Deleting Certificates from Keychain

In order to delete a certificate from *Keychain Access* locate the certificate
bby using the search field (search for `Duwop`), identify the right certificate
to delete (e.g. if you have more then one - old and new - select the expired
one) and press *Backspace*. It will prompt you to approve.

#### Configuring Other Runtimes / Browsers
We will document these as needed. If you know how to configure specific browser
or runtime please open a ticket or update this section.

[powprox]: https://github.com/basecamp/powprox
[puma-dev]: https://github.com/puma/puma-dev
