# Skydive on iPhone with Clash Mi

This experimental build uses a route managed by Clash Mi. It has a separate app ID and needs its own pairing. The original build on main is unchanged.

1. Install [Clash Mi](https://apps.apple.com/at/app/clash-mi/id6744321968) on your iPhone. Save [Skydive_Loopback.yaml](../Config/Skydive_Loopback.yaml) with the raw download button. You can also save the profile inside Skydive under **Phone control**.
2. In Clash Mi use **+** and import the file. Alternatively, use **Add Profile Link** with a raw GitHub URL pinned to the build commit. Name it **Skydive Loopback** and select it. Check the profile before enabling it. For the test, disable other profile overrides.
3. Sign and install the unsigned IPA with your own Apple Account, for example with Sideloadly on Windows. Use iOS 27 or later. Enable Developer Mode and [prepare the developer services](setup.md#prepare-developer-services) matching your iOS version. Keep Wi-Fi on and the phone unlocked.
4. Tap **Connect** in Clash Mi and approve its VPN configuration. This can disconnect another VPN. The profile requests a loopback route for only `10.7.0.1/32` and uses direct connections. It lists no remote proxy or DNS server. Clash Mi and iOS control the effective routes and DNS settings.
5. In Skydive, open **Settings → Phone control → Continue**. Allow local network access and tap **Start pairing**. Open **Settings → Privacy & Security → Developer Mode** on the phone and select Skydive. Enter the six-digit code only on this iPhone, then return to the app.
6. Keep your phone upright and try **Settings → Test phone control**. A successful result confirms local screen capture. It does not test a tap or start a ChatGPT session. **Disconnect phone** ends the Skydive connection. Disconnect the VPN separately in Clash Mi.

The app checks for a tunnel route to the device address and uses the original port 49152. It cannot identify which app owns that route. Pair verification is still required. If the check fails, verify the selected profile, Wi-Fi, local network permission and developer services. Never share a pairing code, pairing record or Apple credentials.

For a new build, use **Validate cell-use → Run workflow** on the **clash-mi** branch. The workflow uploads an unsigned IPA. Signing, on-device testing and access to any online service are separate steps.
