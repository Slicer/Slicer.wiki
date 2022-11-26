
## macOS

### Code Signing

_The steps described below are expected to be performed by a [@kitware](https://github.com/Kitware) employee and requires to be connected to the internal network._

* SSH to `your.name@sign-srv-mac.kitware.com`.

  _To request an account, email _Kitware Sysadmin_ cc'ing _Jean-Christophe Fillion-Robin_ and _Sam Horvath_ using the subject `Grant access to sign-srv-mac.kitware.com to Your Name`_

* Download signing scripts

  ```bash
  mkdir -p ~/tmp
  cd ~/tmp
  if [[ ! -e slicer-macos-codesign-scripts ]]; then
    git clone https://github.com/KitwareMedical/slicer-macos-codesign-scripts
  fi
  ```

* Download the unsigned package specifying the URL reported on [CDash](https://slicer.cdash.org/index.php?project=SlicerStable) after clicking on the :package: icon.

  For example:

  ```bash
  download_url=https://slicer-packages.kitware.com/api/v1/file/hashsum/SHA512/17bb74c8fbad8ca11ad47b7209de5349c6561b8712e8161a8800bed045d0c6e821bb18f3ae4a019cf0ce02b5595b12b9d23dc8909ee5043e875731b3d5b985b8/download
  curl -L# $download_url -O -J
  ```

* Run signing script replacing `X.Y.Z` with the expected value.

  ```bash
  PACKAGE_NAME=Slicer
  PACKAGE_VERSION=X.Y.Z
  PACKAGE_IDENTIFIER=org.slicer.slicer
  cd ~/tmp
  ./slicer-macos-codesign-scripts/sign.bash \
    ${PACKAGE_IDENTIFIER} ${PACKAGE_VERSION} \
    "Developer ID Application: Kitware Inc. (W38PE5Y733)" \
    "Developer ID Installer: Kitware Inc. (W38PE5Y733)" \
    ./${PACKAGE_NAME}-${PACKAGE_VERSION}-macosx-amd64.dmg
  ```

### Notarization Initial Setup 

_The following steps are expected to be performed by a [@kitware](https://github.com/Kitware) employee on a macOS workstation._

* Generate an app-specific password
  * Your Apple ID needs to be associated with Kitware's provider.
  * Email _Kitware Sysadmin_ cc'ing _Jean-Christophe Fillion-Robin_ and _Sam Horvath_ using the subject `Add <Your Name> to Kitware's Apple Team` and providing your Apple ID.
  * Visit <https://appleid.apple.com/account/manage> to generate an app-specific password.
  * Enter the name, e.g. `altool-notarize`.

* Then on your macOS workstation:
  * Open _Keychain Access_, use the `+` at the top to add a new entry to the "login" keychain.
  * Enter the name again as the _Keychain Item Name_, e.g. `altool-notarize`.
  * Enter your Apple ID email address as the account name (for human reference?).
  * Enter the password provided by _appleid.apple.com_ as the password.
  * Reference the password on the altool command line as `-p @keychain:altool-notarize`.

* Install `xcnotary`. See https://github.com/akeru-inc/xcnotary

  ```bash
  brew install akeru-inc/tap/xcnotary
  ```

### Notarization

_The following steps are expected to be performed by a [@kitware](https://github.com/Kitware) employee on a macOS workstation and requires to be connected to the internal network._

* Copy the **signed** package from `sign-srv-mac.kitware.com` to your workstation using `scp`

* Unlock the keychain

  ```bash
  security unlock-keychain "$HOME/Library/Keychains/login.keychain"
  ```

  _Source: <https://docs.j7k6.org/osx-keychain-unlock-commandline/>_

* Verify

  ```bash
  PACKAGE_NAME=Slicer
  PACKAGE_VERSION=X.Y.Z

  hdiutil attach ./$PACKAGE_NAME-$PACKAGE_VERSION-macosx-amd64.dmg

  xcnotary precheck ./$PACKAGE_NAME-$PACKAGE_VERSION-macosx-amd64.dmg
  ```

  ```bash
  hdiutil detach /Volumes/$PACKAGE_NAME-$PACKAGE_VERSION-macosx-amd64/
  ```

* Notarize

  ```bash
  appleid=<your-apple-id>

  PACKAGE_NAME=Slicer
  PACKAGE_VERSION=X.Y.Z

  xcnotary notarize ./$PACKAGE_NAME-$PACKAGE_VERSION-macosx-amd64.dmg -d "$appleid" -k altool-notarize
  ```

  _The `-k altool-notarize` argument references the app-specific password in your keychain._

### Notarization Troubleshoot

If notarization returns `Gateway Timeout` and an email titled `Your Mac software was successfully notarized.` was received,
manually perform the stapling using:

```bash
xcrun stapler staple -v ./$PACKAGE_NAME-$PACKAGE_VERSION-macosx-amd64.dmg
```

_Source: <https://developer.apple.com/documentation/security/notarizing_macos_software_before_distribution/customizing_the_notarization_workflow#3087720>_

### Notarization History and Info

You can look at your own notarization history like this:

```
$ xcrun altool --notarization-history -u $appleid -p @keychain:altool-notarize --asc-provider KitwareInc
```

To see detailed results from one of the runs, take its uuid:

```
$ xcrun altool --notarization-info $uuid -u $appleid -p @keychain:altool-notarize
```

It will print out a `LogFileURL` you can visit in a browser to get the results.

### Acknowledgments and History

* 2022

  * Renamed `macos-codesign-scripts` to `slicer-macos-codesign-scripts`

  * The `macos-codesign-scripts` repository was transferred from the `jcfr` GitHub user to the `KitwareMedical` GitHub organization.

  * Jean-Christophe Fillion-Robin updated entitlements to support installing Slicer extensions or python packages providing unsigned libraries. See [Slicer#6065](https://github.com/Slicer/Slicer/issues/6065#issuecomment-1132504575)

* 2020: Jean-Christophe Fillion-Robin updated the signing script and included the required entitlements to support notarization. 

* 2018: Jean-Christophe Fillion-Robin created `https://github.com/jcfr/macos-codesign-scripts` adapted from an original script contributed by Chuck Atkins.

* 2016: Max Smolens created the page [https://www.slicer.org/wiki/Documentation/Nightly/Developers/Mac_OS_X_Code_Signing](https://web.archive.org/web/20210117191150/https://www.slicer.org/wiki/Documentation/Nightly/Developers/Mac_OS_X_Code_Signing).

## Windows

_The steps described below are expected to be performed by a [@kitware](https://github.com/Kitware) employee and requires to be connected to the internal network._

* See https://kwgitlab.kitware.com/software-process/package-signing/-/blob/master/doc/microsoft.md

### Code Signing using SHA-256

For reference, the command below was used to sign the Slicer installers starting with version 4.6.

```
signtool.exe sign /f "C:\Users\dashboard\Downloads\codecert.pfx" /p <password> /fd sha256 /tr http://timestamp.digicert.com /td sha256 /v "C:\Users\dashboard\Downloads\installer.exe"
```

Then, with recent version of Slicer, the use of `/f "C:\path\to\cert.pfx" /p <password>` was switched with `/a` to support use of a hardware token.

```
/f specifies the path to the code signing certificate
/p specifies the password for the code signing certificate
/a select the best signing cert automatically
/fd specifies the file digest algorithm
/tr specifies the URL of the RFC-3161 timestamp server
/td specifies the digest algorithm to be used by the timestamp server
/v displays verbose output
```

### Acknowledgments and History

* 2021: Windows signing semi-automated through private upload on `https://kwgitlab.kitware.com`

* 2019: Windows signing semi-automated through private upload on `https://data.kitware.com`

* 2016: Max Smolens created the page [https://www.slicer.org/wiki/Documentation/Nightly/Developers/Windows_Code_Signing](https://web.archive.org/web/20211127050601/https://www.slicer.org/wiki/Documentation/Nightly/Developers/Windows_Code_Signing).
