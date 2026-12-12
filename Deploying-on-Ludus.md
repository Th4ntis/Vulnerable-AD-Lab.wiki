# Deploying on Ludus

Step by step, from an empty range to a running vulnerable AD lab you can attack. Assumes you have finished [[Prerequisites]] and [[Installing the Role]].

In Ludus, your user already owns one **range**. "Building a range" means three things: give it a **config** (which VMs to build), **deploy** it (Ludus creates the VMs, joins the domain, and runs the roles), then **connect** to it over the VPN.

---

## Step 1 — get the range config

A ready-to-use config ships with the role: **`range-config.yml`**. It defines DC01 (DC + CA), SRV02 (member), and kali (attacker). Open it and skim the top comments, then adjust the two things most likely to differ in your environment:

1. **Template names** — must match `ludus templates list`.
2. **Role name** — the `roles: [vulnerable_ad]` entries must match `ludus ansible roles list` (see [[Installing the Role]]).

Full walkthrough of the file and how to customize it: [[Range Configuration]].

> **Tip — back up whatever is in your range first.** Setting a new config replaces the current one. Save the existing config if you want it back:
> ```bash
> ludus range config get > my-previous-config.yml
> ```

## Step 2 — load the config into your range

```bash
ludus range config set -f range-config.yml
```

Then sanity-check what Ludus accepted:

```bash
ludus range config get      # prints the active config
ludus range list            # shows your range number and VM list
```

Note your **range number** — it becomes the second octet of every IP. With range number `2`, DC01 is `10.2.10.10`, SRV02 is `10.2.10.11`, kali is `10.2.10.99`.

## Step 3 — deploy

```bash
ludus range deploy
```

This runs the full pipeline: clone the VMs from templates → configure networking/VLANs → promote DC01 and join SRV02 to `spidersweb.local` → apply the `vulnerable_ad` role to DC01 and SRV02 → apply `ludus_kali_tools` to kali.

Watch it run:

```bash
ludus range logs -f         # follow the Ansible output live
ludus range status          # high-level per-VM / per-stage status
```

A first deploy takes a while (DC promotion reboots, role installs, PSGallery module pulls). When it finishes, `ludus range status` shows every VM **deployed** and the final play recap has no failed tasks.

> **Leave internet on for this first deploy.** The AD CS ESC1–ESC4 and ESC7 steps pull PowerShell modules from the PSGallery on DC01. Do **not** start `ludus testing` mode until after the deploy succeeds. See [[Toggling ADCS ESC Paths]].

## Step 4 — connect to the range

Ludus gives each user a WireGuard VPN into their range:

```bash
ludus user wireguard > ludus.conf       # your VPN config
# import ludus.conf into WireGuard and bring the tunnel up
```

With the tunnel up you can reach the VMs on their `10.<range>.10.x` addresses. Get to the Kali box (RDP/console) and the Windows hosts:

```bash
ludus range access          # shows how to reach each VM (RDP/console creds, etc.)
```

From Kali, jump straight into attacking: [[Attack Paths]]. To prove the vulns landed: [[Verifying the Lab]].

---

## Re-deploying after a change

You rarely need a full rebuild. The flow after editing toggles or `role_vars`:

```bash
ludus range config set -f range-config.yml      # push the edited config
ludus range deploy -t user-defined-roles        # re-run ONLY the roles stage (fast)
```

`-t user-defined-roles` skips VM cloning and domain setup and just re-applies the roles. All tasks in this role are idempotent, so re-running is safe.

> **Important:** this role only **adds** misconfigurations — it never reverses them. Flipping a toggle to `false` and re-running stops it being re-applied, but **does not remove** a misconfiguration that is already on the host. To truly remove one, either manually undo it or rebuild the VM (below). The reversal commands for the ESC paths are on [[Toggling ADCS ESC Paths]].

## Snapshot for testing (after the first deploy)

Once the lab is built and verified, `testing` mode lets you snapshot and cut the VMs off the internet so your attacks run in a sealed environment:

```bash
ludus testing start         # snapshot all VMs + block internet
# ... run your attacks / tooling ...
ludus testing stop          # revert to snapshot + restore internet
```

## Tear down / reset to a clean state

Because the role does not undo its changes, the clean way to reset is to rebuild from template:

```bash
# rebuild one VM from its template (keeps the rest of the range):
ludus range rm -n "<range>-dc01"
ludus range deploy

# or wipe the whole range:
ludus range rm --all
```

Then redeploy from Step 2. Full lifecycle reference: <https://docs.ludus.cloud>.

Next: [[Range Configuration]] · [[Toggling Vulnerabilities]].
