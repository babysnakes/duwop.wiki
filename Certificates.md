## Trusting self signed certificate

> Note: This applies to versions from 0.5.0-beta and forward. In the rare
> occasion that you nave earlier version please upgrade.

*Duwop* Handles certificates in the following manner:
* During setup (and every year) we will generate a self-signed CA which you
  should configure your computer and runtimes to trust.
* Every time *Duwop* starts it generates temporary certificate using the above
  created CA for every saved service (accepting names: `<service-name>.test` and
  `*.<service-name>.test` for each service). The implication is that you have to
  perform additional step in order to have new services served with SSL before
  _Duwop_ is restarted because of login or restart. This is indicated when you
  run the `link` or `proxy` _duwopctl_ sub-commands.

### Refreshing the Certificate After Adding New Services

Every time you add a new service (either by running the `link` or `proxy`
sub-commands or by linking a directory manually) it's not automatically accepted
by the HTTPS server (this might change in the future). In order to reload the
certificate please run:

```bash
duwopctl reload-ssl
```


### How to Configure Browsers and Runtimes to Trust Self-Signed Certificate?

During first setup a new CA certificate is generated and added as trusted to
_Keychain Access_. Bellow there are instructions to [delete the
certificate][delcert] and then to [manually configure keychain
access][keychain-conf] if for some reason this didn't work correctly.

[delcert]: #deleting-certificates-from-keychain
[keychain-conf]: #configuring-keychain-access

Trusting self-signed certificate is a moving target. Different browsers and
runtimes have different methods to handle trusting certificates:

* Safari and Chrome seems to trust whatever is configured in *Keychain Access*.
* Firefox has it's own method for handling certificates.
* Some runtimes that come with mac (*ruby*, *python*) support the *Keychain
  Access*, however if you compile your own (or via *homebrew*) they do not trust
  it.
* *Go* compiled via *homebrew* supports *Keychain Access*.
* etc ...

> Please report any additional environment that is/isn't supported by this setup
> and preferably add instructions on how to setup.

#### Manually Configuring Keychain Access[](#cert-help)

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
