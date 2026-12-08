# Mediastream Roku SDK

Official Mediastream **SceneGraph** SDK for Roku: VOD, live, episodes, and audio with ads (RAF, Google DAI), optional Widevine DRM, analytics, and localization (EN / ES / ES-ES / PT). This guide matches the **current `master`** of the Mediastream Roku SDK package.

## Version

| Field | Value |
|--------|--------|
| **Semantic version** | **9.15.202612080** |
| **Package build** | `202612080` (from SDK `manifest`) |
| **Component library ID** | `MediastreamRokuPlayerSDK` |
| **Core node** | `MediaStreamPlayer` (inside the loaded package) |

---

## Capabilities (SDK `master`)

- **Content types:** VOD (`video`), live (`live-stream`), episode, audio (`audio`)
- **Streaming formats:** HLS (default), DASH (`videoFormat` / `src` keys), MP4, MP3
- **Ads:** Roku Ads Framework (VAST) and **Google DAI** (live + VOD where configured)
- **Google DAI live + DASH:** When `videoFormat` is DASH and the Mediastream API returns `ad_insertion_google.asset_key_dash`, the SDK uses that **DASH asset key** for IMA; otherwise it uses `asset_key` (HLS-oriented key).
- **DRM:** Widevine (`drmData` + `drmToken` for license requests, e.g. Axinom-style headers)
- **Subtitles:** External WebVTT and in-stream EIA-608/708
- **Analytics:** Playback, buffering, errors, device context
- **Up Next:** Next episode flow and overlay hooks
- **Optional:** Nielsen DAR, InTheGame (ITG) interactive ads (when enabled in content/config)

---

## Requirements

Add the following to your channel **`manifest`** (same as the distributable SDK):

```ini
bs_libs_required=roku_ads_lib,googleima3
```

The SDK package may declare **Verimatrix** DRM requirements; include those lines only if your channel uses that stack:

```ini
requires_verimatrix_drm=1
requires_verimatrix_version=1.0
```

| Requirement | Notes |
|-------------|--------|
| Roku OS | SceneGraph; the SDK manifest declares `rsg_version=1.3`, which Roku requires to run on firmware **15.1** or later |
| Libraries | `roku_ads_lib`, `googleima3` (Google IMA DAI) |

---

## Adding the SDK to your project

Download the **`.pkg`** from CDN and host it locally in your project (for example `pkg:/source/packageFile/MediaStreamPlayer.pkg`).

**Latest (floating):**

```text
https://player.cdn.mdstrm.com/roku_sdk/MediaStreamPlayer.pkg
```

**Pinned to 9.15.202612080:**

```text
https://player.cdn.mdstrm.com/roku_sdk/9.15.202612080/MediaStreamPlayer.pkg
```

Typical layout: create `source/packageFile/` at the channel root and place `MediaStreamPlayer.pkg` there.

![Adding the Mediastream package](/images/AddingMediastreampkg.png)

---

## Scene and fields (host app)

In your main scene (e.g. `MainScene.xml`), expose fields the sample app uses for status and position, and a container for the player host node:

```xml
<interface>
  <field id="msPlayerVideoStatus" type="assocarray" alwaysNotify="true"/>
  <field id="msPlayerVideoPosition" type="assocarray" alwaysNotify="true"/>
</interface>
<children>
  <Group id="msRokuPlayerContainer" />
</children>
```

The **reference application** in the SDK repo uses a thin **wrapper** component also named `MediaStreamPlayer` that loads the package via `ComponentLibrary` and then creates `mediastreamRokuPlayerSDK:MediaStreamPlayer`. You can copy that pattern or load the library yourself.

---

## Initialization (ComponentLibrary + SDK player)

1. Set the **URI** of the downloaded `.pkg` (local `pkg:` path or HTTPS URL).
2. Create a `ComponentLibrary` node, set `uri`, and wait until `loadStatus` is `"ready"`.
3. Instantiate the SDK player: `CreateObject("roSGNode", "mediastreamRokuPlayerSDK:MediaStreamPlayer")` (prefix must match your loaded library; the sample uses this casing).
4. Set `content` on that node with the config associative array (see below), then call `startPlayback`.

Minimal BrightScript pattern (aligned with the SDK **Example** `MainScene` / wrapper):

