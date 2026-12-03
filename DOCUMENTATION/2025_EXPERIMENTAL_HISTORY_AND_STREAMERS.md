# 2025 experimental history and streamer investigation

## Scope and provenance

This technical record consolidates the two laboratory PDFs supplied by the project author:

- **N:** *LIP Notebook - From October to November 2025.pdf*, 38 pages (also contains December entries).
- **D:** *One RPC first runs - December 11th, 2025.pdf*, 8 pages.

Page references below are one-based PDF page numbers. This is a technical synthesis, not a verbatim transcription; figures, raw datasets, private correspondence and nontechnical notebook material are not reproduced. Historical values are transcribed as reported, not recomputed. The code review refers to repository revision `cd6f6692d4dd7eb791f26894b44c730500495abb` before this documentation change. Do not equate the operational charge-threshold label StreamerPct with a independently validated physical streamer probability.

## Executive findings

1. October 2025 contains a substantial high-charge/streamer-candidate episode: run 5 reports 32.7% in the thick centre and 34.0% in thin bottom. Gas obstruction and flow-controller malfunction were documented; insufficient SF6 was suspected, but the actual chamber mixture was not measured.
2. The readout threshold, PMT selections, charge definitions and run-specific analysis thresholds confound comparisons. Two October analyses report different streamer percentages for the same Joana runs.
3. After the HV supply change and gas repairs, the repository records November StreamerPct values of 3.1–9.5% at 8.4–9.0 kV. This is compatible with a more stable operating regime, not proof that all physical streamer problems were resolved.
4. December run 21 has a distinct high-charge population, narrow strip-index-dependent peaks and broad/coherent charge sharing. It must be treated as an unresolved high-charge anomaly, not automatically a streamer population. Electrical pickup, saturation, trigger bias and physical discharges (including discharges that cause pickup) are competing or coexisting hypotheses.

## Experimental chronology

| Date (2025) | Observation or decision | Source |
|---|---|---|
| Oct 2 | Reference double-stack and proposed single-RPC fast/slow thin-strip readout; fast electronics may miss small pulses. Archived HV-on and TOP-HV-off runs had a large efficiency difference. HV calibration, transmission lines, gas composition and gap control were open issues. Planned HV scan of efficiency, timing and streamers. | N pp. 1–4 |
| Oct 6–7 | TOP had lower charge/gain even in the HV-on run; possible bottom-to-top crosstalk. Mechanical gap definition discussed: turning over, loading, or sub-atmospheric pressure. Fast readout sensitivity could bias streamer measurements (ballistic deficit). | N pp. 5–7 |
| Oct 8 | DB moved because of a power fault; thick timing channel mapping changed. TRB3 FPGA fault caused event word-count warnings; modified unpacker tolerated these according to laboratory correspondence. Multiple HLD files in one execution are combined; process separately if conditions differ. | N pp. 7–8 |
| Oct 12–16 | Possible swapped thick channels; thick-strip spatial resolution sometimes insufficient to resolve thin-strip multiplexing degeneracy. October gas reportedly had more SF6 than Joana runs; SF6 suppresses the typical streamer bump. PMT coincidence reduced much apparent crosstalk. Efficiency strongly depended on analysis cuts. | N pp. 8–17 |
| Oct 16–17 | Historical analyses of runs 1–3 and October data; October PMT coincidence purity around 20% in one analysis. TOP thin charge spectrum lower than bottom, even with both chambers powered. Pedestals and scintillator-image dimensions required checks. | N pp. 18–26 |
| Oct 20–21 | Runs 4/5 changed FEE threshold from -40 to -30 mV. Thick efficiency increased modestly while reported thick/bottom streamer fractions rose sharply (table below). | N pp. 26–29 |
| Oct 22–23 | Peripheral HV conducting wire identified as pickup/crosstalk path; prior SHIP cross-wire geometry also showed enhanced correlations between strips intersecting conductor. Proposed resistive edge coating was not implemented at that point. Gas circulation obstructed by condensed liquid; flow indication unreliable. Increasing current and streamer fraction prompted suspicion of insufficient SF6. New HV source available. Slewing-corrected RPC timing reported as 131 ps (conditions as in notebook). | N pp. 30–33 |
| Oct 27–29 | Unpacker missing channels intermittently; notebook interprets NaN for inactive channels as no hit, but missing channels need separate treatment. Detector oscillations and polarity/rain-related instability noted. Flow controller problem confirmed and alternative used. Pressurizer ordered. | N pp. 34–36 |
| Nov 3–7 | Storage/reboot issues; new HV source at nominal 9 kV increased counting rate from 70 to 350 Hz. Previous supply suspected of under-delivery. Gas-bottle valve leak identified. | N pp. 36–37 |
| Nov 11–13 | New gas bottle, transient after replacement; pump arrived for sub-pressure operation to test whether gap definition equalizes TOP/BOTTOM charge. Plan for both chambers powered reference. | N p. 37 |
| Dec 2 | Detector had been running under sub-pressure for several days. | N p. 38 |
| Dec 11 | New single-RPC setup assembled, tested at 8 kV; strip-line test signals transmitted, self-trigger acquisition, nearly constant thick TDC counts except one channel, possible noise. Grounds improved; insulation fault found during disassembly; HV screw geometry considered suboptimal. Detector flipped, lookup tables no longer valid. TOP thin readout changed; BOTTOM thin strips not changed. | N p. 38; D pp. 1–8 |

