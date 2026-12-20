# CheckNetworkConnection

HarmonyOS smart watch codelab that watches the device's connectivity with Network Kit and shows one word on screen: `CHECKING`, `CONNECTED` or `DISCONNECTED`. A singleton service registers a `NetConnection`, listens to `netAvailable`, `netUnavailable`, `netCapabilitiesChange`, `netConnectionPropertiesChange` and `netLost`, and on every event re-evaluates the default network (validated capability, bearer type) together with Wi-Fi, cellular data and Bluetooth A2DP state. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page |
| SDK | Compatible HarmonyOS 5.1.0(18); no `targetSdkVersion` set (`build-profile.json5`) |
| Kits | Network Kit (`connection`), Connectivity Kit (`wifiManager`, `access`, `connection`, `constant`), Telephony Kit (`data`), Basic Services Kit |
| Permissions | `ohos.permission.INTERNET`, `ohos.permission.GET_NETWORK_INFO`, `ohos.permission.GET_WIFI_INFO`, `ohos.permission.SET_WIFI_INFO` |
| Third-party packages | None |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Single screen; subscribes to the service and shows `connectionStatus` |
| `entry/src/main/ets/pages/NetworkConnectionService.ets` | Singleton: registers the `NetConnection`, event listeners, Wi-Fi/cellular/Bluetooth checks, status callbacks, `destroy()` |
| `entry/src/main/module.json5` | Device type and permissions |

## How the status is computed

- `CONNECTED` needs both: the default net handle (`netId >= 100`) has `NET_CAPABILITY_VALIDATED`, and at least one of Wi-Fi connected, cellular data connected (`getCellularDataState() === 2`) or Bluetooth A2DP connected.
- A link without validation gives `DISCONNECTED` with the message "There is a connection but not accesible".
- `connectionType` comes from the first bearer type of the default network (0 cellular, 1 Wi-Fi, 2 Bluetooth).
- Only `connectionStatus` is a `@State`; `connectionMessage`, `connectionType` and the per-link flags are computed but not shown.
- `Index.aboutToDisappear` calls `destroy()`, which unregisters the `NetConnection` and clears the callbacks. Keep that pairing if you add pages.

## Build and run

1. Open the repository root in DevEco Studio 5.1.0 or later.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch; toggle Wi-Fi or Bluetooth to see the status change. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
