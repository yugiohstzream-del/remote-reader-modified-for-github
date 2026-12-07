# Remote Smart Card Reader

Allow a host computer to use the smartphone's NFC hardware as contact-less
smartcard reader. On the host computer a special smart card driver,
[vpcd](http://frankmorgner.github.io/vsmartcard/virtualsmartcard/README.html),
must be installed. The app establishes a connection to vpcd over the network
when a contact-less card is detected.

Please refer to [our project's website](http://frankmorgner.github.io/vsmartcard/remote-reader/README.html) for more information.

## About this fork

Modified copy of `remote-reader` from
[frankmorgner/vsmartcard](https://github.com/frankmorgner/vsmartcard)
(GPL-3.0-or-later, see `COPYING`).

Changes compared to upstream:

- *Delay for Card Response* additionally offers 60, 90, 120 and 180 seconds
  (up to 180000 ms) for long card operations such as key generation.
- `IsoDepReader`: an invalid stored value falls back to the default instead of
  crashing; if the NFC service rejects a value above 30000 ms, 30000 ms is used.
  The effective timeout is written to the log.
- `VPCDWorker`: logs how long the card did not answer before a transmit failed
  (diagnostics only).

The VPCD protocol, APDU handling, ATR and Secure Messaging are unchanged.

### Building the APK without a local Android SDK

Open the **Actions** tab, select **Build debug APK**, click **Run workflow**
and download the `remote-reader-debug-apk` artifact when the run has finished.
The APK is signed with a debug key that differs from build to build, so
uninstall a previously installed copy (e.g. from F-Droid) before installing it.
