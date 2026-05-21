# NAT Sharding for MikroTik

Distribute source-NAT across multiple public IPs by deterministically bucketing DHCP clients based on their MAC address. Helps avoid per-IP port exhaustion, CGNAT-style limits, and per-source-IP rate limits on remote services.

## How it works

When a new DHCP lease is bound, the client's MAC address is hashed and the IP is filed into one of N `nat-group-<n>` address lists. The address-list entry timeout is set to match the DHCP lease time. A scheduled refresher script then re-validates each entry against active leases (every half-lease-time) so live clients have their timeouts renewed and dead entries are pruned automatically.

A NAT rule per group source-NATs each address list out a different public IP.

## Files

- `dhcp-script` — runs on every DHCP lease event (`lease-script`). Buckets newly bound MACs into the correct address list and removes entries on release.
- `nat-shard-timer-refresh` — scheduled keepalive. Refreshes timeouts on bucketed entries that still have active leases, and catches any active leases that weren't bucketed (e.g. leases that existed before the script was installed).

## Configuration

Both scripts share three variables at the top — keep them in sync:

- `nGroups` — number of shards / public IPs (default `6`).
- `entryTimeout` — must match your DHCP lease time (default `"1h"`).
- `ouiAllowlist` — list of MAC prefixes (any length, lowercase hex, no colons) to include. Only matching clients are bucketed; everything else is skipped. Example: `"e43883"` matches all MACs starting with `e4:38:83`. To allow multiple OUIs, separate each entry with a comma (the last entry has no trailing comma):

  ```
  :local ouiAllowlist {
      "e43883",
      "001122",
      "aabbcc"
  }
  ```

  Prefixes don't all have to be the same length — each is matched against the MAC independently, so you can mix three-byte OUIs with longer or shorter prefixes as needed.

## Setup

### 1. Add the public IPs to the router

This example assigns each public IP as a `/32` on a loopback interface. Doing it this way means every address in your public block is usable for NAT — if you instead assigned the block as a single subnet on a physical interface, you'd burn the network and broadcast addresses (and on some setups the gateway too) and lose those IPs as potential shard targets. Loopback `/32`s sidestep that entirely and keep the addresses decoupled from any particular physical port. Adjust to your routing setup if it differs.

```
/ip address
add address=<group 0 public IP>/32 comment="nat shard group 0" interface=lo
add address=<group 1 public IP>/32 comment="nat shard group 1" interface=lo
add address=<group 2 public IP>/32 comment="nat shard group 2" interface=lo
add address=<group 3 public IP>/32 comment="nat shard group 3" interface=lo
add address=<group 4 public IP>/32 comment="nat shard group 4" interface=lo
add address=<group 5 public IP>/32 comment="nat shard group 5" interface=lo
```

### 2. Make the IPs routable

Advertise them via OSPF (or whatever routing protocol you use):

```
/routing ospf interface-template
add area=ospf-area-1 cost=10 disabled=no interfaces=all networks=\
    <router ID>/32,<CG-NAT subnet>/24,<group 0 public IP>/32,<group 1 public IP>/32,<group 2 public IP>/32,<group 3 public IP>/32,<group 4 public IP>/32,<group 5 public IP>/32 \
    passive priority=1 type=ptp
```

### 3. Install the DHCP lease script

Using the WinBox GUI:

1. Open **IP → DHCP Server**.
2. Double-click your DHCP server to open its properties.
3. Switch to the **Script** tab.
4. Paste the entire contents of `dhcp-script` into the script field.
5. Click **OK** to save.

No separate entry in **System → Scripts** is needed — the DHCP server runs the inline script on every lease event.

### 4. Install the keepalive script and scheduler

First add the script via the WinBox GUI:

1. Open **System → Scripts**.
2. Click the **+** (Add New) button.
3. Set **Name** to `nat-shard-timer-refresh`.
4. Make sure all policies are checked (`ftp, reboot, read, write, policy, test, password, sniff, sensitive, romon`).
5. Paste the entire contents of `nat-shard-timer-refresh` into the **Source** field.
6. Click **OK** to save.

Then schedule it from the CLI. The interval should be half your DHCP lease time so the script has two chances to refresh before any lease expires (the example below assumes a 1-hour lease):

```
/system scheduler
add interval=30m name=nat-shard-timer-refresh on-event="/system script run nat-shard-timer-refresh" \
    policy=ftp,reboot,read,write,policy,test,password,sniff,sensitive,romon start-time=startup
```

### 5. Seed the address lists

DHCP does **not** re-fire the lease script on renewals, so existing leases won't get bucketed on their own. Run the keepalive once manually after installing to seed the groups from current active leases:

```
/system script run nat-shard-timer-refresh
```

After this, new leases are handled by `dhcp-script` and the scheduler keeps everything refreshed.

### 6. Add the NAT rules

With the address lists populated, add one `src-nat` rule per group to actually shard outbound traffic across the public IPs:

```
/ip firewall nat
add action=src-nat chain=srcnat comment="nat shard group 0" src-address-list=nat-group-0 to-addresses=<group 0 public IP>
add action=src-nat chain=srcnat comment="nat shard group 1" src-address-list=nat-group-1 to-addresses=<group 1 public IP>
add action=src-nat chain=srcnat comment="nat shard group 2" src-address-list=nat-group-2 to-addresses=<group 2 public IP>
add action=src-nat chain=srcnat comment="nat shard group 3" src-address-list=nat-group-3 to-addresses=<group 3 public IP>
add action=src-nat chain=srcnat comment="nat shard group 4" src-address-list=nat-group-4 to-addresses=<group 4 public IP>
add action=src-nat chain=srcnat comment="nat shard group 5" src-address-list=nat-group-5 to-addresses=<group 5 public IP>
```

## Notes

- The keepalive logs under the tag `nat-shard-keepalive` regardless of the script name you choose in RouterOS — that's just a log prefix.
- The hash is a deterministic FNV-style mix, so a given MAC always lands in the same group as long as `nGroups` doesn't change. Changing `nGroups` will reshuffle clients across IPs on their next lease event.
