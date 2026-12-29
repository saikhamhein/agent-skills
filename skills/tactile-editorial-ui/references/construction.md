# Construction and checks

## Establish scale

Use these as starting ranges, then inspect at output size. Defer to the product's existing type and spacing system.

- Try a 12-column desktop page with a 7/5 or 8/4 division. Use 4 columns on narrow screens. Allow figure labels to move outside the figure. Set a minimum readable text width before picking the breakpoint. A 380 px figure, 32 px gutter, 320 px text region and 2 × 24 px margins require 780 px.
- Try 16–18 px body text, 13–15 px instrument labels, a 40–80 px short title and 1 px rules. Anchor text to a 4 px rhythm with 2 or 3 major alignments. Let unrelated groups breathe. Use a rule, spacing or tone change for a boundary before stacking all 3.
- Keep 1 focal illustration at meaningful scale. Develop its large silhouette, internal structure, contact detail and final finish in that order. In a photo-led layout, crop from the relevant feature. Preserve a scale cue and identify any illustrative reconstruction.
- In Figma use auto layout for text and controls, clip only surface layers, keep diagrams in local frames, and build variants for the actual states. On the web use grid, semantic HTML and a responsive SVG for measured geometry. In native toolkits use device-independent units, system semantics and cached static paint layers.

## Make matter legible

For upper-left light, a raised edge catches light at the top left and darkens at the bottom right. A cavity shades its top-left interior and reflects light at the opposite lip. A cast shadow runs away from the light and softens with separation. Keep a narrow, darker contact band at the seat. Rotate the entire model if the subject image has different lighting.

| Material | Distinguishing cues | Avoid |
|---|---|---|
| Uncoated stock | Broad diffuse shading, slight fiber at print scale, thin edge and narrow occlusion at a fold | Uniform dirt over text |
| Anodized metal | Directional brushing, changing reflection around a turned rim, fine edge glint, dry ink marks | Chrome gradients across the entire panel |
| Translucent resin | Darker thick edges, restrained reflection, background visible with local attenuation | White haze over labels or a blur on every panel |
| Textile or mesh | Grain follows tension, edges compress at contact, spacing changes around a bend | Screen-wide noise or moiré at small sizes |
| Engraved line | Thin shadow on the lit side of the cavity, pale opposing rim | Double printing functional text |

Keep scene, annotation and interaction layers separate. Use real artwork, original vector construction or appropriately licensed photography. Keep generated image lettering and ornamental plots out of measured information. Put an SVG filter in local bounds with padding for its shadow. Use low-opacity texture only on the painted surface, ignore pointer events there and avoid animating large filters.

## Example of a shallow key

Use a native button with aria-pressed for a persistent toggle. For mutually exclusive choices use labeled radio inputs and style their checked labels instead. Preserve the focus indicator on the visible part.

```css
.key {
  min-block-size: 44px;
  min-inline-size: 44px;
  color: #172725;
  background: linear-gradient(#faf9f2,#e4e3d9);
  border: 1px solid #636b64;
  border-radius: 5px;
  box-shadow: inset 0 1px #fff, 0 2px #73796e, 0 4px 5px #14252133;
  transition: transform 90ms ease-out, box-shadow 90ms ease-out;
}
.key:enabled:active {
  transform: translateY(2px);
  box-shadow: inset 0 1px 3px #14252155;
}
.key[aria-pressed="true"] {
  background: #183c36;
  color: white;
  text-decoration: underline;
  text-underline-offset: .2em;
  box-shadow: inset 0 2px 4px #07181499;
}
.key:focus-visible { outline: 3px solid #0067c0; outline-offset: 4px; }
@media (prefers-reduced-motion: reduce) {
  .key { transition: none; }
  .key:enabled:active { transform: none; }
}
@media (forced-colors: active) {
  .key[aria-pressed="true"] { border: 3px double ButtonText; }
}
```

For a sliding aperture, constrain the opening to the frame and move only its boundary. For a lifted sample, anchor its near edge and grow the far shadow with distance. For a page reveal, keep the reading region stationary after arrival. Avoid inertia on precise inputs. In reduced motion, go directly to the same end state.

## Check the data and the result

- Use 1 source of truth. Map a linear quantity v to x = left + width × (v − min) / (max − min). Invert vertical coordinates on a downward screen axis. Handle zero spans explicitly. Show missing values as unavailable. Indicate out-of-range data instead of silently clamping a reading.
- For an optics example, derive entrance pupil diameter D = f/N for focal length f and f-number N. At 50 mm and f/4, D = 12.5 mm. Relative ideal light at fixed scene and shutter is (Nref/N)². Map diameter to diameter. Keep the iris illustration schematic. Do not infer actual blade dimensions from entrance pupil diameter.
- Render near 360 px and 1280 px and check enlarged type. Aim for 44 px touch targets, at least 4.5:1 normal text contrast and 3:1 for large text and necessary non-text marks. Test the least favorable background including gradients. Keep focus visible on both paper and dark surfaces.
- Inspect the selected, pressed, released, disabled and error cases. Test arrow keys, tab order, escape from overlays and non-drag input. Announce committed changes concisely. Avoid live announcements for every animation frame.
- If it feels like a poster, bring the current value and action together. If it feels like a toy, remove relief from labels, fields and secondary regions. If it feels flat, refine a single joint before adding effects. If it looks generic, replace ornamental diagrams with a subject-specific view tied to the task.
