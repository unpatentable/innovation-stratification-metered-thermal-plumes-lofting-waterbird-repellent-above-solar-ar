# Stratification-Metered Thermal Plumes Lofting Waterbird Repellent Above Solar Arrays

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Energy & Environmental Technologies](https://unpatentable.org/innovation/?domain=energy-environmental-technologies)
**Subdomain:** [Solar Technologies](https://unpatentable.org/innovation/?domain=energy-environmental-technologies&subdomain=solar-technologies)

---

### Why We Invented This Technology
Loons, grebes and other waterbirds migrating over deserts and farmland land in or strike utility-scale solar arrays, possibly mistaking them for water. Loons and grebes cannot take off from land, so those that survive the landing are stranded on hot ground until they die of heat, thirst or predation. Estimates run from about 31,000-42,000 bird deaths a year at photovoltaic sites in California and Nevada (PLOS ONE 2020) to about 268,000 a year for California alone (Smallwood 2022), and at one facility waterbirds were 44% of carcasses. Today's response is carcass counts and occasional hand rescue; the cause is undetermined for most grebe and loon deaths, no deterrent or panel-level measure has been field-tested, and global solar capacity keeps multiplying along flyways.

### The Innovation
## Abstract
Eared grebes, loons and other water-obligate birds, many of them nocturnal migrants, descend onto photovoltaic fields and cannot relaunch from land. This concept uses the night-time temperature inversion over a solar array as a delivery medium. Lines of short heated stacks, charged by day from clipped PV energy, inject methyl anthranilate (MA), a food-grade avian trigeminal irritant, into buoyant plumes. Heat output is metered against measured stratification and wind so each plume levels off and fans into a thin chemosensory sheet roughly 8–36 m above the modules. Descending birds meet the sheet with altitude left to abort. The system needs no tall masts, shading, curtailment or patrols.

## Background & Prior Work
Kosciuch et al. (2020) summarised water-obligate bird fatalities at Southwestern US PV plants. The "lake effect" explanation remains unproven, and a 2021 study in Diversity found attraction to be nuanced rather than uniform. Published mitigation ideas centre on panel optics: white gridding (Horváth et al. 2010, shown for polarotactic insects) and patterned or UV-treated glass (2025 waterbird review). None is field-proven for grebes or loons.

Deterrent prior art comes from contaminated ponds. Ronconi & St. Clair (2006) showed radar-activated on-demand cannons reduce waterfowl landings on tailings ponds. Stevens et al. (2000) combined marine radar with ground-level high-pressure MA aerosol sprayers at power-plant ponds. MA foggers are sold commercially. All release at ground level over hectare-scale targets. None places the agent at approach altitude, none uses atmospheric stratification as a design variable, and none is sized for kilometre-scale arrays.

## Competitive Landscape & Strategic Edge
Avian radar vendors (DeTect, Robin Radar, Accipiter) pair detection with acoustic or laser deterrents. Hazing suppliers sell point foggers rated for about an acre. Solar owners mostly fund carcass surveys and camera monitoring. The blind spot is the atmosphere itself. Air-quality engineering treats "fanning" plumes under inversions as a pollution nuisance, and bird-control practice treats fog as something to push outward at ground level. Nobody has used the inversion as a free containment structure that holds a repellent in a thin elevated sheet, cutting mass demand by an order of magnitude compared with daytime mixing (estimate). Buoyant rise also replaces masts, which would shade modules.

## Core Concept
**Principle.** On clear nights, modules radiate to the sky and sit below air temperature, reinforcing a surface inversion of typically 0.02–0.06 K/m. In such stable air a buoyant plume rises to a predictable equilibrium height, then spreads as a thin, slowly diluting ribbon. The invention sizes each plume's buoyancy so the ribbon sits at a chosen interception height z* of 15–30 m above ground. The plume is a "virtual chimney" carrying a chemesthetic agent borrowed from olfactory technology. MA acts on the avian trigeminal system, is unlearned, and is reported to resist habituation (Stevens & Clark 1998).

**Emitter hardware.** Each emitter comprises:
- An insulated packed bed of about 1.5 t of basalt or ceramic pebbles, cycled across roughly 350 K to store about 120 kWh. It is trickle-charged by a 10–15 kW resistive element from the block DC bus during inverter clipping hours, or from auxiliary AC.
- A 0.2–0.3 kW fan and damper drawing 0.05–0.15 kg/s through the bed, blended with ambient air to give 0.3–1 kg/s at 80 °C or less. This stays below MA's flash point of roughly 100 °C (verify against the supplier's safety data sheet).
- A stack 5–6 m tall and 0.8 m in diameter, sited on service roads so it casts no module shade.
- A ring of pressure or ultrasonic atomisers (10–30 µm droplets) at the stack exit, fed with neat MA from a 50–200 L tank. Neat MA has no non-volatile oil carrier, so any deposit re-evaporates from sun-heated glass.

Thermal output is modulated from 10 to 60 kW. Direct night-time resistive heating without the store is an alternative embodiment.

**Stratification metering.** A 30 m lattice mast per roughly 4 km² carries aspirated thermistors (±0.1 K) at 2, 5, 10, 15, 20 and 30 m and sonic anemometers at 3, 10 and 30 m. A Doppler lidar or UAS profile can substitute. Every 5 minutes the controller computes:
- Stability: s = (g/θ)(dθ/dz).
- Buoyancy flux: F = gQ/(πρc_pT) ≈ 8.9×10⁻⁶·Q (m⁴ s⁻³, Q in watts).
- Plume rise, taking the lesser of the bent-over stable form Δh = 2.6·(F/(U·s))^(1/3) and the calm form Δh ≈ 4–5·F^(1/4)·s^(−3/8) (Briggs).
- Required heat, by inversion: Q = U·s·((z* − h_s)/2.6)³ / 8.9×10⁻⁶.

Worked example: z* = 22 m, stack height h_s = 6 m, U = 2 m/s, dθ/dz = 0.03 K/m (s ≈ 1.0×10⁻³ s⁻²) gives F ≈ 0.47 and Q ≈ 52 kW. If the required Q exceeds the rating, z* is lowered. A ceilometer-class backscatter lidar reads actual ribbon height during dosing and trims Q using dQ/Q = 3·dz/Δh.

**Layout and dose.** Emitters stand 50–70 m apart in "plume fence" lines about 500 m apart, transverse to the site's prevailing nocturnal drainage wind. With Briggs rural class-F coefficients, σy ≈ 12 m and σz ≈ 4.4 m at 300 m downwind, and σy ≈ 20 m and σz ≈ 7 m at 500 m. Ribbons therefore merge into a continuous sheet 300–600 m downwind, spanning about 8–36 m above ground, clear of modules that stand under 4.5 m. An 8 km² site needs roughly 280 emitters (estimate). Centreline concentration is c = q/(2π·σy·σz·U). At q = 10 g/s and U = 2 m/s this gives about 15 mg/m³ at 300 m (Gaussian estimate). Indoor MA hazing rates cited in patent literature (1–4 oz of a product I recall as about 40% MA per 10,000 ft³) equate to roughly 40–180 mg/m³ (my conversion). In-flight aversion thresholds for grebes and loons are unknown and must be measured.

**Control sequence.**
1. *Season gate.* Migration forecasts and weather keep stores charged on risk nights.
2. *Envelope check.* Dosing is inhibited if s < 2×10⁻⁴ s⁻², if U at 10 m exceeds 5 m/s, or if wind runs within 30° of the fence lines.
3. *Armed mode.* When 3-D avian radar shows waterbird-class targets descending or traffic above threshold within 5 km, only the fence lines upwind of the approach corridor heat and dose at 0.2–0.5 g/s per emitter.
4. *Boost.* For a track with predicted touchdown point P, the controller selects the line 250–600 m upwind of P and the 3–5 emitters spanning ±100 m crosswind. It fires 5–20 g/s for 120–300 s, but only if time-to-arrival exceeds the lead time t ≈ x/U (150–300 s). Otherwise the armed sheet is the sole protection.
5. *Dawn cutoff.* Dosing stops 30 minutes before sunrise, so residual agent advects off-array before inversion break-up mixes it down onto the glass.
6. *Outcome logging.* Each track is scored as aborted or landed against delivered dose. This tunes the dose ladder and builds an efficacy dataset.

**Optional embodiments.**
- *Two-tier staircase.* A second, low-buoyancy port (Q/8, which gives half the rise) carries three times the dose, so irritation rises monotonically during descent. The risk is earlier ground contact and module deposition.
- *Array-as-heater.* Back-feeding strings at 10–20% of short-circuit current warms modules by about 20–50 W/m² and erodes the inversion into a mixed layer of depth h ≈ √(2Hx/(ρc_pγU)), with H the land-averaged heat flux and γ the potential-temperature gradient. This is about 26 m after 1 km of fetch at H = 25 W/m² (estimate). The risks are the need for bidirectional power electronics and mixing of agent down to the glass.

## Physics & Logical Feasibility
The plume-rise relations are standard stably stratified plume results (Morton, Taylor & Turner 1956; Briggs 1969). Rise scales as Q^(1/3), so height control is forgiving of heat error but costly to extend. The 15–30 m target range is therefore deliberate.

- **Energy.** A 5-minute boost at 52 kW uses about 4.3 kWh. A 120 kWh store (1.5 t × 0.23 Wh/kg·K × 350 K) sustains about two hours of full-power armed operation.
- **Mass.** A boost uses 1.5–6 kg of MA per emitter. Seasonal use is of the order of tonnes per site (estimate).
- **Exposure.** A bird sinking at an assumed 2–4 m/s crosses a 28 m sheet in 7–14 s.
- **Critical assumptions.** A surface inversion must exist. Daytime convective conditions defeat the mechanism. MA must trigger abort behaviour in target species at achievable concentrations. Radar must provide several kilometres of warning.

## Implementation Readiness & Key Constraints
All components are commercial: packed-bed heaters, atomisers, registered MA, 3-D avian radar, met masts and ceilometers.

- **Phase 1 (0–12 months).** Flight-cage and wind-tunnel dose–response trials with surrogate waterfowl under animal-care approval. Tracer-smoke trials of one unheated-versus-heated fence line, with no repellent, to validate rise and merging.
- **Phase 2 (12–30 months).** A 1 km² instrumented block over two migration seasons, using a before-after-control-impact design scored by radar tracks and carcass surveys.
- **Phase 3 (30–54 months).** Full-site deployment and an open control-software release.

Estimated development cost is $15–25 million, well under the ceiling.

Dependencies are an EPA label amendment for this use pattern, wildlife-agency concurrence, and radar classification of small grebes at range. The main engineering unknowns are the in-flight aversion threshold and plume behaviour over row-induced roughness.

## Utility & Purpose
The system targets the descent itself, during the stable hours when nocturnal waterbird migrants arrive, at sites where daily patrols of thousands of acres are impractical. It uses otherwise-clipped energy, adds no shading, needs no module modification, and retrofits to existing plants along service roads. Beneficiaries are migratory waterbird populations, solar owners facing wildlife-permit conditions and survey costs, and agencies needing a testable mitigation. Outcome logging also supplies the first dose-linked behavioural dataset on whether descending birds can be turned at all, which helps resolve the lake-effect debate.

## Potential Applications & Impact
The same stratification-metered delivery could protect other hazards waterbirds mistake for water at night: tailings and evaporation ponds, wet airport aprons, lit car parks during grebe fallout events, and floating PV where landing must be discouraged. With a different payload, the metered elevated sheet could carry frost-protection fog or tracer gases for boundary-layer research.

More broadly, the concept reframes the nocturnal inversion from a dispersion problem into a controllable containment layer. It also links avian radar to an altitude-specific actuator, which existing on-demand deterrents lack. If efficacy is shown, permitting agencies gain a quantifiable mitigation in place of monitoring-only conditions. This would ease siting conflicts for utility-scale solar along flyways such as the Salton Sea and Great Salt Lake corridors.

## Market/Adoption Feasibility (If Applicable)
All cost figures here are my estimates.
- **Capital.** About $10,000–15,000 per emitter, so $3–4 million for 280 emitters. Radar and masts add $1–2 million. The total is around 1% of the capital cost of a 500 MW plant.
- **Operating.** A few tonnes of MA per year, plus negligible energy.
- **Enablers.** Existing MA registrations, falling avian-radar prices, widespread inverter clipping, and service-road grids already present in block layouts.
- **Barriers.** Unproven efficacy, label amendment timelines, and owner reluctance to acknowledge mortality.

Open publication removes licensing friction and lets agencies specify the method generically.

## Risk & Counterarguments
- **Efficacy.** Birds may not abort at achievable doses, or may level off beneath the sheet and land anyway. The staircase embodiment mitigates this but does not eliminate it.
- **Displacement.** Diverted birds may ground in open desert outside the fence.
- **Wrong cause.** Exhausted or storm-forced birds are not deterrable.
- **Coverage gaps.** The system does not cover daytime descents, windy or neutral nights, or wind running parallel to the lines.
- **Timing.** Boost lead time may exceed radar warning.
- **Side effects.** MA has a grape odour detectable off-site at very low concentrations. Effects on bats and nocturnal insects are untested. Soiling is estimated to be small but is unverified.
- **Regulatory.** Pesticide labelling, migratory-bird hazing rules and air-district review all apply.
- **Grounded birds.** The system does nothing for birds already down, so rescue provisions remain necessary.

## Open Questions & Future Research Directions
- What MA concentration and exposure time trigger abort in eared grebes, loons, coots and ruddy ducks in flight?
- Do vapour and droplets differ in potency?
- How do tracker rows and the array's nocturnal cold pool alter s and plume rise compared with open-terrain formulas?
- Can radar distinguish descending waterbirds from passerines reliably enough for boost targeting?
- Does the forward-bias embodiment change the array's attractiveness independently of repellent?
- Should the same radar and mast network cue thermal cameras for grounded-bird detection, linking deflection with rescue?
- Is there a daytime variant using morning inversions?
- What are the long-term effects on local air chemistry?

## Novelty Threshold Justification
**Medium Novelty.** The closest prior art is [Stevens et al. 2000](https://assets.publishing.service.gov.uk/media/6048ed94d3bf7f1d12811526/annex-2-non-lethal-alternatives-report.pdf) (radar-triggered ground-level MA sprayers at ponds) and [Ronconi & St. Clair 2006](https://besjournals.onlinelibrary.wiley.com/doi/full/10.1111/j.1365-2664.2005.01121.x) (radar-activated on-demand deterrence). Radar cueing and MA are therefore not claimed as new. What is new is:
- sizing heat flux from measured stratification and wind so a buoyant plume places the agent at a prescribed elevated height;
- fence-line spacing derived from stable-plume spread so ribbons merge above the modules;
- clipped-energy thermal stores as the buoyancy source;
- lead-time-gated boosting and dawn cutoff tied to inversion break-up.

My searches found no solar-site chemosensory deterrent and no stratification-metered repellent delivery, though only two of three searches returned results.

## References & Prior Art Checks
- Kosciuch et al. 2020, PLoS ONE, bird mortality at Southwestern US PV facilities (recall).
- [Kosciuch et al. 2021, Diversity 13:524](https://mdpi-res.com/d_attachment/diversity/diversity-13-00524/article_deploy/diversity-13-00524.pdf?version=1634986988).
- Horváth et al. 2010, Conservation Biology (recall).
- [2025 review of solar farms and waterbirds](https://www.mdpi.com/2673-7159/5/1/4).
- [Ronconi et al. 2004, Marine Ornithology](https://digitalcommons.usf.edu/cgi/viewcontent.cgi?article=1459&context=marine_ornithology).
- [US 8,988,230](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/8988230).
- [US 6,024,971](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/6024971).
- [US 7,510,722](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/7510722).
- [California Energy Commission docket 09-AFC-07C](https://efiling.energy.ca.gov/GetDocument.aspx?tn=201838&DocumentContentId=4343).
- Stevens & Clark 1998, Int. Biodeterioration & Biodegradation (recall).
- Briggs 1969, *Plume Rise*; Morton, Taylor & Turner 1956, Proc. R. Soc. A (recall).

**Prior art searched:**
1. "methyl anthranilate fogging radar-activated bird deterrent solar farm "lake effect" waterbirds grebes loons photovoltaic stranding mitigation". Used: the Diversity 2021 paper, the MDPI 2025 review, the two fogging patents and [Wikipedia: Bird control](https://en.wikipedia.org/wiki/Bird_control).
2. "bird repellent aerosol buoyant heated plume nocturnal inversion elevated layer delivery methyl anthranilate patent thermal fogger plume rise". The search tool returned an error and no results.
3. "radar-activated on-demand bird deterrent system waterfowl tailings ponds methyl anthranilate fogger automated hazing". Used: Ronconi & St. Clair 2006, Ronconi et al. 2004, the UK Annex 2 report (which tabulates Stevens et al. 2000), the CEC docket, US 8,988,230 and the [Bird B Gone listing](https://www.arcat.com/company/bird-b-gone-inc-38371/product).

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/stratification-metered-thermal-plumes-lofting-waterbird-repellent-above-solar-arrays)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-stratification-metered-thermal-plumes-lofting-waterbird-repellent-above-solar-arrays)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-stratification-metered-thermal-plumes-lofting-waterbird-repellent-above-solar-arrays)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Stratification-Metered-Thermal-Plumes-Lofting-Waterbird-Repellent-Above-Solar-Arrays.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Stratification-Metered-Thermal-Plumes-Lofting-Waterbird-Repellent-Abov.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Stratification-Metered-Thermal-Plumes-Lofting-Waterbird-Repellent-Ab.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/B8iZ5hvQEXlBSwyKQ8nxHRemRMM06uUhee-4nUnVujM)
- [View Implementation Guide on Arweave](https://arweave.net/YaWJn6x1Ae5VrgAUZPHMSx0Cv5YyeHRX9OZ3wcNO8TM)

**Suggested Citation:**
> Unpatentable.org (2026). *Stratification-Metered Thermal Plumes Lofting Waterbird Repellent Above Solar Arrays.* Defensive Publication Series.
> https://unpatentable.org/innovation/stratification-metered-thermal-plumes-lofting-waterbird-repellent-above-solar-arrays

---

```json
{
  "domain": "Energy & Environmental Technologies",
  "subdomain": "Solar Technologies",
  "published": "2026-12-11",
  "arweave_main_tx": "B8iZ5hvQEXlBSwyKQ8nxHRemRMM06uUhee-4nUnVujM",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "YaWJn6x1Ae5VrgAUZPHMSx0Cv5YyeHRX9OZ3wcNO8TM",
  "value_unlocked": "$10B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