The October notebook refers to the small approximately 30 cm prototype. Do not automatically transfer its operating conditions or performance to the large-area reference detector. Gap thickness is described tentatively in N p. 1; the root README gives a different value. Verify against the actual chamber build record before calculating E/N.

## Historical quantitative results

Percentages below are the original analysis outputs, not calibrated physical streamer probabilities.

### October 16 analysis (N pp. 18, 20) and October 20 threshold comparison (N pp. 26–29)

| Run / sample | Configuration | Thin TOP StreamerPct | Thick CENTER StreamerPct | Thin BOTTOM StreamerPct | Thick good efficiency (%) |
|---|---|---:|---:|---:|---:|
| 1 | Joana, HV on both | 5.0 | 3.1 | 6.4 | 93.8 |
| 2 | Joana, TOP HV off | 0.0 | 1.9 | 8.3 | 72.1 |
| 3 | Joana, TOP HV off | 0.0 | 1.9 | 8.3 | 72.1 |
| October sample, p. 20 | Oct 10 report filename (p. 21) | 0.0 | 4.7 | 5.7 | 83.4 |
| 4 | FEE -40 mV | 0.1 | 11.3 | 11.8 | 79.5 |
| 5 | FEE -30 mV | 0.0 | 32.7 | 34.0 | 83.2 |

Run 5 / run 4 increases: thick 21.4 percentage points (2.89x); bottom 22.2 points (2.88x). The agreement of the aggregate ratios is suggestive of a common cause, but does not establish event-level overlap. Run 4 and 5 thick signal efficiencies: 78.1%, 82.8%; coin: 78.0%, 82.7%; range: 75.9%, 84.3%; no_crosstalk: 67.7%, 70.6%. N p. 18 prints identical run 2 and 3 rows and lists the same measurement timestamp in the report filenames; verify data identity before treating them as independent.

### October 17 alternative report (N pp. 22–26)

| Sample | Thin TOP StreamerPct | Thick CENTER StreamerPct | Thin BOTTOM StreamerPct | Thick good efficiency (%) |
|---|---:|---:|---:|---:|
| Joana 1 | 6.0 | 4.7 | 9.7 | 95.6 |
| Joana 2 | 0.0 | 2.6 | 15.8 | 69.3 |
| New October sample (Oct 8 filename) | 0.1 | 5.7 | 7.4 | 64.2 |

These values differ from the earlier table. Do not average or overwrite them; recover run-parameter snapshots, source HLD/MAT files, exact code revision and selection counts. The two October samples have different report filenames and must not be conflated.

The notebook's historical efficiency variants (N pp. 14–17) distinguish four-PMT signal, PMT timing/charge coincidence, good RPC measurements (failed RPC events retained as inefficiencies), range (additional PMT energy window, then described as 25th–75th percentiles), and no_crosstalk (RPC minimum-charge condition). The notebook's no_crosstalk table and prose differ on the PMT energy-window condition; use the actual versioned mask when reproducing. PMT lead coincidence was 4 ns in that report. Later repository comparison documentation describes a 20th–80th-percentile range, so historical and current values are not automatically interchangeable.

