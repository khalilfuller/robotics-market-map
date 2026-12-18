# Where we left off — 18 Dec 2026

**Live site:** https://khalilfuller.github.io/robotics-market-map/
**Claude artifact:** https://claude.ai/artifact/DkB4hnUpUssNbfrmkYwjKS
**Repo:** https://github.com/khalilfuller/robotics-market-map — **public**

640 companies on the map, 644 in `companies.csv`, 5 tiers, 40 categories.

## Weekly sweep 2026-12-18

Added 3:
- XYZ Robotics: Warehouse & Logistics
- wheel.me: Mobile Bases & AMRs
- Nexus AMR: Robot Operators & RaaS

## Weekly sweep 2026-12-11

Added 8:
- Foundation: Humanoids & Quadrupeds
- PAL Robotics: Humanoids & Quadrupeds
- VinMotion: Humanoids & Quadrupeds
- HIVE Robots: Facilities, Retail & Security
- Corridian: Defense & Aerospace
- OLogic: Contract Manufacturing
- Semio: Dev Tools & Middleware
- Movas AI: Training Data & Demonstration

## 10 Dec 2026: corrections from vendor research

- Shut-down companies stay on the map: set `status` to `shut down` and the name shows a "shut down" tag. First one: Vicarious Surgical (dissolution approved July 2026)
- Duplicate removed: Fourier Intelligence merged into Fourier (fftai.com)
- Moved: Intuition.dev to Robot Operators & RaaS (subscription on partner arms); Theseus Robotics to Facilities, Retail & Security (grocery restocking); Re:Build Manufacturing to Contract Manufacturing
- Ownership: RIVR (Amazon), Teleo (Havoc), Fernride (Quantum Systems), Franka Robotics (Agile Robots), DroneDeploy (Procore), iRobot (Picea Robotics), Zebra Robotics Automation (now Skild AI), Diligent Robotics (Serve Robotics), Berkshire Grey (SoftBank Group), KUKA (Midea), Waymo and Wing (Alphabet)
- Domains corrected: Nimble Robotics, Teleo, Pave Robotics, Neros Technologies, Salem Robotics, Industrial Next, Maven Robotics, Origin, Nautica Technologies, Oso Robotics, AMP Robotics, Cobalt Robotics, Coco Robotics, Zipline, Percepto, Meiko, Maximo
- Domains added: Asylon, FloMobility, Galaxea AI, Inetec, RoBIM Technologies, TechForce Robotics, UVD Robots; unconfirmed (`verify-domain`): Deploy, Libra Robotics, Manifold
- Left for review: Somana, Lux Foods, SubVysion, Most Robotic, Rodeo Robotics, Azalea Robotics may sit in the wrong category; Oso Robotics may be Electric Sheep renamed; BotBuilt may have closed (one unconfirmed source); Scout AI's domain is for sale

## 9 Dec 2026: edits

- Added Relay Robotics (relayrobotics.com): Food & Hospitality, hotel and hospital delivery robots (formerly Savioke)
- Loki Robotics: domain corrected to lokirobotics.co (lokirobotics.com does not resolve)

## Weekly sweep 2026-12-04

Added 3:
- Palatial: Simulation
- Bronti (robotrun.ai): Evaluation & Benchmarks, added on review
- Reservoir Farms (reservoir.co): Agriculture & Landscaping, added on review

## 2 Dec 2026: edits

- Added Somana (somana.tech): Robot Operators & RaaS, pre-launch
- Added Aonics (aonics.ai): Energy & Solar, solar O&M robots as a service
- Mantle: domain found, mantlemachines.com
- Intuition.dev: confirmed as a robot deployer, moved to Humanoids & Quadrupeds
- Genesis AI: moved from Simulation to Humanoids & Quadrupeds (builds the Eno robot end to end); $500M Series A at $3.5B, domain now genesis.ai

## Weekly sweep 2026-11-20

Added 4:
- Anvil Robotics: Arms & Cobots
- Miru: Dev Tools & Middleware
- Bimotal: Actuators & Motion
- Festo: Actuators & Motion

## 14 Nov 2026: Trossen Robotics

Added Trossen Robotics to Arms & Cobots.

## 14 Nov 2026: Contract Manufacturing

New category under Vertical Robotics Companies for firms that build robots and other hardware
for the companies that design them. Added Matter; moved Foundry Robotics in from Metal & Fabrication.

## Weekly sweep 2026-11-13

Added 3:
- GreyOrange: Fleet Ops & Remote Operations
- Ocado Intelligent Automation: Warehouse & Logistics (part of Ocado Group)
- Intuitive: Healthcare & Life Sciences

## Added 2026-11-11