```brightscript
function initPlayer()
    m.SDKPath = "pkg:/source/packageFile/MediaStreamPlayer.pkg"
    if m.mediaStreamPlayer <> invalid
        m.msRokuPlayerContainer.removeChild(m.mediaStreamPlayer)
        m.mediaStreamPlayer = invalid
    end if
    m.mediaStreamPlayer = CreateObject("roSGNode", "MediaStreamPlayer") ' wrapper in sample; or your own host
    m.mediaStreamPlayer.id = "mediaStreamPlayer"
    m.mediaStreamPlayer.callFunc("initializeSDK", m.SDKPath)
    m.msRokuPlayerContainer.appendChild(m.mediaStreamPlayer)
    m.mediaStreamPlayer.observeField("SDKStatus", "onSDKStatusChanged")
end function
```

After `SDKStatus` reports **Loaded**, the sample calls into the wrapper’s `setupPlayer(playerType)` which builds `content` and assigns it to the real SDK node, then `startPlayback`. If you talk to the **SDK node directly**, use:

- `getMediaPlayerConfig()` — returns `msConfig` (defaults + enums).
- Populate `msConfig.mediaStreamPlayerConfig` (or the flat structure your merge uses) with `id`, `type`, `environmentType`, etc.
- Set `player.content = config` and `player.callFunc("startPlayback")`.

---

## Configuration overview

