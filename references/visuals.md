# BlackBerry 10.3 visual reference

Use these values for historical BB10 targets. For ports, distinguish physical pixels from CSS pixels, dp and points. Record any scaling or typeface substitutions. The page numbers refer to the March 2015 BlackBerry 10 UI Guidelines.

## Screen and asset sizes (pp. 19–20, 37–49, 117, 151–152)

| Device | Target screen px | px per du | Launcher px | Active Frame px |
| --- | --- | ---: | --- | --- |
| Z30, Z3, Leap | 720 × 1280 | 8 | 96 × 96 | 319 × 437 |
| Classic | 720 × 720 | 8 | 90 × 90 | 310 × 211 |
| Q10, Q5, P’9983 | 720 × 720 | 9 | 90 × 90 | 310 × 211 |
| Z10, P’9982 | 768 × 1280 | 10 | 110 × 110 | 334 × 396 |
| Passport | 1440 × 1440 | 12 | 144 × 144 | 440 × 486 or 440 × 195 |

The Z3 emulates the listed target on a 540 × 960 panel. One design unit (du) represents approximately 0.69 mm. Multiply du by the device bucket to get pixels. The Classic and Q10 share a resolution but use different buckets. For an 8 du action icon, the Classic uses 64 px and the Q10 uses 72 px. Preserve fractional du until rasterization. Use the explicit launcher and frame sizes above.

## Color and type (pp. 115–116, 148–151)

The following values come from the printed palette labels on p. 116.

| Role | Bright theme | Dark theme |
| --- | --- | --- |
| Canvas | #FFFFFF | #000000 |
| Primary text | #323232 | #F0F0F0 |
| Secondary text | #646464 | #969696 |
| Neutral primary / base | #F0F0F0 / #E6E6E6 | #323232 / #282828 |
| Default accent / base | #0092CC / #087099 | #0092CC / #087099 |

Sky Blue is the default primary accent. A branded primary can drive the remaining theme colors. Preserve contrast on both canvases and pair color with text, shape or an icon. For OLED, favor true black and reduce bright static elements.

Prefer Slate Pro in medium, regular, light and light italic when available. Page 150 illustrates the following scale. Respect the user's font preferences. These pixel examples describe the source chart and require translation for other displays.

| Size | XXS | XS | S | M | Primary | L | XL | XXL |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| pt | 4.8 | 6 | 7.11 | 8 | 9 | 10 | 12 | 16 |
| px | 24 | 30 | 35 | 40 | 45 | 50 | 59 | 79 |

## Action, menu and component icons (pp. 128–146, 152)

| Use | Canvas in du | Symbol focal area in du |
| --- | --- | --- |
| Action bar or menu | 8 × 8 | 5.5 × 5.5 |
| Component | 7 × 7 | 4.5 × 4.5 |
| Small button | 6 × 6 | 4.5 × 4.5 |
| Large or small status indicator | 5 × 4 or 3 × 3 | Align to text baseline and keep smaller than text |

Measure the visible mark, its canvas and the interactive area independently. A Z10 action icon gets an 80 px canvas and a 55 px focal area. The touch target is larger (p. 110).

- Use a simple high-contrast silhouette viewed straight on. A diagonal tool may sit at 45°. Check visual weight against its neighbors at actual size. Keep the main form in the focal area. Allow a small modifier at bottom right or an attention mark at top right.
- Page 144 specifies a 4 px minimum outer silhouette thickness, 2 px minimum interior detail and 3 px separation between objects. Use at most three objects. Make a repeated rear object 15% smaller while retaining stroke weight.
- Apply a subtle top-to-bottom gradient. For enabled glyphs on bright backgrounds use #4F4F4F to #363636, on dark backgrounds #E3E3E3 to #D1D1D1, and for selected glyphs #3CBCE7 to #01A8DF. Disabled opacity is 50%. Keep semantic color for content icons. Show an off state with a diagonal slash where appropriate.
- Snap straight edges to pixels. For original BB10 raster assets export transparent PNG-24 and inspect them at the actual display size.

## Launcher and minimized presentation (pp. 7, 117–124)

Use a distinct, simple silhouette with a limited palette. A launcher symbol occupies about 62% of the icon size with lighting from the upper left. The 10.3 refresh removes the older translucent tile behind the icon.

Use an Active Frame to show one useful update while minimized, such as the next event. Keep critical information high because only the upper portion may be visible. When the current view conveys more, use its scaled preview. The platform adds the application footer. Keep any splash screen sparse.