- Tau Robotics: Consumer & Home
- DEEP Robotics: Humanoids & Quadrupeds

## Weekly sweep 2026-11-09

Added 4:
- Fauna Robotics: Humanoids & Quadrupeds (part of Amazon)
- Motherboard Labs: Fleet Ops & Remote Operations
- NorBot: Robot Operators & RaaS
- Helsing: Defense & Aerospace

## 2 Dec 2026 — service lines

New `service_lines` column (plain-English names, `; `-separated) tags the vendors behind each of the
25 robotics service lines in the Robotics Services doc. Search matches it, and the company card shows it.
13 companies added to cover gaps: Nilfisk, Badger Technologies, Zebra Robotics Automation, OTTO Motors,
Fox Robotics, Husqvarna, Meiko, Fizyr, AMP Robotics, Glacier, HP SitePrint, Maximo, Terabase Energy.
New vertical category: Recycling & Waste (AMP, Glacier).

## 6 Nov 2026 — channel and service layer

Market Infrastructure restructured around who owns the customer:
- **Robot Operators & RaaS** (new): own the contract, run several makers' robots as a monthly
  service. Formic (from Finance), Cardinal Robotics (from Field Service), Deploy (from Fleet Ops),
  SoftBank Robotics, TechForce Robotics.
- **Deployment & Field Service**: now strictly subcontracted uptime work for makers. Added Ricoh Service Advantage.
- **Distribution & Dealer Channels** (new): Crickets Continuum, Allied Universal Technology Services,
  Trimble, Motion Automation Intelligence, Applied Industrial Technologies, RobotLAB.
- Finance + Mitsubishi HC Capital America; Marketplaces + Konnex, RobotShop.

38 companies added, mostly facility service-line makers (cleaning, security, hospital logistics,
UV, aerial and sewer inspection, milking, solar cleaning). Cardinal's 35,000-robot / 3,000-tech /
$800M figures are the company's own claims (cardinalrobot.com), labelled as such.
No domain found yet: TechForce Robotics, Crickets Continuum, Mitsubishi HC Capital America, Konnex,
Asylon, UVD Robots. Left off on purpose: non-robotics channel analogs (Telarus, ADT, JAN-PRO).

```
python3 -I build_map.py              # index.html        — the public site
python3 -I build_map.py --artifact   # map.artifact.html — then publish this one
```

## Tags

| tag | what it is |
|---|---|
| `v1` | black and white, B612 Mono, 312 companies |
| `v2` | IBM Plex, no cards, light+dark — **less usable, superseded** |
| `v3` | cards restored on dark canvas, amber accent — current direction |

## Decisions already made (don't relitigate)

- **Cards stay.** v2 removed them and the map got harder to scan. See brand.md.
- **One accent** (amber `#F26B21`), on tier labels and interaction only.
- **Owned companies get a `*`**, not grey — grey made them the hardest to read.
- **Business-model tags are in the data, off on the site.** `SHOW_MODEL = True`
  in build_map.py brings back the neo-integrator dots, legend and filters.
- **AVs stay** (Waymo, Zoox, Wayve, Plus AI, Gatik) and the "omitting" note is gone.
- **Funds are not on the map.** RoboStrategy, Lux, Eclipse and a16z are sources,
  not entries. Finance & Insurance means financing and insuring *deployments*.

## Open threads

**Decide**
- Should capital sources (funds) get a box after all? Currently no, by the rule above.

**Data gaps**
- 4 unverified, excluded from the map: TempoWorks, MWbotics, Workwise Robotics, Hexagon Robotics
- 1 ambiguous, on the map but unconfirmed: AgRobotics
- No domain, after a full sweep: AMI (ami.inc is an unrelated Japanese medtech firm),
  Cortex AI, Moving Atoms, Synapse Semiconductor, Libra Robotics, Manifold,
  Deploy, and Project Prometheus (deliberately stealth, no public site)
- Lux and Eclipse sites only exposed partial portfolios — more to pull

**Known structural weaknesses** (from the critique, still true)
- The taxonomy mixes stack layers with go-to-market, so companies that are both
  a model lab and a deployer (Mind Robotics, Dyna, Eka) appear once and read as half
- No quality bar: Anduril and a two-person YC company carry identical weight
- Vertical Robotics Companies is 149 of 369 — nearly half the map

**Interactive ideas parked** (in rough order of value)
1. Vertical stack view — pick Energy & Solar, see the whole column serving it
2. Dependency edges — pi powers Ultra, Field AI powers robot.com, ASI owns Scythe
3. Capital scrubber — size by money raised, scrubbed over time
4. Geography toggle — `cluster` and `hq` are already populated
