# Re-sign the unsigned OpenPPP2 iOS IPA locally

The GitHub Actions workflow [`.github/workflows/build-ios-ipa.yml`](../.github/workflows/build-ios-ipa.yml) builds an **unsigned** device IPA. That artifact is for packaging checks only. iOS will not install a Network Extension VPN from an unsigned IPA. Re-sign both the host app and the Packet Tunnel extension with your Apple Developer account before installing on a device.

## Download the CI artifact

1. Open the **Build · iOS IPA** run for this branch.
2. Download the `openppp2-ios-unsigned-ipa` artifact.
3. Unzip it to get `OpenPPP2-iphoneos.ipa`, then unpack the IPA:

```sh
mkdir -p /tmp/openppp2-ipa && unzip -q OpenPPP2-iphoneos.ipa -d /tmp/openppp2-ipa
APP=/tmp/openppp2-ipa/Payload/OpenPPP2.app
```

Confirm both bundles are present:

```text
Payload/OpenPPP2.app
Payload/OpenPPP2.app/PlugIns/OpenPPP2PacketTunnel.appex
```

## Entitlements you must keep

Both targets need Network Extension and App Group entitlements:

| Bundle | Entitlements file | Required capabilities |
|---|---|---|
| `OpenPPP2.app` | [`App/OpenPPP2/OpenPPP2.entitlements`](App/OpenPPP2/OpenPPP2.entitlements) | `packet-tunnel-provider`, App Group `group.openppp2` |
| `OpenPPP2PacketTunnel.appex` | [`App/OpenPPP2PacketTunnel/OpenPPP2PacketTunnel.entitlements`](App/OpenPPP2PacketTunnel/OpenPPP2PacketTunnel.entitlements) | `packet-tunnel-provider`, App Group `group.openppp2` |

Default identifiers in the Xcode project:

- Host: `com.tunnel.openppp2`
- Extension: `com.tunnel.openppp2.PacketTunnel`
- App Group: `group.openppp2`

Create matching App IDs, enable **Network Extensions** and **App Groups** on both, and generate a provisioning profile for each bundle ID. If you change the bundle ID, keep the extension ID as `<host>.PacketTunnel` and use the same App Group on both profiles.

## Re-sign with the repo helper

`ios/sign-device-app.sh` signs nested dylibs, frameworks, the `.appex`, then the host app, and applies the two entitlements files:

```sh
security find-identity -v -p codesigning

APP=/tmp/openppp2-ipa/Payload/OpenPPP2.app \
IDENTITY='Apple Development: Your Name (TEAMID)' \
APP_PROFILE=/path/to/OpenPPP2.mobileprovision \
TUNNEL_PROFILE=/path/to/OpenPPP2PacketTunnel.mobileprovision \
./ios/sign-device-app.sh
```

Then package a signed IPA:

```sh
APP_BUNDLE=/tmp/openppp2-ipa/Payload/OpenPPP2.app \
IPA_NAME=OpenPPP2-iphoneos-resigned \
./ios/package-ipa.sh
```

`ios/sign-and-package-ipa.sh` can also sign an existing `.app` and write an IPA, but it applies one `ENTITLEMENTS` file to every signed path. Prefer `sign-device-app.sh` so the host app and Packet Tunnel keep their own entitlements.

Equivalent manual `codesign` order is: nested dylibs and frameworks, then `OpenPPP2PacketTunnel.appex` with the tunnel entitlements and tunnel profile, then `OpenPPP2.app` with the host entitlements and host profile.

## Re-sign with Xcode instead

A cleaner path is to rebuild signed from source on your Mac, using values from **your** developer account:

```sh
OPENSSL_TARBALL=/path/to/openssl-3.6.2.tar.gz ./ios/build-openssl.sh
./ios/build-xcframework.sh

DEVELOPMENT_TEAM=YOUR_TEAM_ID \
OPENPPP2_BUNDLE_ID=com.example.openppp2 \
SDK=iphoneos \
CONFIGURATION=Release \
./ios/App/build-signed.sh
```

That writes `bin/ipa/OpenPPP2-iphoneos-signed.ipa`. See [`App/README.md`](App/README.md) for signing, App Group, and device validation notes.

An unsigned or incorrectly entitled IPA can appear to install while the VPN tunnel still fails to start. After re-signing, install on a registered device and confirm the Packet Tunnel starts.
