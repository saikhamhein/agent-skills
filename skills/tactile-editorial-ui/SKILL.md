---
name: tactile-editorial-ui
description: Design, implement or critique original tactile editorial UI, technical monographs, instrument panels, material-led data dashboards, interactive field guides and museum-style product pages. Use for material-led editorial interfaces and requests combining scientific illustration, physical samples, paper relief, engraved scales, technical typography or selective skeuomorphism with usable digital controls. Avoid applying by default to unrelated UI work.
---

# Tactile Editorial UI

Make a specific subject easier to inspect. Give the page the discipline of an edited technical publication and give physical depth a useful job.

## Establish the idea

1. Identify the user's main question, the object under inspection, the primary action and the visible consequence. Preserve the requested platform, existing behavior and real content. For a critique, diagnose the current hierarchy and propose targeted changes.
2. Study references as relationships. Record what catches the eye, where it leads and how the eye gets back. Separate things visible in the image from motion or usability you infer. Avoid claims that physical realism earns trust or improves performance without testing.
3. Derive 2 different compositions from the task. Choose the clearer reading path. Change the spatial arrangement, material family, graphic motif and interaction from any single reference. Put the reference aside before constructing. Never trace screenshots, appropriate artwork, reuse the creator's copy, reproduce their prompt or reconstruct a distinctive arrangement with substituted nouns.
4. Use [case notes](references/cases.md) for comparison or a new direction. Use [construction](references/construction.md) for technical implementation, motion, accessibility and repair. Choose colors and type with [the pairing guide](references/type-color.md). Compare the [type and color specimen](assets/type-color.svg) and adapt the optional [CSS](assets/type-color.css) to the project. Use these as references, never as a fixed look.

## Compose in 3 passes

**Pass 1. Print the information.** Start in flat monochrome with the real words. Set 1 dominant name or reading, 1 spatial explanation and 1 way to inspect or change it. Anchor them to shared edges. Add a deliberately quiet region beside density. Align figure numbers, rules, units and baselines. Try a dominant field with a narrow register, a split spread or a continuous annotated section. Use an equal grid only when the items deserve equal comparison.

- Set titles with a decisive silhouette. Use a readable text face and tabular numerals for values. Limit mono, tracked capitals and rotated type to short supporting marks. Keep essential text upright, selectable and legible at actual size.
- Let the subject supply the color family. Keep 1 contrasting signal for selection or change. Pair it with position, label, symbol or weight. Keep error and warning meanings distinct.
- Link each measurement to what it describes. Draw leaders to a real endpoint, position ticks from the scale and derive the main illustration, overview and precise readout from the same data. Include units, reference point and time basis where relevant. Label simulations. Omit ungrounded precision, fake telemetry, filler tables, serials and barcodes.

**Pass 2. Construct the object.** Give the material a role in the interaction. Let a user choose a shade by its woven edge or locate a part by selecting its winding. For a photoreal brief, use available photography, original renders or image generation for the material study. Keep working labels, controls and exact geometry separate. Avoid substituting a generic vector dial for a detailed specimen. Disclose which parts are illustrative.

Pick 1 material for the support, 1 for the focal object and a plausible way they meet. Make the joint visible. Try a lens seated in a machined recess, translucent film held over a print, or a fabric edge passing under a retainer. Include a specific thickness cue such as a bevel interrupted by an overlap. Avoid adding generic shadows to every section.

- Fix a light direction. Distinguish contact, cast and inner shadows. Let grain follow the material and stop at its boundary. Keep ink flush and crisp. Place the highest tactile contrast on the subject or primary control. Reserve raised control silhouettes for things that work.
- Relate 2 scales of the same phenomenon, such as a whole assembly and its section, a map and a transect, or a sample and its distribution. Repeat a meaningful anchor between them. Remove any detail that competes with the task.
- For direct comparisons, match units, origin, sampling window and scale. Keep both subjects visible where possible. Synchronize the cursor, label any normalization and mark unavailable ranges. Keep grain, glare and decorative occlusion off the evidence.

**Pass 3. Make it usable.** Define the state model before polish. For every action, connect input → changed object → updated value → accessible feedback. Preserve an obvious way back. Use real controls and concise labels. Show a persistent selection after a press ends. Offer a direct alternative to drag, hover or rotation. Respect reduced motion.

- Collapse by reading priority. Keep the object, current value and control close. Redraw or simplify secondary annotations for small widths. Move fine details into a readable list or disclosure. Avoid shrinking a poster to phone width.
- Match the requested output. Deliver functioning state changes for a UI build. In a static concept, identify intended behavior without claiming it works. In production, preserve loading, empty, stale, disabled and error states where relevant.

## Review before handoff

- Read at thumbnail size, 100% and narrow width. Name the first 3 things seen. Fix competing focal points, drifting alignments, tiny units and clipped labels. Remove the texture layer and check that structure survives.
- Audit every depth cue against the same light. Check the contact edge at high zoom and look for clipped shadows, floating labels and repeated uniform bevels.
- Test keyboard, touch targets, visible focus, contrast and reduced motion. Exercise extremes, missing values and the longest label. Check linked figures against an independent calculation. Say what was actually rendered or tested.
- Compare silhouettes to the inspiration once more. If the result still reads as a reskin, change the composition or mechanism. Present the result first and briefly explain the functional reason for the most important material decision.
