<div align="center">

<img src="assets/logo-mark.svg" width="88" alt="HotLoop">

# HotLoop

**Automation loops for the real world.**

[Website](https://hotloop.io) &nbsp;·&nbsp; [Docs](https://hotloop.io/docs/) &nbsp;·&nbsp; [Discussions](https://github.com/orgs/HotLoop-io/discussions) &nbsp;·&nbsp; [Reddit](https://www.reddit.com/r/HotLoop/) &nbsp;·&nbsp; [License](https://hotloop.io/license/) &nbsp;·&nbsp; [Business use, via EmberNet](https://embernet.ai)

</div>

---

## What this actually is

Home automation is a toy right up until the day it matters. Then the cloud is down, the integration broke in last week's update, and your freezer is at 14 degrees with nobody told. Industrial automation has the opposite problem. It works, it costs a fortune, and changing one setpoint means a service call.

HotLoop is the thing in the middle that should have existed ten years ago. It reads real equipment over real protocols, keeps the history, raises the alarm, and moves the machine, from a Pi on a shelf to a whole plant floor. Sense, decide, act, and around again, with nobody babysitting it.

Two things make it worth trusting. It won't lie to you: a sensor it can't read shows up as **bad**, never as zero, so a dead thermocouple doesn't page the night shift about a tank that's fine. And it won't move a machine nobody said it could: every write goes through one gate, writes ship switched off, and every refusal gets written down. The whole point is a loop you can walk away from.

There's no dumbed-down home edition and no enterprise edition holding features hostage. The garage and the plant floor run the same code. Who you are decides how you get it, not what it can do.

## The lineup

HotLoop is eight products for the plant floor: four that grow with a site (IoT, Edge, Gateway, and Edge Relay), plus Flow for wiring, Cascade for workflows, HotLoop for CODESYS for the PLC's own screen, and Transmitter for putting a PLC's values on the wire.

They ship on five release lines. **HotLoop core** is IoT, Edge, Gateway, and Edge Relay: one codebase, one version (4.19.10), each product with its own image and chart, all released together from one tag. **Flow** (2.9.1), **Cascade** (1.0.2), **HotLoop for CODESYS** (chart 0.3.1), and **Transmitter** (1.1.0) are their own lines with their own versions. Every core product speaks every protocol HotLoop has, MQTT included. Features split them, protocols don't, so nobody ever has to run the big one just to reach the PLC on their bench.

Release notes and roadmaps, per line: **HotLoop core** has [release notes](https://hotloop.io/releases/core/) and a [roadmap](https://hotloop.io/docs/roadmap/). **Flow** has [release notes](https://hotloop.io/releases/flow/) and a [roadmap](https://hotloop.io/docs/flow/roadmap/). **Cascade** has [release notes](https://hotloop.io/releases/cascade/) and a [roadmap](https://hotloop.io/docs/cascade/roadmap/). **HotLoop for CODESYS** has [release notes](https://hotloop.io/releases/codesys/) and a [roadmap](https://hotloop.io/docs/codesys/roadmap/). **Transmitter** has [release notes](https://hotloop.io/releases/transmitter/) and a [roadmap](https://hotloop.io/docs/transmitter/roadmap/).

| Product | What it is | Status |
|---|---|---|
| **HotLoop IoT** | The automation base, written in Go for OT. Entities, automations, helpers, scripts, the logbook, dashboards, notifications, MCP, and MQTT with discovery for Shelly, ESPHome, Tasmota and Zigbee2MQTT, plus every industrial driver. SQLite or Postgres. | **4.19.10 is out.** [Install it](https://hotloop.io/docs/iot/install/). |
| **HotLoop Edge** | IoT plus the machine layer, Ignition Edge style: HMI, PLCs, CODESYS, Pi PLCs, store-and-forward, and an OPC UA server. SQLite, Postgres or TimescaleDB. | **4.19.10 is out.** [Install it](https://hotloop.io/docs/edge/install/). |
| **HotLoop Gateway** | Everything, plus fleet, multi-site and scheduled reports. The site brain. | **4.19.10 is out.** [Install it](https://hotloop.io/docs/gateway/install/). |
| **HotLoop Edge Relay** | Headless. Polls, forwards over Sparkplug B, buffers to disk when the link dies. No database, no UI, nothing to click wrong. | **4.19.10 is out.** [Install it](https://hotloop.io/docs/edge-relay/install/). |
| **HotLoop Flow** | Node-RED's idea on a runtime that doesn't fall over. One static Go binary, reads your `flows.json` as is, every inbox bounded so one chatty sensor can't OOM-kill the pod, and it won't start without a login. It was Emberwire 0.1.0 before it got the name. | **2.9.1 is out**, at [HotLoop-io/hotloop-flow](https://github.com/HotLoop-io/hotloop-flow). [Install it](https://hotloop.io/docs/flow/install/). |
| **HotLoop Cascade** | The plant talking to everything else. An alarm, a webhook, a schedule or an MQTT burst becomes a batch of items that run through checkpointed steps against real systems, so a dead API or a rebooted box doesn't lose the job. One static Go binary, SQLite or Postgres. | **1.0.2 is out.** The image and chart are public and pull with no login. The source repo is private. [Docs](https://hotloop.io/docs/cascade/overview/), [running it](https://hotloop.io/docs/cascade/running/). |
| **HotLoop for CODESYS** | HotLoop beside a CODESYS runtime, as the operator screen, the alarms, and a second set of eyes on the PLC, set up by itself from a profile. It reads the runtime's variables by the names the programmer gave them, and it writes nothing to the PLC. | **Chart 0.3.1 is out**, wrapping HotLoop 4.19.4. It installs from the EmberCORE App Store, which lists it for EmberNet staff, or with Helm on k3s. Not run yet from the real Store page or on a physical controller. [Install it](https://hotloop.io/docs/codesys/install/). |
| **HotLoop Transmitter** | A library for the CODESYS IDE that publishes a PLC's values as OPC UA PubSub over UDP, written in Structured Text. HotLoop core's UADP subscriber reads it. | **1.1.0 is out.** Every message carries the PLC's clock now, and it installs through the CODESYS Installer from a `.package`. [Install it](https://hotloop.io/docs/transmitter/install/). |

All eight are under the [HotLoop EmberNet Source License 1.0](https://hotloop.io/license/). It is source-available, not open source, and I'm not going to dress it up as anything else. No license keys, nothing unlocks at runtime, and no date on a release that hasn't shipped, because a date we miss is worse than none. [hotloop.io/products](https://hotloop.io/products/) has them side by side.

## Who gets what for free

**Home or lab? It's free, whichever one you use.** Your house, your garage, a bench, a class you teach, or because you felt like tinkering at 1am. No trial, no countdown, no upgrade popup six months in. Schools, nonprofits, and government bodies are free too, for their own operations and mission, with no sign-up.

**Running a business? That goes through [EmberNet](https://embernet.ai).** Internal only, customer-facing, making you money or saving you money, it's business use all the same. Signing up for EmberNet is free, and business use of HotLoop there is unrestricted. If you want support, SLAs, and a warranty, meaning a vendor who picks up the phone instead of a GitHub issue rotting for six months, that's our Official Systems Integrator, [Fireball Industries](https://fireballz.ai).

"Business use" gets fuzzy real fast once somebody starts talking themselves into it, so here's where the line sits:

| Situation | Free | Business, through EmberNet |
|---|:---:|:---:|
| Automating your own house | Yes | |
| A hobby project you're building for fun | Yes | |
| A class project or a student lab | Yes | |
| A school, a nonprofit or a government body, for its own mission | Yes | |
| Running it inside a company, internal only, no customers touching it | | Yes |
| Deploying it as part of a product or service you sell | | Yes |
| A landlord automating a rental property they operate as a business | | Yes |
| A contractor installing and managing it for paying clients | | Yes |

Outside EmberNet, the license does not grant hosting it as a service for other people, reselling it, or embedding it in something you sell, and any other use needs a commercial license from sales@fireballz.ai. Each version also becomes available under AGPL-3.0 or later four years after it is first made public, so nothing here stays locked forever.

Not sure which side you're on? Ask before you build a whole setup on a bad guess. Email support@hotloop.io, or go straight to EmberNet if it smells like a business case. The answer costs you nothing.

The [license](https://hotloop.io/license/) is the legal document, and it wins every argument, including this one. The [terms](https://hotloop.io/terms/) cover the rest. Everything above is us explaining them like people instead of lawyers.

## Why partners, instead of charging for it ourselves

Building good software and running enterprise support contracts are two different jobs, and a team that pretends to do both ends up mediocre at both. EmberNet is where business use of HotLoop happens. Fireball Industries handles support, SLAs, and warranties, the stuff a real company needs before it trusts anything in production. We build the product.

What that buys you: HotLoop stays genuinely free and genuinely capable for homes, labs, schools, nonprofits, and government, instead of everything getting slowly steered toward a paid tier. There's no paid tier to steer toward.

## Where we are right now

**HotLoop core 4.19.10 is out.** It is the multi-arch build of 4.19.8, the same code, with the arm64 image for the Gateway and the arm64 and arm/v7 images for IoT, Edge, and the Edge Relay. Coming from 4.18.11 or earlier, read the [4.19.4](https://hotloop.io/releases/core/#core-4.19.4) and [4.19.8](https://hotloop.io/releases/core/#core-4.19.8) notes before you touch a running plant: 4.19.8 mounts the node's USB and Bluetooth in every chart, which makes the pod root unless you switch it off. The database has been PostgreSQL 17 since 4.18.11, and a box with PostgreSQL 16 data moves itself on its next upgrade, so if you are coming from 4.18.10, read [Upgrading from 4.18.10](https://hotloop.io/docs/gateway/upgrading/#upgrading-from-41810) before you touch a running plant: it needs free disk, it takes as long as a copy of your data, and `helm rollback` to 4.18.10 will not start its database. Coming from 4.18.11, that part is already done. **Since 4.18.10 it's four products,** IoT and Edge came in then, and the Gateway and the Edge Relay ship beside them from the same tag. IoT and Edge are brand new, and the Gateway and the Edge Relay ship beside them from the same tag, same version, each with its own image and its own chart. All four pull with no login:

```
ghcr.io/hotloop-io/hotloop-iot:4.19.10
ghcr.io/hotloop-io/hotloop-edge:4.19.10
ghcr.io/hotloop-io/hotloop:4.19.10
ghcr.io/hotloop-io/hotloop-edge-relay:4.19.10
```

The charts are `hotloop-iot`, `hotloop-edge`, `hotloop`, and `hotloop-edge-relay`, all from one Helm repository: `helm repo add hotloop https://hotloop.io/hotloop/`. For a box outside a cluster, each product has Podman Quadlet units in the `hotloop` repo, and the [Quadlet install guide](https://hotloop.io/docs/install/quadlet/) walks through them. The Gateway kept its old image and chart names, so nobody running it changes a thing. On 4.17.0 the Gateway is a `helm upgrade`, with `--reset-then-reuse-values` and not `--reuse-values`, and a couple of defaults moved, so read [the upgrade](https://hotloop.io/docs/gateway/upgrading/) before you touch a running plant. The code lives in this org at `HotLoop-io/hotloop`, and that repo is private for now.

Which one: IoT is the automation base for a Pi, a NUC, or a box in a closet, and it's the smallest image. Edge goes next to a machine, adds the OPC UA server and Sparkplug publishing, and keeps running when the uplink dies. The Gateway is the site brain, with fleet, multi-site, and scheduled reports. The Edge Relay polls and forwards and has no database and no UI. Every one of them speaks every protocol, so you never step up a product just to reach the PLC on your bench. A product is a build, not a setting: the OPC UA server isn't switched off in IoT, it isn't in the image.

What 4.19 adds on top of 4.18.11:

- **Agents can write now, behind the same gate as the screen.** MCP is on in every product and it writes (4.19.4). With `allowWrites` off nothing writes, agents included, and the endpoint is never open: a bare binary or a Quadlet unit makes a token at its first start.
- **A CODESYS runtime, read by the names the programmer gave its variables.** HotLoop reads and writes it through its own OPC UA server, from the Symbol Configuration. Proven on a real 4.22.0.0 runtime in a container, including a program of over a hundred thousand variables read in 2.4 seconds. Not proven on a physical controller.
- **OPC UA PubSub over UADP, and Kafka.** A device subscribes to a publisher over UDP, and Edge and the Gateway can publish tags as UADP. Proven against open62541 in both directions, not yet against a Siemens or Beckhoff publisher. Readings and the system log can also go to Apache Kafka or Redpanda as a historian target.
- **A scaled tag takes the value you meant.** 55.5 on a tag scaled by 0.1 puts 555 in the register, where it used to put 55, and a count the register can't hold is refused instead of wrapping.
- **The Logbook's Older entries button works, and every tag picker searches the whole plant** (4.19.8). A tester with 2232 tags used to show 200.
- **`hostNetwork`, off by default,** in every chart with a pod, for one that has to hear what its node hears.

And what 4.18.11 added, with what 4.18.10 got you:

- **PostgreSQL 17, with the upgrade built in.** A script copies the old data across with `pg_upgrade` before the database starts, proves the new server opens it, and only then swaps the names. The old directory stays as `pgdata.pg16`, your way back, and yours to delete.
- **SNMP and BACnet/IP, read-only,** through one flow for pointing HotLoop at a device you know the address of. It never sends a SET or writes a BACnet property. Proven in the lab, not on a physical switch or controller yet.
- **Kiosk sign-in, alarm escalation, and a UI that installs on a phone.** A panel asks for a PIN or a badge so the audit trail says who opened the valve. An alarm nobody acknowledges goes to the next person. And ten wrong passwords in a row now lock that account for five minutes on every install.

And from 4.18.10:

- **Four products, four images, four charts, one tag.** `hotloop-iot` and `hotloop-edge` are the new ones.
- **MQTT discovery.** Point ESPHome, Zigbee2MQTT, Tasmota, or a Shelly at the broker and it shows up, reading. It can't command anything until an admin accepts it and arms each point by hand.
- **Historian targets.** Every reading HotLoop keeps also goes to the plant's own PostgreSQL, TimescaleDB, SQL Server, InfluxDB, or MySQL/MariaDB, the same rows with the same quality.
- **The database is a setting.** SQLite, PostgreSQL, or TimescaleDB per product, from the same binary, so a Pi doesn't need a 300 MB database image.
- **Edge keeps the plant running with the WAN dead,** and its store and forward queue survives a boot during an outage, a link that dies without a reset, and a replay that has to outrun the plant.
- **Every box follows `:stable` and updates itself,** and a release that can't start is rolled back. Migrations only add, so that rollback is safe.
- **UniFi on a wall board and a phone.** A network map that zooms, traces for WAN latency and port traffic, and UniFi events in the logbook under the switch they're about.
- **The Edge Relay takes a pushed config live,** with no restart and no lost Sparkplug session.
- **A license change.** 4.18.10 moved all four products to the Business Source License 1.1, and they have since moved again, to the EmberNet Source License 1.0.

Everything that came in 4.17.0 is still in there:

- **Recipes.** Grade A's setpoints off the laminated sheet and into the plant in one go, checked whole, refused whole, and read back from the device. Nobody fat-fingers the changeover at 2am again.
- **Scripts.** Write the CIP cycle once, run it from a screen, a rule, MCP, or its own entity.
- **Blueprints.** Write a rule once with blanks and fill it in per pump. Editing the blueprint on Wednesday doesn't quietly change the rule that was right on Tuesday.
- **Helpers, the logbook, and a real automation language**, so "the pump has been on for five minutes" is one trigger instead of a timer hack.
- **UniFi, read-only.** Switches, ports, PoE, WAN, and clients as tags, so a quiet PLC tells you which port it's on. Its very first real read called our own 5G backup up. It had been dead for two days, and the console's WAN block still said up, which is what HotLoop trusted. The console's health checks knew, so that's what it reads now, and a dead backup reads dead.
- **Device passwords encrypted at rest**, with a key that never sits in the database or a backup.

That sits on 4.16.0's foundation: entities, so the plant has names instead of register addresses, paging over ntfy, Gotify, and Discord with an Acknowledge button that actually acks, and Ignition 8.3.9 reading our OPC UA server end to end.

It took ten tags to get here. 4.18.0 through 4.18.7 and 4.18.9 died in the Test job on real bugs, and a couple of them were bugs in the product that the CI box caught and my lab didn't. 4.18.8 passed Test and I cancelled it by mistake in the middle of publishing, so its four images got pushed as 4.18.8 and no chart and no release ever went out. 4.18.10 supersedes all of them. Migrations 0016 through 0024 run on the first start and migrations only add, but take a `pg_dump` first like always.

What isn't proven yet, because I'm not going to round up: the IoT and Edge Quadlet units haven't been run under systemd except IoT's SQLite one, discovery has been proven against recordings of real devices and not a bench of them, and the 32-bit arm images haven't met a Pi 3 under load. The code is private for now, so [Discussions](https://github.com/orgs/HotLoop-io/discussions) is where questions go.

**HotLoop Flow 2.9.1 is out**, at [HotLoop-io/hotloop-flow](https://github.com/HotLoop-io/hotloop-flow). Flow talks to the PLCs (Modbus TCP, OPC UA, S7, EtherNet/IP, and Sparkplug B), keeps its context across a restart, and shows you where a message went: click a debug message and the editor lights the path it took. It's been under the BSL since 2.2.0, and 2.1.0 and everything before it keep the license they shipped with. Since 2.3.0 it can read and write through HotLoop's write gate, an agent can call a flow as a tool over MCP, and plugins are signed WebAssembly files. 2.5.0 is a new editor that looks like the rest of HotLoop, and the EmberCORE dashboard can sign people in. 2.7.0 added FlowLab, a second way to run a tab for test benches and data loggers, with loops, a serial port, a panel an operator opens on a phone, and a debugger, and 2.8.0 gave it analysis nodes, NI data acquisition, and a TDMS log. 2.9.0 runs the Node-RED connector nodes a plant migration leans on (Modbus, the dashboard, PostgreSQL, and e-mail), so a flow captured from a Node-RED box loads and runs unchanged, and lets a tab bind to a VLAN interface. 2.9.1 does the same for the `modbus-server` node. 2.9.0 and 2.9.1 are amd64 first, and the arm64 build follows in 2.9.2. [The release notes](https://hotloop.io/releases/flow/) have the rest.

**HotLoop Cascade 1.0.2 is out.** 1.0.0 is a new editor and the identity and governance work behind it: SAML, LDAP and Active Directory, SCIM, custom roles, outside secrets, log streaming, and redaction policies. The EmberOps steps are gone in 1.0.0, so a workflow that used one will not start until you replace it with an HTTP step. 1.0.1 made a database blink stop signing people out, and 1.0.2 gave the Code step crypto helpers and lets a public form on another site call a webhook from the browser. Every step is checkpointed, so a `kill -9` in the middle of a run picks up where it left off. 0.1.1 was the first Cascade release, and an earlier 0.1.0 tag never published anything because its chart test failed on a hosted runner. The source repo is private, but the image and the chart are public and pull with no login. [The release notes](https://hotloop.io/releases/cascade/) have the commands.

**HotLoop for CODESYS chart 0.3.1 is out.** It puts HotLoop Edge (4.19.4 underneath) and a provisioner beside a CODESYS runtime on one node. Give it a profile with the device, the variables, the alarms, and the screen, and it sets all of that up by itself, and sets it up again after the runtime restarts. It writes nothing to the PLC. On EmberNet it is an App Store app that the Store lists for staff, and without EmberNet it is Helm on k3s from `https://hotloop.io/hotloop-codesys/`. Nobody has installed it from the real Store page or on a physical controller yet, and the [status page](https://hotloop.io/docs/codesys/where-it-stands/) says so. The source repo is private, and the chart and the provisioner image are public. [The release notes](https://hotloop.io/releases/codesys/) have the rest.

**HotLoop Transmitter 1.1.0 is out.** It is a CODESYS library that publishes a PLC's values as OPC UA PubSub over UDP, in Structured Text, to a unicast address or a multicast group. 1.1.0 stamps every message with the PLC's clock (one second resolution, off with `bTimestamp := FALSE`) and installs through the CODESYS Installer from a `.package`. Read live by HotLoop core's UADP subscriber and by open62541 1.4.9, a stack that is not ours. The source repo is private, and the library and the `.package` are public downloads, listed in [the install page](https://hotloop.io/docs/transmitter/install/). [The release notes](https://hotloop.io/releases/transmitter/) have the rest.

## What lives in this org

| Repo | What it's for |
|---|---|
| `hotloop` | The lineup: IoT, Edge, Gateway, and Edge Relay, one codebase. Private for now, so a link would just 404 on you |
| `hotloop-cascade` | HotLoop Cascade. Private for now, so a link would just 404 on you |
| [`hotloop-flow`](https://github.com/HotLoop-io/hotloop-flow) | HotLoop Flow |
| `hotloop-codesys` | HotLoop for CODESYS. Private for now, so a link would just 404 on you |
| `hotloop-transmitter` | HotLoop Transmitter. Private for now, so a link would just 404 on you |
| [`HotLoop-io`](https://github.com/HotLoop-io/HotLoop-io) | The EmberNet Source License, the brand standard, and the legal home |
| [`docs`](https://github.com/HotLoop-io/docs) | Source for [docs.hotloop.io](https://hotloop.io/docs/) |
| [`HotLoop-io.github.io`](https://github.com/HotLoop-io/HotLoop-io.github.io) | Source for [hotloop.io](https://hotloop.io) |
| [`.github`](https://github.com/HotLoop-io/.github) | Org wide community health files and this homepage |
| [`Discussions`](https://github.com/HotLoop-io/Discussions) | The front door to [org wide Discussions](https://github.com/orgs/HotLoop-io/discussions) |

That last one trips people up, so: Discussions is a GitHub feature that lives at the org level, not inside a repo. The `Discussions` repo holds no conversations. It's a signpost with a README, so anybody scrolling the repo list knows where to click.

## Talk to us

- **Questions, ideas, or just want to talk shop:** [GitHub Discussions](https://github.com/orgs/HotLoop-io/discussions), or [r/HotLoop](https://www.reddit.com/r/HotLoop/) on Reddit
- **Business use of any HotLoop product:** [embernet.ai](https://embernet.ai)
- **Official Systems Integrator:** [Fireball Industries](https://fireballz.ai)
- **Found a security problem:** read [SECURITY.md](./SECURITY.md) and email us privately. Don't post it in public, because the first person to read it might not be us
- **Anything else:** support@hotloop.io

## Contributing

[CONTRIBUTING.md](./CONTRIBUTING.md) covers how to get a change in properly. Flow, the website, and the docs take pull requests right now. The lineup's repo, Cascade's, HotLoop for CODESYS's, and Transmitter's are private for now, so a bug or an idea for either goes in Discussions, where we'll actually see it.

## Code of Conduct

We follow the [Contributor Covenant](./CODE_OF_CONDUCT.md). Be decent to people. It's not a high bar.
