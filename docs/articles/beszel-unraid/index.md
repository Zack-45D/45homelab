# Beszel on Unraid

[Beszel](https://beszel.dev) is a lightweight, open source server monitor. It
answers the three questions most people actually have about their server: is
it up, is something maxed out, and is a drive starting to fail. It keeps
history for CPU, memory, disks, network and temperatures, shows per container
stats for every Docker container, reads S.M.A.R.T. data from your drives, and
can send alerts to your phone.

This page sets up the Beszel hub and agent on an Unraid server from Community
Apps, with S.M.A.R.T. drive health working, then tests that it really notices
when something goes wrong.

---

## What this page contains

- How the Beszel hub and agent fit together
- Installing the hub from Community Apps
- Installing the agent on the alpine image with access to your drives, so
  S.M.A.R.T. data shows up
- Checking drive health and fixing drives that don't appear
- Setting up notifications and alerts
- Two quick tests: a CPU spike and a "server down"
- Checking what Beszel itself costs to run

---

## Prerequisites

- **Hardware:** any Unraid server. For drive health, the drives need to be
  visible to Unraid as normal disks (on the motherboard's SATA ports or an HBA
  in IT mode). Drives behind a hardware RAID card may not report S.M.A.R.T.
  data at all. Tested on a 45HomeLab X4.
- **Operating system:** [Unraid](https://unraid.net/) 7.x with the array
  started and Docker enabled (**Settings > Docker > Enable Docker: Yes**).
- **Already installed:** the [Community
  Applications](https://docs.unraid.net/unraid-os/using-unraid-to/run-docker-containers/community-applications/)
  plugin, which gives you the **Apps** tab.
- **Accounts:** none for monitoring. For phone alerts, an account or app for a
  notification service you already use (for example
  [ntfy](https://ntfy.sh) or [Pushover](https://pushover.net)).
- **Skill level:** comfortable editing a container template in the Unraid
  web UI and pasting a few commands into the Unraid terminal (the **>_** icon
  in the top right of the web UI).

---

## How Beszel Fits Together

Beszel comes in two pieces:

| Piece | What it does |
| --- | --- |
| **Hub** | The web dashboard. You log in here, see every system, set up alerts. Default port `8090`. |
| **Agent** | A small program on each machine you want to watch. It reports back to the hub. Default port `45876`. |

On Unraid both are just containers. When you add a system in the hub, the hub
gives you a public key. The agent uses that key to prove it belongs to your
hub, so a random machine on your network can't start reporting in.

If you add a second server or a mini PC later, install another agent there
and it shows up in the same dashboard.

---

## Build the Drive List

The agent needs permission to read each drive. Rather than running it
privileged, you hand it only the drives and the two capabilities it needs.
Build that list first so the template step is a paste.

1. Open the Unraid terminal and check which drives the server sees.

   **Run on: Unraid host (terminal)**

   ```bash
   smartctl --scan
   ls /dev/sd? /dev/nvme? 2>/dev/null
   ```

   You should see every SATA or SAS drive as `/dev/sdX` and every NVMe drive
   as `/dev/nvmeX`. Your Unraid boot USB also shows up as an `sd` device.
   Including it does no harm, or you can leave it out of the list.

2. Build the Extra Parameters line.

   **Run on: Unraid host (terminal)**

   ```bash
   echo "--cap-add SYS_RAWIO --cap-add SYS_ADMIN $(ls /dev/sd? /dev/nvme? 2>/dev/null | sed 's|^|--device |' | tr '\n' ' ')"
   ```

   The output looks something like this:

   ```text
   --cap-add SYS_RAWIO --cap-add SYS_ADMIN --device /dev/sda --device /dev/sdb --device /dev/sdc --device /dev/nvme0
   ```

   Copy it somewhere handy. `SYS_RAWIO` is for reading S.M.A.R.T. data and
   `SYS_ADMIN` is needed for NVMe drives. `/dev/nvme0` is the NVMe controller,
   which is what smartctl wants, not the namespace (`/dev/nvme0n1`).

---

## Install the Hub

1. In the Unraid web UI, open the **Apps** tab and search `beszel`. There are
   two templates: **Beszel** (the hub) and **Beszel Agent**.
2. Install **Beszel**. Leave the defaults: port `8090` and the data path
   `/mnt/user/appdata/beszel/`. That appdata folder is what you back up.
   Click **Apply**.
3. Open the hub in your browser.

   **Run on: workstation (browser)**

   ```text
   http://<server-ip>:8090
   ```

4. Create the admin account on the first screen.

---

## Add the System and Install the Agent

1. In the hub, click **Add System** (top right).
   - **Name:** anything you like, for example the server's name.
   - **Host / IP:** your Unraid server's LAN IP (`<server-ip>`).
   - **Port:** `45876`.
2. Copy the **public key** the dialog shows. Leave the dialog open.
3. Back in Unraid, **Apps** tab, install **Beszel Agent**. Paste the key into
   the **KEY** field.
4. Switch the template to **Advanced View** and make these changes:
   - **Repository:** change `henrygd/beszel-agent:latest` to
     `henrygd/beszel-agent:alpine`. The alpine image includes `smartctl`,
     which the agent needs to read drive health.
   - **Extra Parameters:** paste the line you built earlier.
   - Leave **Network Type** on Host, port `45876`, the Docker socket mapping
     and the root filesystem mapping as they are.
   - Optional, to chart your cache pool or array disks: keep the template's
     `/mnt/cache/.beszel` to `/extra-filesystems/cache` mapping and create the
     folder first (command below). Add another mapping the same way for
     `/mnt/disk1/.beszel` if you want disk1 on the chart too.

     **Run on: Unraid host (terminal)**

     ```bash
     mkdir -p /mnt/cache/.beszel
     ```

   - Optional: add a variable `SMART_INTERVAL` with a value like `5m` if you
     want drive data to refresh more often. The default is once an hour.
5. Click **Apply**. In the docker run command Unraid prints, check that the
   `--device` and `--cap-add` flags are in it.
6. Back in the hub, click **Add System** in the open dialog. The new row
   should turn green within a few seconds.

If the row stays red, open the agent's log (click its icon in the **Docker**
tab, then **Logs**). A key that doesn't match or a typo in the IP is the
usual cause.

---

## Check Drive Health

1. In the hub, click into your server and scroll down to the **S.M.A.R.T.**
   section. Give it a minute after the agent starts.
2. You should see each drive with its model, serial number, temperature,
   power on hours and whether S.M.A.R.T. says it passed.

If some drives are missing, check what the agent container can see. First
find its name, then ask smartctl inside it.

**Run on: Unraid host (terminal)**

```bash
docker ps --format '{{.Names}}' | grep -i beszel
docker exec <agent-container-name> smartctl --scan
docker exec <agent-container-name> smartctl -H /dev/sdb
```

- **`smartctl` not found inside the container:** the repository is still on
  `:latest`. Change it to `:alpine`.
- **The drive isn't listed by `--scan`:** it is missing from Extra
  Parameters. Rebuild the line and apply again.
- **The container sees the drive but Beszel still shows nothing:** add a
  `SMART_DEVICES` variable listing each drive and its type, for example
  `/dev/sdb:sat,/dev/nvme0:nvme`.
- **An NVMe drive shows no data:** some drives only report through the
  namespace. Swap its entry for `--device /dev/nvme0n1:/dev/nvme0`.

---

## Tour the Dashboard

- **Systems table:** one row per system, with CPU, memory, disk, network and
  temperature at a glance, and a dot that shows whether it's up.
- **System page:** charts for CPU, memory, disk usage, disk read and write,
  network and temperatures. The time range menu at the top goes from the last
  hour out to longer ranges.
- **Containers:** every Docker container on the server with its own CPU,
  memory and network use. This is where you find the one container that has
  been slowly eating your RAM.
- **S.M.A.R.T.:** every drive's health on one screen.

---

## Set Up Alerts

A dashboard only helps when you look at it. Alerts are what make monitoring
find you.

1. Beszel sends notifications through Shoutrrr, so it works with most
   services: ntfy, Pushover, Telegram, Discord, Gotify, email, Slack and more.
   Look up the URL format for your service on the [Beszel notifications
   page](https://beszel.dev/guide/notifications).
2. In the hub, go to **Settings > Notifications**, paste that URL, and use
   the test button to make sure it reaches your phone.
3. In the systems table, click the **bell** on your server's row and turn on
   the alerts you want, such as the system going down, CPU, memory, disk
   usage or temperature. For each one, set a threshold and how long it has to
   stay over that line before it alerts you. A sensible starting point is CPU
   at 90% for 10 minutes, so one quick spike doesn't wake you up at night.

With a notification URL set, Beszel also alerts you when a drive's S.M.A.R.T.
check changes from passed to failed. There's nothing extra to configure for
that one.

---

## Test It

A monitor you never tested is a guess. These two tests take a few minutes.

### Test 1: CPU spike

1. Open your server's page in the hub so the CPU chart is on screen.
2. Start a throwaway container that loads every core for three minutes. It
   removes itself when it finishes.

   **Run on: Unraid host (terminal)**

   ```bash
   docker run --rm alpine:3.22 sh -c "apk add --no-cache stress-ng >/dev/null && stress-ng --cpu 0 --timeout 180s"
   ```

   Any current alpine tag works if `3.22` has moved on.

3. Watch the CPU chart climb. If your CPU alert's threshold and duration are
   both met, you get a notification.

### Test 2: Server down

1. In the Unraid **Docker** tab, stop the **Beszel Agent** container. To the
   hub, that looks exactly like the server falling off the network.
2. Watch the dot on the server's row. After a short wait it turns red, and
   with the down alert on, your phone gets a notification.
3. Start the agent again and the row goes back to green.

---

## Check What It Costs to Run

**Run on: Unraid host (terminal)**

```bash
docker stats --no-stream $(docker ps --format '{{.Names}}' | grep -i beszel)
```

This shows the hub's and the agent's current CPU and memory use. On a small
server, a light monitor means more memory left over for your actual apps.

---

## Worth Knowing

- **Doesn't Unraid already do this?** Unraid has notifications built in and
  warns about drive temperatures and some S.M.A.R.T. changes, so turn those on
  either way. By default Unraid shows what is happening right now; the
  Dynamix System Statistics plugin (search for it in the **Apps** tab) adds
  history graphs for the server itself. Beszel adds history for every
  container, configurable alerts and one dashboard for several machines.
- **Beszel or Grafana?** If you want to graph every metric and build the
  perfect dashboard, Prometheus and Grafana are still the answer. Beszel is
  for "is it up, is it maxed out, is a drive dying" with very little setup.
- **New or swapped drives:** add them to the agent's Extra Parameters, or
  they won't show up.
- **RAID cards:** drives behind a hardware RAID controller may not pass
  S.M.A.R.T. data through. An HBA in IT mode, or the motherboard's own ports,
  works.
- **Keep the hub off the internet.** Leave it on your LAN, or reach it over a
  VPN like [Tailscale](https://tailscale.com/download). Don't open a port for
  it on your router.
- **Back up** `/mnt/user/appdata/beszel`. That folder holds your systems,
  history and alert settings.

---

## References

- [Beszel](https://beszel.dev)
- [Beszel releases on GitHub](https://github.com/henrygd/beszel/releases)
- [Beszel S.M.A.R.T. setup](https://beszel.dev/guide/smart-data)
- [Beszel environment variables](https://beszel.dev/guide/environment-variables)
- [Beszel notifications (Shoutrrr URL formats)](https://beszel.dev/guide/notifications)
- [Beszel hub in Community Apps](https://ca.unraid.net/apps/beszel-06ducuk09um0wg)
- [Beszel Agent in Community Apps](https://ca.unraid.net/apps/beszel-agent-15ke9rk0c111ho)
- [ntfy](https://ntfy.sh)
- [Pushover](https://pushover.net)
