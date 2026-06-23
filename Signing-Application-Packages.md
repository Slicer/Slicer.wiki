This document outlines the code signing and notarization process for Slicer on [macOS](#macOS) and [Windows](#Windows) platforms.

## macOS

The [Gatekeeper][gatekeeper] feature in macOS helps protect against malicious software. If a user runs an application downloaded from the internet, Gatekeeper verifies the application's digital signature as well as its notarization status and displays a warning if the verification fails. Reasons verification might fail include the app having been tampered with, or the app not having been signed & notarized at all.

The following steps guide the code signing and notarization process for macOS:

[gatekeeper]: https://support.apple.com/guide/security/gatekeeper-and-runtime-protection-sec5599b66df/web

### Code Signing

_The steps described below are expected to be performed by a [@kitware](https://github.com/Kitware) employee and requires to be connected to the internal network._

* SSH to `your.name@sign-srv-mac.kitware.com`.

  _To request an account, email _Kitware IT_ cc'ing _Sam Horvath_ and _Ebrahim Ebrahim_ using the subject `Grant access to sign-srv-mac.kitware.com to Your Name`_
  
  _Once the account is created, log in through the console using RealVNC for full initialization and ensure the home directory created._

* Download signing scripts:

  ```bash
  mkdir -p ~/tmp
  cd ~/tmp

  if [[ ! -e slicer-macos-codesign-scripts ]]; then
    git clone https://github.com/KitwareMedical/slicer-macos-codesign-scripts
  fi
  ```

* Download the unsigned package:

  _Set the `download_url` variable specifying the URL reported on [CDash](https://slicer.cdash.org/index.php?project=SlicerStable) after clicking on the :package: icon._

  ```bash
  download_url=https://slicer-packages.kitware.com/api/v1/file/hashsum/SHA512/17bb74c8fbad8ca11ad47b7209de5349c6561b8712e8161a8800bed045d0c6e821bb18f3ae4a019cf0ce02b5595b12b9d23dc8909ee5043e875731b3d5b985b8/download

  cd ~/tmp
  curl -L# $download_url -O -J
  ```

* Verify the downloaded package:

  _Replace `X.Y.Z` with the expected version._

  ```bash
  PACKAGE_NAME=Slicer
  PACKAGE_VERSION=X.Y.Z

  cd ~/tmp
  shasum -a 512 ./${PACKAGE_NAME}-${PACKAGE_VERSION}-macosx-amd64.dmg
  ```

  _:warning: The computed checksum should match the one specified in the download URL._

* Run signing script:

  _Replace `X.Y.Z` with the expected version._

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

* Generate an app-specific password
  * Your Apple ID needs to be associated with Kitware's provider.
  * Email _Kitware IT_ cc'ing _Sam Horvath_ and _Ebrahim Ebrahim_ using the subject `Add <Your Name> to Kitware's Apple Team` and providing your Apple ID.
  * Visit <https://appleid.apple.com/account/manage> to generate an app-specific password.
  * Enter the name, e.g. `notarytool-credentials`.

* Installing `xcnotary` is **not** needed anymore. See https://github.com/akeru-inc/xcnotary/issues/22#issuecomment-1179170957

### Notarization

_The following steps are expected to be performed by a [@kitware](https://github.com/Kitware) employee and require to be connected to the internal network._

* SSH to `your.name@sign-srv-mac.kitware.com`.

  _Instructions for creating an account are documented in the [Code Signing](#code-signing) section._

* Unlock the keychain:

  ```bash
  security unlock-keychain "$HOME/Library/Keychains/login.keychain"
  ```

  _Source: <https://docs.j7k6.org/osx-keychain-unlock-commandline/>_


* Store the notarization credentials in the keychain:

  ```
  apple_id_email=<your-apple-id>
  team_id=<your-team-id> # "W38PE5Y733" is kitware team ID

  keychain_profile=notarytool-credentials

  xcrun notarytool store-credentials "$keychain_profile" --apple-id "$apple_id_email" --team-id "$team_id"
  ```

  _The requested password corresponds to the application specific one created above in the [Notarization Initial Setup](#notarization-initial-setup)._

* Notarize

  ```bash
  apple_id_email=<your-apple-id>
  team_id=<your-team-id> # "W38PE5Y733" is kitware team ID

  PACKAGE_NAME=Slicer
  PACKAGE_VERSION=X.Y.Z

  keychain_profile=notarytool-credentials

  xcrun notarytool submit ./$PACKAGE_NAME-$PACKAGE_VERSION-macosx-amd64.dmg --keychain-profile "$keychain_profile" --wait
  ```

  _The `--keychain-profile "$keychain_profile"` argument references the app-specific password stored in your keychain using `notarytool store-credentials`._

* Staple

  ```bash
  xcrun stapler staple -v ./$PACKAGE_NAME-$PACKAGE_VERSION-macosx-amd64.dmg
  ```

### Verification

For the signing of a stable release, it is worth verifying that things will pass the Gatekeeper.

* Check the dmg file

  ```bash
  DMG="./$PACKAGE_NAME-$PACKAGE_VERSION-macosx-amd64.dmg"
  
  codesign --verify --deep --strict --verbose=2 "$DMG"
  codesign -dv --verbose=4 "$DMG"
  xcrun stapler validate -v "$DMG"
  spctl --assess --type open --context context:primary-signature --verbose=4 "$DMG"
  ```

* Check the app bundle inside the dmg

  ```bash
  # Mount the DMG read-only, without opening Finder.
  hdiutil attach -readonly -nobrowse "$DMG"
  
  # Adjust this if needed to the actual /Volumes path printed by hdiutil
  MOUNT="/Volumes/$PACKAGE_NAME-$PACKAGE_VERSION-macosx-amd64"
  
  # Confirm the app is there.
  ls "$MOUNT"
  
  # Point to the app bundle inside the mounted DMG.
  APP="$MOUNT/Slicer.app"
  
  # Verify the app bundle signature
  codesign --verify --deep --strict --verbose=2 "$APP"
  
  # Inspect what identity signed it:
  codesign -dv --verbose=4 "$APP"
  
  # This is the actual Gatekeeper check; if this passes we are good.
  spctl --assess --type execute --verbose=4 "$APP"
  
  # Unmount
  hdiutil detach "$MOUNT"
  ```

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

### Code Signing Details

This section provides additional details that may be helpful to better understand the signing process.

#### Developer ID certificate

A `Developer ID certificate` is required to sign an application for distribution outside of the Mac App Store. Once a Slicer package is signed with this type of certificate, Gatekeeper's verification will succeed and users will be able to run the application without warnings.

Only the team agent for an organization in the Apple Developer program has authority to create Developer ID certificates. Certificates can be created using Xcode or on the Apple Developer site: https://developer.apple.com/account/mac/certificate/.

There are two types of Developer ID certificates:
* The `Developer ID Application` certificate is used to sign installers in the `.dmg` format.
* The `Developer ID Installer` certificate is used to sign installers in `.pkg` format.

Using a self-signed certificate as opposed to a `Developer ID certificate` is appropriate while testing the packaging process. To create a self-signed certificate, follow the steps in [Obtaining a Signing Identity](https://developer.apple.com/library/archive/documentation/Security/Conceptual/CodeSigningGuide/Procedures/Procedures.html#//apple_ref/doc/uid/TP40005929-CH4-SW30) described in the section titled "To obtain a self-signed certificate using Certificate Assistant."

#### App identifier

Code signing an application requires a unique app identifier. If each new build of an application is signed using the same identifier, Gatekeeper will recognize new builds as being an updated version and will transparently run the updated version as usually without requested verification from the user.

The unique app identifiers are typically hierarchical names in [reverse DNS notation][cfbundleidentifier]. The default value for Slicer is `org.slicer.slicer` and the value for Slicer-based applications is set in the top-level `CMakeLists.txt`.

[cfbundleidentifier]: https://developer.apple.com/documentation/bundleresources/information_property_list/cfbundleidentifier

#### Authentication

Depending on the environment in which code signing is being performed, it may be necessary to take one or more of the following steps to use the codesign tool without user interaction (i.e. authentication):

* Run `security unlock-keychain`
* In Keychain Access, edit the certificate's private key to "allow all applications to access this item" (right click on the private key, then choose Get Info)
* Add the signing certificate to the system keychain instead of the login keychain

### Acknowledgments and History

* 2023

  * Updated the `Notarization` section to use Kitware macOS signing server instead of developer workstation.

  * Added `Code Signing Details` section adapted from `Prerequisites` section originally written by Max Smolens and referenced below. 

* 2022

  * Renamed `macos-codesign-scripts` to `slicer-macos-codesign-scripts`

  * Transferred `macos-codesign-scripts` repository from `jcfr` GitHub user to `KitwareMedical` GitHub organization.

  * Jean-Christophe Fillion-Robin updated entitlements to support installing Slicer extensions or python packages providing unsigned libraries. See [Slicer#6065](https://github.com/Slicer/Slicer/issues/6065#issuecomment-1132504575)

* 2020: Jean-Christophe Fillion-Robin updated the signing script and included the required entitlements to support notarization. 

* 2018: Jean-Christophe Fillion-Robin created `https://github.com/jcfr/macos-codesign-scripts` adapted from an original script contributed by Chuck Atkins.

* 2016: Max Smolens created the original page [https://www.slicer.org/wiki/Documentation/Nightly/Developers/Mac_OS_X_Code_Signing](https://web.archive.org/web/20210117191150/https://www.slicer.org/wiki/Documentation/Nightly/Developers/Mac_OS_X_Code_Signing).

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

* 2016: Max Smolens created the original page [https://www.slicer.org/wiki/Documentation/Nightly/Developers/Windows_Code_Signing](https://web.archive.org/web/20211127050601/https://www.slicer.org/wiki/Documentation/Nightly/Developers/Windows_Code_Signing).
