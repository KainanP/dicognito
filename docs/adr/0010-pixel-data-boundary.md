# 10. Pixel data is out of scope for 1.0; the burned-in annotation guard looks at the header

Status: Accepted

Date: 2026-12-13

## Context

Ultrasound frames, photographs, screen captures, dose screens and scanned documents often have names and dates burned into the pixels. dicognito changes the header only, so such an object is not anonymized.

The only protection is `BurnedInAnnotationGuard`. By default (`--assume-burned-in-annotation if-yes`, `--on-burned-in-annotation warn`) it warns only when `BurnedInAnnotation` is `YES`. The attribute is Type 3 or conditional in most IODs and is routinely absent on exactly the objects that have burned-in text, so the default guard rarely fires. `unless-no` warns about every object that does not say `NO`, including nearly every CT and MR image, so it is too noisy to use.

Redacting pixels is a separate product: decoding compressed transfer syntaxes needs numpy and image codec plugins (a large step up from `pydicom` alone), re-encoding lossy data changes images, rules for where text appears are per manufacturer and model, and OCR adds heavy dependencies and missed text. A half-working feature invites false confidence. dicognito's value is in the header.

## Options considered

1. **Redact pixels in 1.0.** Reverses the plan, adds dependencies, and delays 1.0 for a feature that is hard to validate.
2. **Do nothing; keep the header-only guard.** The guard keeps missing the objects it exists for.
3. **Stay header-only; make the guard find likely burned-in text from header signals, still as a warning, and state the boundary.**

## Decision

Option 3. dicognito 1.0 does not read, change or redact pixel data, and says so in the first screen of the README. Redaction is not planned or promised for any release; proposing it later is a new decision.

**The guard.** An object is flagged when:

- `BurnedInAnnotation` is `YES`; or
- `BurnedInAnnotation` is absent and a header signal says text is likely.

An explicit `NO` is believed, because the producer made a statement. `--assume-burned-in-annotation` keeps its three values: `if-yes` flags the two cases above, `unless-no` flags everything not marked `NO` as today, and `never` flags nothing.

**Signals** (initial list):

| Signal | Why it is included |
|---|---|
| Modality `US`, `XC` or `OT` | Ultrasound machines burn in patient name, ID and date as a matter of course. External-camera photographs and "other" images are often labelled. |
| A Secondary Capture SOP class (single and multi-frame) | Screen captures and scanned or photographed documents. Dose-report screens arrive as secondary capture images. A Radiation Dose Structured Report has no pixels. |
| `ConversionType` present | The object was converted from a non-DICOM image, which is what secondary capture means in practice. |
| `ImageType` contains `SCREEN SHOT` | A screen capture. |

**Not included, on purpose.** `ImageType` value `SECONDARY` alone marks any image derived after the exposure, including multiplanar reformats and other derived CT and MR images, and almost none of them carry text. Whole-slide microscopy (`SM`) is not flagged by modality, because the label image is one of several images in a slide's set and the tiled slide itself has no text; a label image could be flagged by `ImageType` containing `LABEL`, a signal the list may add. The list is deliberately narrow. Its aim is to name the object types whose text is the rule and not the exception.

**Action.** The default stays `warn`. `--on-burned-in-annotation fail` stays available and fails on every flagged object. The end-of-run summary counts flagged objects, so a warning is not lost in a long log.

**Changing the list later.** The signals are code and documentation, not a promise of exact behaviour. A change to them never alters a written file, because the guard only warns or stops the run. Widening the list adds warnings, and for a user who chose `fail`, new failures, so under ADR-0002 it is a meso change, noted in the release notes. Narrowing it removes warnings and is announced the same way, because a user may rely on one. Neither affects a user on the default beyond log lines.

**`PatientIdentityRemoved`.** `PatientIdentityRemovedUpdater` sets `PatientIdentityRemoved` to `YES` when `BurnedInAnnotation` is `NO`. ADR-0007 says the default does not set `PatientIdentityRemoved`, because it deviates from PS3.15 Basic and the flag would over-claim. The two disagree. The updater is removed, with the other change to the default (a macro change under ADR-0002), and no code changes in this ADR's PR.

## Consequences

- A user who anonymizes ultrasound or secondary capture data sees a warning per object from the default run, and a count at the end, where today they see nothing unless the producer set `YES`.
- A user with `--on-burned-in-annotation fail` in a script may see new failures when the signals are first added. The release notes name them.
- Objects can still have burned-in text that no signal sees, and flagged objects can be clean. The documentation says the guard is a heuristic, and that dicognito does not inspect pixels.
- Users who need redaction must do it outside dicognito, before or after. The README says to.
- The 1.x sketch of an optional pixel extra (rectangle rules, no OCR, no lossy re-encoding) stays in the planning notes. This ADR makes no commitment to it.
- The default no longer sets `PatientIdentityRemoved`. Removing the updater changes output for any file with `BurnedInAnnotation` `NO`.