### November values already in the repository

Source: [Stage 9 table](../STAGES/STAGE_9/table_compiler.tex). The table has no explicit detector column; retain its native StreamerPct label and verify the underlying detector/selection from the originating CSV before quantitative cross-setup comparison.

| Run | Start date | HV (V) | StreamerPct (%) | good (%) | good_unc |
|---|---|---:|---:|---:|---:|
| 15 | 2025-11-17 | 8400 | 3.1 | 97.4 | 10.0 |
| 16 | 2025-11-19 | 8700 | 5.6 | 99.3 | 7.0 |
| 17 | 2025-11-21 | 9000 | 9.5 | 98.4 | 6.3 |

Run 17 end not supplied. These values are not a controlled gas/HV scan unless gas mixture, pressure, source, FEE, trigger and threshold are confirmed constant. The change to the newer HV source and gas repairs are distinct interventions.

## December 11 single-RPC anomaly: run 19 versus run 21

D pp. 1–2: run 19 is the previous two-RPC/PMT-triggered reference; run 21 is the new single-RPC configuration. Cuts were described as the same except for the previous PMT trigger. BOTTOM narrow strips were physically unchanged, but detector orientation, grounding, topology and trigger were not unchanged. The high-charge narrow peak in the new individual strip spectra shifts systematically with channel number; TOP also shows the effect.

D pp. 2–3: both TOP and BOTTOM event sums acquire a separated, narrow high-charge component. Approximate figure readings (not fitted): TOP around 6.2–6.3e4 ADC bins, BOTTOM around 2.4e4 ADC bins. The absolute scales differ between sides and runs. D pp. 4–5: the high-charge population forms a narrow vertical structure at reconstructed thin X about 17, Y about 12–19 in rotated 1–24 channel coordinates, which remains visible in the broader selection with some high-charge events removed. These are multiplexed/reconstructed channel coordinates, not physical millimetres. D pp. 5–7: the charge correlations show separated high-charge populations not prominent in the previous double-stack plots.

D pp. 7–8: illustrative weighted charge-sharing examples:

| Setup / example | TOP mu | TOP sigma_like | BOTTOM mu | BOTTOM sigma_like |
|---|---:|---:|---:|---:|
| Run 21 / example 5 | 22.00 | 6.32 | 16.07 | 0.98 |
| Previous run / example 2 | 21.82 | 0.74 | 4.18 | 0.66 |

The new TOP example has nonzero charge distributed over essentially all 24 channels; the bottom remains locally clustered. These examples do not establish population means. The sigma_like parameter is not a calibrated spatial resolution.

### Interpretation and discrimination

A physical streamer may cause a large induced charge and a localized discharge can excite a broad pickup pattern. But narrow reproducible per-channel peaks moving with electronics index and a broad coherent TOP pattern motivate a serious check of common-mode pickup, HV-conductor coupling, baseline shifts, front-end/ADC clipping, and extraction/mapping artifacts. A self-trigger can preferentially select discharges or noise, unlike a PMT coincidence trigger. A location in a multiplexed reconstruction is not evidence that the underlying source is localized until mapping is validated. The available PDFs contain no independent waveform confirmation, calibrated streamer charge, or run-21 streamer count; no physical streamer probability can be extracted from these plots alone.

The later [TOMAR notebook dated 2026-07-28](../TOMAR/DOCUMENTATION/NOTEBOOKS/2026_07_28_notebook.md) independently records sensitivity to HV-source grounding and silver-wire crosstalk. This supports investigating pickup, but does not establish the cause of the 2025 run-21 anomaly.

## Current code: what StreamerPct actually measures

### Stage 7 (JOAO/legacy prototype)

