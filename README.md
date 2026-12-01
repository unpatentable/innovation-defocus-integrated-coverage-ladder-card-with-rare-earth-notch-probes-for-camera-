# Defocus-Integrated Coverage Ladder Card with Rare-Earth Notch Probes for Camera Metrology

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Physical Sciences & Materials](https://unpatentable.org/innovation/?domain=physical-sciences-materials)
**Subdomain:** [Imaging Metrology](https://unpatentable.org/innovation/?domain=physical-sciences-materials&subdomain=imaging-metrology)

---

### Why We Invented This Technology
Root constraint: consumer and low-cost cameras are not measuring instruments. Their spectral response, hidden image processing and uncontrolled lighting make a colour, intensity or size reading from one phone non-comparable with another, and no cheap reference ties those readings back to SI units. One web search confirmed this is still open: 2022-2026 papers report that reference charts with linear correction have not delivered hardware-agnostic quantification and that each phone still needs its own calibration. Who suffers (my estimates from memory, not checked in the search): mainly people in low-resource settings who rely on visually read tests, including roughly 1 million newborns a year with severe jaundice (on the order of 100,000 deaths, plus lifelong brain injury), well over a billion people with anaemia, and hundreds of millions tested with malaria and other rapid strips or drinking-water test strips. If nothing changes, every camera-based diagnostic stays locked to one validated phone model or a proprietary reader, and darker-skinned patients keep getting less accurate optical readings. Cheap multispectral sensors, raw-capture phone interfaces and printable or structural-colour reference materials now make a pennies-per-use, self-verifying calibration target plausible.

### The Innovation
## Abstract
This is a printed reference card and open capture method in which no top-tier value depends on colorant strength. Radiometric linearity comes from black/white line patches whose coverages are exact design ratios. A deliberately defocused second frame integrates them optically before the sensor's non-linearity, and three line pitches extrapolate edge growth to zero. Spectral anchoring comes from holmium, neodymium and erbium oxide patches whose absorption-band wavelengths are fixed by atomic transitions; they probe the per-capture product of illuminant and camera sensitivity. Dimensional scale comes from the same line lattice. These "timing-point" anchors supervise cheaper pigment and disposable printed tiers under fail-safe gating borrowed from transit block signalling, so every result carries a traceable uncertainty or is withheld.

## Background & Prior Work
Colour charts (ColorChecker-type, ISO 17321-1 practice) and grey step wedges (ISO 14524) rely on colorant patches certified by spectrophotometer, which then drift with fading, batch variation and soiling. BiliCam and the WHO Haemoglobin Colour Scale use application-specific printed references. Camera response has been recovered in three known ways:
- from exposure brackets (Debevec–Malik);
- from blended edge pixels with unknown mixing ratios (US7986830B2);
- from temporal mixtures produced by motion blur or a monitor (US8111290).

Halftones of known coverage have served as references for display tone curves viewed by a webcam. Rare-earth oxides are established wavelength standards for spectrophotometers (NIST holmium oxide; rare-earth reflectance standards in NIST SP 250-48).

The searches found no passive printed ladder whose values are design ratios integrated by defocus with pitch extrapolation. They also found no use of rare-earth bands as spectral probes for three-channel cameras.

## Competitive Landscape & Strategic Edge
Calibrite/X-Rite, Datacolor and Image Engineering sell certified charts. Diagnostics firms such as Healthy.io ship proprietary colour boards tied to closed apps. Research groups publish per-phone spectral-sensitivity databases. All share a blind spot: the chart is a trusted object and the camera is the thing being calibrated. That forces costly colorant control and leaves no in-field proof that the chart is still valid. Here the top tier is valid by geometry and atomic physics, so ordinary print processes suffice and every capture audits itself. Open publication keeps this reference layer from being enclosed by any single diagnostics vendor.

## Core Concept
**Inversions and architecture.** Three assumptions are reversed. The grey scale is made from geometry, not ink density. The calibrand is the capture, meaning the product w_c(λ) = E(λ)·S_c(λ) of illuminant and channel sensitivity at that instant, not the camera. Lower tiers are never trusted; they are re-valued in every image.

The reference card is 100 × 70 mm on 0.3 mm matte white voided PET or polypropylene synthetic paper. Ladder cells are 10 mm and other cells 8 mm. It is organised like a trunk-and-feeder network:
- **Tier 1, timing points:** white anchor, zero anchor, coverage ladder, notch probes, pitch lattice.
- **Tier 2, local lines:** eight lightfast inorganic pigment patches with batch-certified spectra R_i(λ). These are iron-oxide red and yellow, chromium-oxide green, cobalt-aluminate blue, ultramarine, manganese violet, bismuth vanadate, and a carbon/TiO2 grey.
- **Tier 3, feeder routes:** a replaceable sticker of ordinarily printed patches that spectrally resemble the analyte (strip-pad hues, bilirubin-yellow on skin-tone bases, stain hues).
- **Tier 4, passenger:** the sample.

A Data Matrix code resolves the card and batch ID to an open JSON data sheet, with spectra in an ISO 17972 (CxF)-compatible form.

**Coverage ladder.** Twenty-one patches carry parallel black lines on white at ±45°. Coverage is a = k/8 (k = 1…7) at pitches p = 0.4, 0.6 and 1.2 mm, with a 50 µm minimum feature, plus solid white and black. The app locks exposure, gain and white balance, then takes two frames:
- Frame A is in focus and supplies geometry, IDs and the sample.
- Frame B is taken with the lens driven to far focus. By thin-lens geometry the object-plane blur diameter D then approaches the entrance-pupil diameter, roughly 2.5–4 mm for phone main cameras (estimate). The requirement is D ≥ 2p.

Defocus is a normalised convolution acting on irradiance before the sensor. The patch-core radiance, taken at least D inside the edges, is therefore linear in coverage:

L(k,p) = L_w − a_eff·(L_w − L_k), with a_eff = k/8 + κ_c/p.

Here κ_c lumps every edge effect that scales with perimeter per area (2/p for lines): ink spread, registration bias and Yule–Nielsen lateral scattering. Let Λ_c = f_c⁻¹ be the unknown inverse tone curve, modelled as a monotone cubic spline with six knots and normalised so Λ_c(v_w) = 1 and Λ_c(v_k) = 0. Solve per channel:

min Σ_{k,p} [Λ_c(v_{k,p}) − (1 − k/8 − κ_c/p)]²

This gives 21 equations for 7 unknowns. Three pitches make κ_c observable and leave a curvature residual as a self-test. No ladder value depends on ink reflectance. Λ_c is learned in frame B and applied to frame A; solid patches present in both frames verify that the tone curve did not change.

**Anchors and reflectance scale.** The white anchor is a BaSO4-filled matte coat. Its reflectance factor R_w(λ) is batch-certified at 45°:0° by an ISO/IEC 17025 laboratory traceable to a national scale. The zero anchor is black flock in a 0.5 mm recess with a certified ratio to white of r_0 ≈ 0.01 (estimate). It measures veiling glare plus black level in each capture. White cells at six or more positions fit a second-order illumination field s(x). For any region x, the channel signal relative to white is:

r_c(x) = r_0 + (1 − r_0)·[Λ_c(v_x) − Λ_c(v_0)] / [s(x)·(1 − Λ_c(v_0))]

**Notch probes.** Three patches of Ho2O3, Nd2O3 and Er2O3 sit beside a binder-only blank. The oxides are ≥99.9 % pure, 1–5 µm, at 20–40 wt % in a BaSO4/acrylic binder, screen-printed 60–100 µm thick. Band positions are intrinsic and certified per batch: approximately 451, 537 and 641 nm for Ho; 525 and 585 nm for Nd; 488, 522 and 654 nm for Er. The patches therefore sample w_c at fixed wavelengths:

d_{m,c} = 1 − r_{m,c}/r_{blank,c} = ∫w_c(R_blank − R_m)dλ / ∫w_c R_blank dλ

A band 30–50 % deep and 10–15 nm wide dips an ~80 nm channel by roughly 4–8 % under smooth light. The dip is several times larger or smaller when an LED pump peak or fluorescent line coincides with it or misses it. Patch-mean noise is near 0.2 %. All of these figures are estimates.

Broad pigments cannot separate smooth from spiky illuminants; notches can. Solve w_c(λ) = Σ_j β_cj·b_j(λ) with β ≥ 0 by non-negative least squares over all Tier 1–2 patches. The dictionary b_j multiplies published camera-sensitivity principal components by illuminant atoms:
- CIE daylight, 4000–10000 K;
- Planckian, 2500–3500 K;
- phosphor-LED families with pump peak 440–465 nm;
- tri-band fluorescent.

The solution is retained as an ambiguity set W, containing every w_c that reproduces the patches within noise.

**Outputs.**
- **(a) Analyte quantity.** For a published spectral family R(λ;q), q̂ = argmin_q Σ_c [r_c − ∫w_c R(λ;q)dλ / ∫w_c R_w dλ]². Uncertainty is obtained by evaluating q̂ across W.
- **(b) Feeder comparison.** Sticker patches re-valued within registry tolerance bracket the sample. Interpolating between near-isospectral neighbours cancels residual spectral error to first order.
- **(c) General colour.** A 3×3 or root-polynomial map from r to CIE XYZ (D65) is fitted on a reflectance set weighted by the estimated w_c.
- **(d) Dimensions.** A homography from four corner fiducials in frame A gives pose. Scale comes from ladder pitch and the fiducial lattice, certified against a calibrated line scale. It is valid in the card plane.

**Supervisory gating.** As in rail block signalling, the default is stop. A tier grants "movement authority" downward only if its checks pass:
- **S1:** ladder residual ≤ 0.5 % of white and κ curvature within bound. This catches local tone mapping, HDR fusion and glare.
- **S2:** frame-B core ripple ≤ 5 %.
- **S3:** duplicate whites agree within 1 % after the field fit.
- **S4:** Tier 2 pigments are reproduced from the estimated w_c within 1.5 %. Otherwise W is widened or the card is flagged as soiled.
- **S5:** sticker drift is within tolerance. Otherwise the sticker has expired.
- **S6:** tilt ≤ 25° and fiducial-pair scale agreement ≤ 0.3 %.

Thresholds are starting points for validation. Each result carries a "transfer ticket" listing card ID, certificate hash, tiers passed and uncertainty budget. Optionally, anonymised residuals by batch ID feed a control-centre registry that revokes drifting batches.

Two optional embodiments carry wider uncertainty. A chrome-on-glass transmission slide serves microscopes, with defocus set by the stage. Fixed-focus cameras use the two finer pitches or a clip-on close-up lens.

## Physics & Logical Feasibility
Optical blur conserves energy and is linear in irradiance, so the mean radiance of a periodic binary pattern equals its area-weighted mean whatever the blur shape. At D ≥ 2p the residual modulation is a few percent, and its effect on the mean through a gamma-like curve is second-order (below about 0.05 %, estimate). Edge effects that scale with perimeter per area are linear in 1/p, which justifies the three-pitch intercept. The 4f absorption bands of rare-earth ions are shielded and shift only slightly with host. Full patch spectra are certified, so Kubelka–Munk non-linearity needs no approximation.

The assumptions are a global tone curve within a frame, near-uniform veiling glare across the card, and diffuse illumination without specular highlights. Three channels cannot remove metamerism. The method bounds it through W and through isospectral feeder comparison.

## Implementation Readiness & Key Constraints
The roadmap is an estimated 24–36 months:
1. Print ladders on PET by imagesetter, offset and UV inkjet. Verify 1/p linearity against a raw-capable camera, whose raw data are linear.
2. Formulate rare-earth inks and certify spectra on a reference spectrophotometer.
3. Build the capture app on Android Camera2 and iOS AVFoundation, both of which expose focus distance and exposure locks.
4. Publish the data-sheet schema and solver.
5. Run an inter-laboratory comparison through an ISO/IEC 17025 laboratory.
6. Validate each application under existing medical-software pathways (IEC 62304, ISO 13485), with the card as an accessory.

The main constraints are a 50 µm print feature, flock durability, phones that apply local tone mapping even when locked (S1 rejects these), and small-aperture cameras with insufficient blur.

## Utility & Purpose
Quantitative phone imaging fails across devices because tone curves, sensitivities and lighting are unknown and reference prints drift. This card supplies linearisation, glare subtraction, spectral weighting and scale in one capture, with an explicit uncertainty or a refusal. Immediate uses are:
- jaundice and anaemia screening;
- rapid-test, urine, water and soil strip readout;
- wound-area tracking;
- skin-tone reporting for dermatology datasets;
- stain normalisation for malaria, TB and pathology microscopy (slide embodiment);
- crop and food grading.

Beneficiaries are community health workers, small laboratories, agronomists and dataset curators who cannot afford spectrophotometers.

## Potential Applications & Impact
In research, the transfer ticket turns image datasets into measurement datasets. Models can then train on reflectance ratios with stated uncertainty rather than device-dependent RGB, which directly addresses cross-device generalisation and skin-tone bias audits. In industry, strip manufacturers need only publish a spectral family R(λ;q) once, instead of validating phone by phone. Printers gain a ladder that self-reports dot gain, which is useful for print quality control.

The ripple effects are an open, tiered reference layer analogous to a published timetable, on which independent apps can interoperate. A second effect is a route for national metrology institutes to disseminate reflectance and colour scales to consumer devices. A third is a general pattern for other sensors: anchor on invariants, re-value cheap tiers, and gate fail-safe.

## Market/Adoption Feasibility (If Applicable)
All materials are commodity items: PET or synthetic paper, mineral pigments, BaSO4, flock, and a few milligrams of rare-earth oxide per patch. Unit cost should be well below one US dollar at volume, with stickers at cents (both estimates). Production fits existing offset and screen lines. Software uses standard camera APIs, Data Matrix codes and CxF-style spectra. Certification is per batch, not per card, and uses existing accredited laboratories. Barriers are fragmented phone image pipelines, per-application clinical validation, and user tolerance for a two-frame capture of about 0.5 s.

## Risk & Counterarguments
- **Tone mapping.** Locally adaptive tone mapping violates the global-curve assumption. S1 detects it but may reject many devices unless manual or raw modes are available.
- **Defocus limits.** Defocus may be unattainable on fixed-focus or small-pupil cameras.
- **Spectral ambiguity.** Notch signals of a few percent may leave W wide under unusual narrow-band lighting.
- **Material stability.** Nd2O3 is hygroscopic. Mitigations are an overcoat or neodymium phosphate or didymium-glass frit, certified per batch.
- **Wear.** Flock and matte coats soil. Gloss from handling creates specular error.
- **Geometry.** Dimensional results are invalid off the card plane, for example on curved wounds.
- **Regulation.** Clinical claims require application-specific validation. The card alone confers no diagnostic clearance.

## Open Questions & Future Research Directions
- What is the achievable expanded uncertainty for r_c and for q across phone classes?
- How linear in 1/p is edge growth on each substrate and print process?
- Which dictionary size best trades W width against bias?
- Could additional intrinsic probes (thulium, dysprosium, or thin-film interference patches) tighten W?
- Can multi-angle frames detect gloss and extend scale to curved surfaces?
- Can fleet telemetry estimate lightfastness in service?

Further directions are skin-specific spectral families for bilirubin and haemoglobin validated across skin tones, transmission slides for stain standardisation, and a governance model for the open registry.

## Novelty Threshold Justification
**Medium novelty.** The mixture principle is known. The closest art uses [temporal or motion-blur mixtures (US8111290)](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/8111290), [edge blends with unknown ratios (US7986830B2)](https://patents.google.com/patent/US7986830B2/en), or [halftones as references for display curves](https://library.imaging.org/admin/apis/public/api/ist/website/downloadArticle/cic/20/1/art00015). Rare-earth oxides are known [spectrophotometer wavelength standards](https://pmc.ncbi.nlm.nih.gov/articles/PMC6687605/). Three things are new relative to these:
1. A passive printed ladder whose values are rational design coverages, integrated by commanded defocus, with three-pitch 1/p extrapolation cancelling edge growth.
2. Rare-earth notch patches as wavelength-anchored probes of E·S_c for trichromatic cameras.
3. Fail-safe tiered re-valuation of cheaper references.

Three searches found no disclosure of (1) or (2). That is limited evidence of absence, not proof.

## References & Prior Art Checks
From recall, not searched:
- ISO 14524; ISO 17321-1; ISO 17972.
- Debevec & Malik, SIGGRAPH 1997.
- Lin et al., "Radiometric calibration from a single image," CVPR 2004.
- Jiang et al., "What is the space of spectral sensitivity functions for digital color cameras?" WACV 2013.
- Burggraaff et al., Optics Express 2019.
- Yule & Nielsen, TAGA 1951.
- de Greef et al., "BiliCam," UbiComp 2014.
- WHO Haemoglobin Colour Scale.
- Labsphere rare-earth wavelength calibration standards.

**Prior art searched:**
1. Query: "camera response function OECF calibration target binary line pattern known area coverage defocus blur spatial averaging halftone linearity". Used: [US8111290](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/8111290); [Ha et al., ICCV 2015](https://openaccess.thecvf.com/content_iccv_2015/papers/Ha_Accurate_Camera_Calibration_ICCV_2015_paper.pdf).
2. Query: "holmium oxide OR neodymium oxide OR didymium reference patch RGB camera color chart illuminant spectrum estimation spectral sensitivity narrow absorption bands". Used: [NIST holmium oxide](https://pmc.ncbi.nlm.nih.gov/articles/PMC6687605/); [NIST SP 250-48](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication250-48.pdf); [US9740028](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9740028).
3. Query: "radiometric calibration camera response from defocused halftone OR "duty cycle" OR "area fraction" black-white stripe target known mixture ratios out-of-focus averaging tone curve estimation". Used: [Webcam based display calibration](https://library.imaging.org/admin/apis/public/api/ist/website/downloadArticle/cic/20/1/art00015); [US7986830B2](https://patents.google.com/patent/US7986830B2/en); [US2012/0098976](https://patents.justia.com/patent/20120098976).

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/defocus-integrated-coverage-ladder-card-with-rare-earth-notch-probes-for-camera-metrology)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-defocus-integrated-coverage-ladder-card-with-rare-earth-notch-probes-for-camera-metrology)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-defocus-integrated-coverage-ladder-card-with-rare-earth-notch-probes-for-camera-metrology)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Defocus-Integrated-Coverage-Ladder-Card-with-Rare-Earth-Notch-Probes-for-Camera-Metrology.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Defocus-Integrated-Coverage-Ladder-Card-with-Rare-Earth-Notch-Probes-f.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Defocus-Integrated-Coverage-Ladder-Card-with-Rare-Earth-Notch-Probes.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/N5RBeg9iIBel-937fD8M213IrKdl7kTKSMcnWKkvsas)
- [View Implementation Guide on Arweave](https://arweave.net/WdcWyXnJfoGXH2l1QAJY8A3mNtFKv7QZpShbZt-UgD8)

**Suggested Citation:**
> Unpatentable.org (2026). *Defocus-Integrated Coverage Ladder Card with Rare-Earth Notch Probes for Camera Metrology.* Defensive Publication Series.
> https://unpatentable.org/innovation/defocus-integrated-coverage-ladder-card-with-rare-earth-notch-probes-for-camera-metrology

---

```json
{
  "domain": "Physical Sciences & Materials",
  "subdomain": "Imaging Metrology",
  "published": "2026-12-01",
  "arweave_main_tx": "N5RBeg9iIBel-937fD8M213IrKdl7kTKSMcnWKkvsas",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "WdcWyXnJfoGXH2l1QAJY8A3mNtFKv7QZpShbZt-UgD8",
  "value_unlocked": "$48B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