The **`MediastreamPlayerConfig`** shape is documented in detail in the SDK repository [README.md — configuration reference](https://github.com/mediastream/MediastreamPlatformSDKRokuTV/blob/master/README.md#configuration-reference). Summary:

### Required for playback via Mediastream API

- **`id` (string):** Content ID from Mediastream Platform.
- **`type` (string):** One of `video`, `live-stream`, `episode`, `audio`.
- **`environmentType`:** Use your `msConfig.environmentType.PRODUCTION` or `msConfig.environmentType.DEV` (maps to production vs develop API hosts).

### Common optional fields

- **`accessToken`:** For protected / entitlements flows. Tokens are issued **per content**, so a token is only valid for the `id` it was issued for. This is why the default up-next flow cannot play protected episodes: the SDK has no way to obtain the next episode's token. For tokenized catalogs use the custom up-next flow (`customUpnextFeature`), where your app supplies a fresh `accessToken` for each episode through `updateNextEpisode()`.
- **`videoFormat`:** e.g. `msConfig.audioVideoFormat.DASH` for DASH (`mpd`); default is HLS.
- **`adUrl`:** Client-side VAST; platform ads apply when omitted (per SDK behavior).
- **`adConstraints`:** Optional limits for client-side (RAF) ad selection: `maxHeight`, `maxWidth`, `maxBitrate` and `mimeTypes`. When omitted, the SDK leaves size and bitrate unlimited and accepts RAF's default video types plus `audio/mpeg` and `audio/mp4`, so audio-only VAST creatives play. `mimeTypes` replaces that map and must map each MIME type to a RAF stream format **String**, for example `{ "video/mp4": "mp4", "audio/mpeg": "mp3" }`; entries with any other value type are ignored with a warning.
- **`appName` / `appVersion`:** Analytics and ad tagging.
- **`startAt`:** Start position in seconds (e.g. continue watching). Applies to VOD, audio, and live with DVR enabled; on live without DVR it is ignored and playback starts at the live edge. It applies only to the content it is set for: up-next episodes start at 0, unless the custom up-next flow passes the next episode's own `startAt` to `updateNextEpisode()`. A `startAt` at or past the end of the content is ignored.
- **`dvr` / `windowDvr` / `dvrStart` / `dvrEnd`:** Live DVR window parameters when supported.
- **Google DAI:** Values are usually filled from the **Mediastream stream API** (`ad_insertion_google`). For live **DASH + DAI**, ensure `asset_key_dash` is present in the API payload when using DASH; the SDK maps it to `google_dai_assetKeyDash` and selects it when `videoFormat` is DASH.
- **DRM:** `drmData` (Widevine `serverURL` under `widevine`) and `drmToken` as required by your DRM provider (SDK sends the token in the license request path it implements).
- **`languageCode` (string):** UI language for the SDK strings, e.g. the live badge. Use the `msConfig.languageCode` constants: `EN` (`"en"`, default), `ES` (`"es"`, Latin American Spanish), `ES_ES` (`"es-ES"`, Spanish (Spain)) and `PT` (`"pt"`). `"es-ES"` also accepts the Roku locale form `"es_ES"` and case variants such as `"es-es"`.
- **`dualRenderSupported` (boolean):** Declares whether the device can sustain two simultaneous video pipelines. **Leave it unset** — the default is correct on every Roku device. Roku exposes a single video decoder and a single `Video` node, so two pipelines are not representable on the platform; the SDK reports `dual_render=0` on both the content configuration request and the playback URL. Mediastream's streaming service reads that signal to decide between server-guided ad insertion (SGAI) and classic Google DAI, so Roku sessions resolve to Google DAI. Set it explicitly only to force the reported value, which is primarily useful in QA.

> **Fixed in 9.12.202609160.** `startAt` was accepted but not applied on ad-supported VOD, so playback started from the beginning: on the **client-side ad tag** route (`adUrl`, Roku Ads Framework) from 9.6.202608040 through 9.11.202609110, and on the **Google DAI VOD** route in every build that supported it — the stream request always sent `bookmarkTime: 0`. If your channel implements continue-watching over an ad-supported VOD catalog, it did not work on those builds; VOD without ads was never affected. Live with DVR also now honors `startAt`.

> **Changed in 9.15.202612080.** Live starts faster: the SDK starts each live on the bitrate variant this device last played comfortably for that live, instead of letting the player ramp up from the lowest variant. If playback stalls for more than 3 seconds during that start, the SDK reloads the live without the fixed starting variant and adaptive bitrate takes over. The first start of a live on a device behaves as before. There is no configuration change.

> **Fixed in 9.15.202612080.** With Limit Ad Tracking on, the SDK no longer sends its per-device uid as the Google DAI `ppid`; a PPID set by your app is still sent. On live, when the DAI cooldown after a failed stream request ends while the same live is still playing, the SDK now retries DAI once instead of staying on the stream without ads until the viewer reopens it.

> **Changed in 9.14.202612040.** After a failed Google DAI stream request, the SDK skips DAI for that stream for 60 seconds (120 seconds when Google answers 429, too many requests) and plays it without ads, so repeated opens do not keep hitting a stream that is refusing requests. The DAI `ppid` is sent only through `adTagParameters`, and when your app does not set one, the SDK uses a uid that persists on the device.

> **Fixed in 9.14.202610080.** In an up-next chain, every following episode started at the `startAt` set for the first content; an episode shorter than that value ended as soon as it loaded and the chain stopped. Each episode now starts at 0 unless the custom flow passes its own `startAt` (seconds) to `updateNextEpisode()`. The SDK also always sends `ms_device=roku` on the ad map it gets from the Mediastream media API, so ad tags resolve to the Roku platform regardless of the request User-Agent; an `adUrl` set by your app is sent unchanged.

> **Fixed in 9.14.202609291.** When the viewer closed the player (Back, or `forceClosePlayer()`), the SDK did not report the time watched since the last periodic analytics event, which is sent every 30 seconds. The platform's last position could be up to 30 seconds behind, so continue-watching and progress bars showed a stale value. The SDK now sends the final `playing` and `pause` events with the exact position when the player closes. The platform may still take a few seconds to reflect them, so if your app shows progress right after returning from the player, prefer its locally known position.

> **Fixed in 9.14.202609290.** Audio-only VAST prerolls (MediaFiles `audio/mpeg` or `audio/mp4`, for example radio prerolls) did not play: Roku Ads Framework rejected them with error 403 "Couldn't find supported MediaFile", and content started without the ad. RAF's default MediaFile types are video only; the SDK now adds the audio types, without changing how video ads are selected. A publisher `adConstraints.mimeTypes` map with non-String values used to crash the channel inside RAF; those entries are now ignored.

> **Changed in 9.14.202609280.** The SDK manifest now declares `rsg_version=1.3`, as Roku's Static Analysis requires. There is no player behavior change. Roku states that RSG 1.3 requires a minimum firmware of 15.1: set the minimum firmware version of your channel to 15.1 or later in the Roku Developer Dashboard. If Static Analysis reports that your channel `manifest` needs `rsg_version=1.3`, add that line to your own channel manifest too; the SDK package cannot change it for you.

> **Fixed in 9.14.202609240.** When a **Google DAI** stream request failed (for example "The servers response was not valid." or "The stream could not be loaded."), the SDK crashed the channel with a BrightScript runtime error in `DAIPlayerTask.brs` instead of falling back to playback without ads, on both live and VOD, from 9.2.202607080 through 9.14.202609230. This includes the common live flow of a client-side preroll followed by DAI. Now live recovers to the direct stream without ads; VOD no longer crashes, but the player closes. Waiting for the DAI stream manager is also bounded to 15 seconds. If your channel uses Google DAI, update to this build or later.

> **Added in 9.14.202609230.** Spanish (Spain) (`msConfig.languageCode.ES_ES`, `"es-ES"`). It differs from `es` mainly in live wording: the live badge reads `DIRECTO` instead of `EN VIVO`. Existing `es` channels are unchanged.

> **Added in 9.13.202609210.** SGAI is not enabled in production on the server side yet, so setting `dualRenderSupported` does not change playback behavior today — it only changes the capability the SDK reports.

### Debug / measurement

- **`setAdsDebugOutput`**, **`setAdMeasurements`**, **`setJITPods`**
- **Nielsen DAR:** `enableNielsenDAR`, `nielsenAppId` (string), `nielsenProgramId`, `contentGenres`

---

## Event handling (host scene)

Observe SDK status on your host node, and player status on the scene fields you defined:

```brightscript
sub setObservers()
    m.top.observeField("msPlayerVideoPosition", "onMsPlayerVideoPositionChanged")
    m.top.observeField("msPlayerVideoStatus", "onMsPlayerVideoStatusChanged")
end sub

sub onMsPlayerVideoStatusChanged(eventData as dynamic)
    print "MainScene : onMsPlayerVideoStatusChanged "; eventData.getData()
end sub

sub onMsPlayerVideoPositionChanged(eventData as dynamic)
    print "MainScene : onMsPlayerVideoPositionChanged "; eventData.getData()
end sub

sub onSDKStatusChanged(event as dynamic)
    payload = event.getData()
    print "MainScene : onSDKStatusChanged : "; payload
    if payload.status = "Loaded" then m.isSDKLoaded = true
end sub
```

### `infoSDKLog`

The SDK `MediaStreamPlayer` node exposes an `infoSDKLog` field (`assocArray`, `alwaysNotify`) carrying `{ status, message }`, where `status` is `"success"` or `"error"`. Observe it to surface setup and playback-load problems:

```brightscript
m.mediaStreamVideoPlayer.observeField("infoSDKLog", "onSDKInfoLog")

sub onSDKInfoLog(event as dynamic)
    payload = event.getData()
    if payload.status = "error" then print "SDK error: "; payload.message
end sub
```

> **Changed in 9.9.202609030** — `infoSDKLog` now also emits `status: "error"` when **stream data fails to load** (network failure, API error, or an empty content `id`), reporting the reason in `message`. Previously only configuration errors used this field, and a failed load closed the player emitting just `isVideoFinished`. The event and its payload shape are unchanged, so existing handlers keep working; the event simply fires in this additional case. It is emitted **before** the player closes, so `infoSDKLog` arrives ahead of `isVideoFinished`.

---

## Player events (`addEventListener` on SDK `MediaStreamPlayer`)

Subscribe with the SDK node’s `callFunc("addEventListener", eventName, handlerName, contextNode)` (see SDK README for the exact signature). Events include:

| Event | When |
|--------|------|
| `playing` | Playback started or resumed |
| `paused` | Paused |
| `stopped` | Stopped |
| `buffering` | Buffering |
| `timeupdate` | Periodic time / duration updates |
| `error` | Error |
| `ended` | Content finished |
| `bitratechange` | ABR ladder change |
| `seeked` | Seek completed |

> **Fixed in 9.11.202609110.** On VOD played with an ad tag and without Google DAI, these events stopped firing once ad playback took over, from 9.6.202608040 through 9.10.202609040. If your app gates on `ended` to advance to the next title or to close the player, it never fired on that path. Live and Google DAI were not affected.

---

## Example project

The **[Mediastream Roku SDK sample](https://github.com/mediastream/MediastreamPlatformSDKRokuTV)** (`Example/` in the same repository as the SDK) demonstrates VOD, live, episode, AOD, and player-type–specific config under `Example/components/controls/MediaPlayerConfig/`. Use your own **account** and **content IDs** from Mediastream Platform.

[Sample documentation](/roku/MediastreamRokuSample)

---

## Support

For the latest API surface, configuration keys, and troubleshooting, keep this doc in sync with **`README.md`** and **`SDK/manifest`** on **`master`** in [MediastreamPlatformSDKRokuTV](https://github.com/mediastream/MediastreamPlatformSDKRokuTV).