- [PMT-triggered script](../STAGES/STAGE_7/SCRIPTS/caye_edits_minimal.m#L3740-L3764): three thresholds are loaded from run_parameters_config.csv (lines 738–741); numerator uses Q_thick_strip_coin, Q_thin_top_event_coin and Q_thin_bot_event_coin above their respective thresholds. Lines 1430–1472 zero non-coincident events and sum the thin charges over all 24 channels. Denominator rawEvents is reassigned to size(TFl,1) at line 1284, i.e. all retained rows, not sum(validEvents_coin). Thus the metric is a joint high-charge-and-PMT-selection fraction of retained rows, not the conditional high-charge fraction of the PMT-qualified sample. It is not necessarily a raw hardware-trigger fraction either.
- [Self-trigger script](../STAGES/STAGE_7/SCRIPTS/caye_edits_minimal_self_trigger.m#L2720-L2740): same threshold-count / rawEvents calculation; validEvents_coin = true(numEvents,1) (line 1323), so it uses all retained events, not an external coincidence. Its later good mask is not the streamer mask. Comparing the two scripts without harmonizing denominators and trigger selection can create artificial differences.
- Both thin charge sums are sensitive to multiplicity and common-mode pickup; the charge statistic alone cannot identify physical streamer events.
- The run-specific Stage-7 configuration file is not tracked in the inspected tree. Exact historical thresholds and effective settings cannot be established from the checkout alone. Charge summary means/medians are calculated after excluding crosstalk and above-threshold events, so they cannot characterize the whole high-charge population. The zero PMT streamer entries in the PMT-triggered code are placeholders, not measured zero rates.
- [Unpacker charge extraction](../STAGES/STAGE_5/SCRIPTS/unpacker/computeQandBline.py) uses a trapezoidal filter without pole-zero correction and a baseline from the first ten ADC samples. Inspect raw waveforms and clipping independently before assigning a discharge type.

### TOMAR (later setup)

[TOMAR fast 6x6](../TOMAR/SCRIPTS/analyze_fast_6x6.m#L195-L228) uses calibrated front/back ToT semi-sums, requiring valid paired charge measurements on a strip. It sums finite values over five physical strips, excludes channel 6, and flags finite q_sum_event > streamer_charge_threshold. The default generated threshold is 15 ns (line 1586), but the runtime CSV can override it. The denominator is all n_events, before the event/scintillator filters. Nonfinite event sums are not streamer candidates; the position split uses the complement of the candidate mask, so missing-charge events can be nominally assigned to the non-streamer category even if plotting later rejects them.

[Cross-setup comparison](../TOMAR/COMPARISON_JOAO/README.md) correctly notes native charge units and native JOAO StreamerPct. However, the comparison overlays TOMAR and JOAO streamer percentages with different charge observables, selection and thresholds; they should be labelled operational candidates, not directly comparable physical streamer probabilities. The scintillator-conditioned efficiency comparison does not imply a scintillator-conditioned streamer comparison.

## Recommended follow-up (not yet implemented)

1. Preserve original StreamerPct for reproducibility; add explicitly named candidate counts/fractions for all retained events, externally triggered valid events, and detected valid RPC events. Record denominators and no-data counts, threshold and native unit, config/hash, trigger, actual HV, FEE threshold, gas mixture/flow, pressure and source. Report binomial intervals for each well-defined event fraction; account for correlated bursts if present.
2. Reprocess runs 1–5 and 15–17 with frozen calibration and selection definitions; scan the offline thresholds and examine coincidence-conditioned and unconditioned distributions separately. Check whether run 2/3 are independent.
3. For runs 19 and 21 inspect raw per-channel waveforms, pre-trigger baseline, maximum ADC code/clipping, pulse duration/rise time and trapezoidal-filter output. Check if the high-charge peak follows the ADC input or physical strip after remapping. Check TOP/BOTTOM high-charge overlap, common-mode principal components, strip multiplicity, largest-strip/total ratio and spatial cluster width; compare with ordinary avalanche events.
4. Use matched independent scintillator-triggered data in both detector configurations, including HV-off/approved diagnostic acquisitions if available. Compare charge and current/rate bursts against gas/HV logs. Check mapping following detector flip, grounding, insulation, HV conductor and front-end dynamic range with the laboratory team.
5. Define physical streamer labels only after an independent discharge-sensitive observable or validated waveform/charge criterion is established. Keep candidate, saturation, coherent pickup and unclassified populations separate. Do not simply remove all high-charge events from efficiency denominators.

## Open issues

- Physical streamer fraction and uncertainty for the December run remain unknown.
- Gas mixture at the chamber during the October problem was not independently measured; no causal isolation of gas, HV, trigger and discriminator changes is possible from the PDFs.
- Actual Stage-7 runtime configurations, raw waveforms, event counts and log streams were not available in this review. No historical results were recomputed and no analysis code was modified.
