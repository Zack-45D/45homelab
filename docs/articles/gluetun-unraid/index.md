# Gluetun on Unraid

[Gluetun](https://github.com/qdm12/gluetun) is a small container whose only
job is holding a VPN connection. Instead of every app carrying its own VPN,
your apps share Gluetun's network, so everything they send goes through the
tunnel. If the VPN isn't up, nothing gets out. It supports a long list of VPN
providers over WireGuard or OpenVPN, has a firewall based kill switch built
in, and is open source under the MIT licence.

This page sets up Gluetun on Unraid from Community Apps, routes an app through
it, checks that the traffic really leaves through the VPN, and shows how to
move off an all in one VPN image such as the archived binhex
`delugevpn`, `qbittorrentvpn` or `sabnzbdvpn`.

---

## What this page contains

- Why the binhex VPN images are going away, and the options for replacing them
- Installing Gluetun from Community Apps and picking WireGuard or OpenVPN
- Checking that Gluetun connected
- Moving an app's ports onto Gluetun and pointing the app at Gluetun's network
- Checking the app's traffic goes out through the VPN
- Migrating from a binhex VPN image
- How the kill switch works, LAN access, port forwarding and restart order

---

## Prerequisites

- **Hardware:** any Unraid server. Tested on a 45HomeLab X4.
- **Operating system:** [Unraid](https://unraid.net/) 7.x with Docker enabled
  (**Settings > Docker > Enable Docker: Yes**).
- **Already installed:** the [Community
  Applications](https://docs.unraid.net/unraid-os/using-unraid-to/run-docker-containers/community-applications/)
  plugin, which gives you the **Apps** tab, and the app you want to route
  through the VPN (this page uses the
  [jlesage Firefox](https://github.com/jlesage/docker-firefox) container as
  the example).
- **Accounts:** a VPN subscription from a provider Gluetun supports.
  Check your provider's page in the [Gluetun wiki
  providers list](https://github.com/qdm12/gluetun-wiki/tree/main/setup/providers)
  to see whether it uses WireGuard or OpenVPN in Gluetun and which settings it
  needs.
- **Credentials:** an OpenVPN username and password, or a WireGuard private
  key (and for some providers an address) generated on your provider's
  website.
- **Skill level:** comfortable editing a container template in the Unraid
  web UI and running a command in the Unraid terminal (the **>_** icon in the
  top right of the web UI).

---

## Why Move Off the binhex VPN Images

binhex has [announced he is archiving his VPN
images](https://github.com/binhex/documentation/blob/master/docker/various/ARCHIVE.md).
The GitHub repositories go read only, there are no more updates, and the
images are scheduled to be removed on **1 March 2027**. His regular, non VPN
images (deluge, qbittorrent, sabnzbd and the rest) carry on as normal.

A VPN container is a security tool, and one that never gets another fix gets
a little worse every time a provider changes something. After the removal
date, a reinstall or rebuild can't pull the image at all. Moving now, on your
own schedule, beats moving in a hurry later.

The archive notice lists the ways out:

| Option | Good | Catch |
| --- | --- | --- |
| **Unraid's built in WireGuard** (**Settings > VPN Manager**) | Built in, some containers can use the tunnel | No dynamic port forwarding from VPN providers |
| **VPN on your router** | Most control | Most work, depends on your router |
| **hotio's images** | App and VPN in one container, closest to binhex | WireGuard only |
| **Gluetun** | One maintained VPN container, official app images, works with most providers | Ports move to the Gluetun container (covered below) |

This page uses Gluetun, which is the option binhex recommends first.

---

## WireGuard or OpenVPN?

Gluetun asks you to pick one.

- **WireGuard** is newer, a lot less code, connects faster and is usually
  quicker. Use it if your provider supports it in Gluetun.
- **OpenVPN** has been around for a long time and works almost everywhere.
  Some providers only work over OpenVPN in Gluetun (Private Internet Access is
  one), which just means a username and password instead of a key.

Your provider's page in the Gluetun wiki says which to use and lists the
exact variables.

---

## Install Gluetun

1. In the Unraid web UI, open the **Apps** tab, search `gluetun` and install
   **binhex-official-gluetun**.
2. Change **Name** to `gluetun`. Other containers point at Gluetun by this
   name, so a short one saves typos later.
3. Fill in the variables that matter:

   | Variable | What to put |
   | --- | --- |
   | `VPN_SERVICE_PROVIDER` | Your provider, spelled as in the Gluetun wiki, for example `mullvad`, `protonvpn` or `private internet access` |
   | `VPN_TYPE` | `wireguard` or `openvpn`, whichever your provider supports in Gluetun |
   | `OPENVPN_USER`, `OPENVPN_PASSWORD` | Your VPN login (OpenVPN only) |
   | `WIREGUARD_PRIVATE_KEY`, `WIREGUARD_ADDRESSES` | From the WireGuard config you generate on your provider's website (WireGuard only; some providers don't need the address) |
   | `SERVER_COUNTRIES` or `SERVER_REGIONS` | Where your traffic should come out, for example `Canada`. Which one applies depends on the provider |
   | `TZ` | Your time zone, for example `America/Halifax` |

   Treat the credentials like any other password. Don't paste them into
   forum posts or screenshots.

4. Leave these as the template sets them:
   - **Extra Parameters:** `--cap-add=NET_ADMIN --device /dev/net/tun:/dev/net/tun`.
     These are the two permissions Gluetun needs to build a tunnel.
   - The `/gluetun` appdata path and port `8000` (Gluetun's control server).
   - **Health settings.** Gluetun checks the tunnel by connecting to
     `cloudflare.com:443` and `github.com:443` (`HEALTH_TARGET_ADDRESSES`) and
     pinging `1.1.1.1` and `8.8.8.8` (`HEALTH_ICMP_TARGET_IPS`). With
     `HEALTH_RESTART_VPN` on, which is the default, it restarts the VPN
     connection by itself if those checks fail. Leave it on.
5. Click **Apply**.

---

## Check That Gluetun Connected

1. Look for the public IP line in Gluetun's log.

   **Run on: Unraid host (terminal)**

   ```bash
   docker logs gluetun 2>&1 | grep -i "public ip"
   ```

   You should see `Public IP address is ...` followed by an IP and a
   location that match your VPN server, not your home connection. You can
   also read the same log from the **Docker** tab (click the Gluetun icon,
   then **Logs**).

2. For the full details, ask Gluetun which network it's coming from.

   **Run on: Unraid host (terminal)**

   ```bash
   docker exec gluetun wget -qO- https://ipinfo.io/json
   ```

   The `org` field should name your VPN provider, not your home internet
   provider.

If the log shows errors instead, check the provider name, VPN type and
credentials against your provider's page in the Gluetun wiki.

---

## Add the App's Ports to Gluetun

This is the step that trips most people up. Once an app lives inside
Gluetun's network, it doesn't have its own front door any more. Gluetun is the
front door, so the app's ports go on the **Gluetun** container, not the app.

1. In the **Docker** tab, edit **gluetun**.
2. Click **Add another Path, Port, Variable, Label or Device**, set
   **Config Type** to **Port**, and enter the app's web UI port as both
   **Container Port** and **Host Port**. For the jlesage Firefox container
   that's `5800`; for a download client it's its web UI port.
3. Add any other ports the app uses the same way.
4. Click **Apply**.

---

## Point the App at Gluetun

1. Edit the app's container.
2. Set **Network Type** to **Container** and **Container Network** to
   **gluetun**.
3. Remove the app's own port mappings. They live on Gluetun now.
4. Click **Apply**, then open the app using the port you added to Gluetun.

   **Run on: workstation (browser)**

   ```text
   http://<server-ip>:5800
   ```

If your Unraid version has no **Container** network type, set **Network
Type** to **None** and add `--net=container:gluetun` under **Extra
Parameters** (Advanced View).

That's the whole trick: the app has no way out to the internet except
through Gluetun.

---

## Check the App's Traffic Goes Through the VPN

1. If the app has a browser (like Firefox), open `https://ipinfo.io` in it.
   It should show your VPN provider. If it shows your home internet provider,
   stop and check your settings before going any further.
2. Or compare from the terminal. The first command shows the IP every app
   attached to Gluetun uses, the second shows your home connection. They
   should be different.

   **Run on: Unraid host (terminal)**

   ```bash
   docker exec gluetun wget -qO- https://ipinfo.io/ip
   ```

   ```bash
   curl -s https://ipinfo.io/ip
   ```

---

## Migrate From a binhex VPN Image

1. Stop the old binhex VPN container and back up its appdata folder.

   **Run on: Unraid host (terminal)**

   ```bash
   cp -a /mnt/user/appdata/<old-app-folder> /mnt/user/appdata/<old-app-folder>-backup
   ```

2. Install the regular, non VPN version of the same app and point its config
   path at the same appdata folder.
3. Add the app's ports to Gluetun and point the app at Gluetun's network, as
   in the two sections above.
4. Start the app and run the traffic check.
5. Once it works, remove the old binhex VPN container.

---

## Worth Knowing

- **How the kill switch works:** if the tunnel drops while Gluetun is
  running, Gluetun's firewall blocks anything that isn't going into the VPN
  until the connection comes back. If the Gluetun container stops completely,
  the apps attached to it have no network at all, because they borrowed
  Gluetun's. They never fall back to your home connection. It isn't a setting
  you have to remember; it's how the network is built.
- **Restart order:** after Gluetun is restarted or updated, restart the
  containers attached to it too, so they reconnect to its network.
- **LAN access:** Gluetun blocks attached apps from reaching your LAN by
  default. If an app needs to talk to another device or server at home, add
  `FIREWALL_OUTBOUND_SUBNETS` with your home network, for example
  `192.168.1.0/24`. Make sure it doesn't overlap the VPN's own address range.
- **Port forwarding:** if you relied on port forwarding with a binhex image,
  Gluetun can do it for providers that support it with
  `VPN_PORT_FORWARDING=on`. Check your provider's page in the wiki.
- **One Gluetun or many:** one Gluetun for all your apps is simpler. One per
  app means a single VPN hiccup only takes down that app.
- **Tailscale, Pangolin or a WireGuard server** are mostly about getting
  into your network from outside. Gluetun controls how your containers go out
  to the internet. They solve different problems.

---

## References

- [binhex archive notice](https://github.com/binhex/documentation/blob/master/docker/various/ARCHIVE.md)
- [Gluetun on GitHub](https://github.com/qdm12/gluetun)
- [Gluetun wiki](https://github.com/qdm12/gluetun-wiki)
- [Gluetun wiki: VPN providers](https://github.com/qdm12/gluetun-wiki/tree/main/setup/providers)
- [Gluetun wiki: health check options](https://github.com/qdm12/gluetun-wiki/blob/main/setup/options/healthcheck.md)
- [Gluetun wiki: firewall options](https://github.com/qdm12/gluetun-wiki/blob/main/setup/options/firewall.md)
- [Gluetun wiki: VPN port forwarding](https://github.com/qdm12/gluetun-wiki/blob/main/setup/advanced/vpn-port-forwarding.md)
- [binhex-official-gluetun in Community Apps](https://ca.unraid.net/apps/binhex-official-gluetun-0w6o0xu1t8ta5a)
- [jlesage/firefox](https://github.com/jlesage/docker-firefox)
- [ipinfo.io](https://ipinfo.io)
