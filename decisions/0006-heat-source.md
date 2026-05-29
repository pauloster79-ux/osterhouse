# 0006 — Heat source: air source heat pump

**Status:** DECIDED
**Decided:** 2026-05-23
**Decided by:** homeowner

## Context

Choice of primary heat source for the whole house (existing fabric + Phase 1
extensions). Decision matters now because it cascades into emitter sizing,
hot water cylinder location, fabric U-value targets, outdoor unit position,
and electrical supply capacity — all of which need to be settled before the
M&E design is firmed up.

## Options considered

- **Gas combi boiler** — continue existing pattern, retire when it fails
- **Air source heat pump (ASHP)** — chosen
- **Ground source heat pump** — more efficient, higher capital cost, garden
  disruption for ground loops
- **Hybrid** — heat pump + gas boiler for cold-snap top-up

## Decision

Air source heat pump as primary heat source for the whole house.

## Why

*(Paul to confirm/edit — reasoning not captured in detail at decision point.
Common drivers for this choice in UK domestic projects:)*

- Lower running cost vs gas at current UK electricity:gas price ratios when
  paired with a well-insulated envelope and low flow temperatures
- Significantly lower carbon emissions in operation
- Future-proof — gas boiler installation for new builds being phased out
- Aligns with the biobased / breathable / low-carbon palette in `0004`
- BUS (Boiler Upgrade Scheme) grant currently £7,500 toward install in
  England/Wales for MCS-certified installations

## Consequences

**Emitter strategy.** Heat pump runs at ~45–50°C flow temperature, not
~70°C like a gas combi. This drives:

- **New extensions** — UFH in the slab as standard. Suits low flow temp
  natively; no efficiency penalty.
- **Existing house** — radiators stay (lifting existing slab to retrofit
  UFH ruled out on cost / disruption / ceiling-height grounds). Rads need
  to be sized for low-temp operation: typically double/triple panel, or
  fan-assisted low-temp rads (smaller footprint, slight fan noise, ~2× cost).
- **Bedrooms** — rads are the right call regardless. Faster response than
  UFH suits intermittent bedroom heating patterns; UFH would force
  "always warm" because of slow response.
- **Open-plan downstairs.** Existing ground floor is largely one continuous
  space. The kitchen extension UFH zone will sit within that wider
  rad-heated space — small UFH zone provides comfort heat at the worktop,
  rads do bulk heating of the rest. Common pattern; works on a single
  heat pump via a manifold with the UFH zone optionally on a mixing
  valve if its target flow temp is lower than the rad circuit.

**Fabric performance matters more.** Heat pump output is gentler than a
gas combi, so a leaky or under-insulated envelope is harder to overcome.
Validates the biobased build-up in `0004` and tightens the case for high-
performance glazing in `0005`. Existing-house fabric is the weak link
and will likely need attention in a later phase to get peak efficiency.

**Hot water cylinder required.** Heat pumps don't do combi-style instant
hot water. Need space for a 200–300L unvented cylinder (typically
1.5–2m tall, ~600mm diameter), plus airing space around it. Location to
be confirmed with Studio Saar.

**Outdoor unit.** Wall-mounted or on a plinth, needs clear airflow, ~1m
from neighbouring boundaries to fall under permitted development for
the unit itself, some acoustic consideration (units run ~40–50dB at 1m).
Position to be agreed with Studio Saar.

**Electrical supply.** ASHPs typically draw 3–7kW at peak. Existing
supply capacity needs checking; may need a DNO upgrade or just a
dedicated circuit on the existing supply.

**Grant eligibility.** BUS grant requires MCS-certified installer and
removal of any fossil fuel primary heating. Check timing against
phasing of works.

## Open questions

- Specific heat pump model and capacity (depends on whole-house heat
  loss calculation)
- Hot water cylinder size and location
- Outdoor unit position
- Existing electrical supply capacity
- Whether to claim BUS grant (timing + eligibility)
- Detailed radiator schedule for existing rooms (size and type per room)

## Action items

- [ ] Whole-house heat loss calculation by MCS-certified installer
- [ ] Get quotes from 2–3 MCS-certified ASHP installers (required for
      BUS grant pathway)
- [ ] Confirm hot water cylinder location with Studio Saar
- [ ] Confirm outdoor unit location with Studio Saar (planning +
      acoustic + airflow)
- [ ] Check existing electrical supply capacity (DNO query if upgrade
      needed)
- [ ] Coordinate emitter strategy with M&E designer once appointed —
      UFH manifold in extension + low-temp rad schedule for existing
- [ ] Cross-check fabric targets in `0004` and glazing in `0005`
      against heat pump operating envelope
