---
name: cascades-ui
description: Design, implement or audit BlackBerry 10 smartphone interfaces, including BB10.3 Cascades navigation, signature actions, sheets, menus, icons and touch behavior. Use for /cascades-ui or an explicit BB10-style port to another platform. Keep PlayBook tablet conventions separate.
---

# BlackBerry 10 UI and UX

All original guidance is credited to BlackBerry. This unofficial skill is an AI-assisted extraction and paraphrase of *BlackBerry 10 UI Guidelines*, published March 23, 2015, document SWD-20150323101558865. Original publication © 2015 BlackBerry. All rights reserved. No affiliation with or endorsement by BlackBerry is implied.

## Choose the reference

Start with the primary user task, target display, input methods and requested deliverable. Use the 10.3 refresh unless the user requests an earlier version. Pages 5–8 compare versions. For an Android, web or other port, preserve the host's accessibility, safe areas and system gestures. Identify project-specific choices and adaptations separately from the historical guidelines.

- For **measurements, fonts, palette, icon construction and Active Frames**, read [Visual reference](references/visuals.md). The device bucket determines pixels per design unit. Never infer it from resolution alone.
- For **forms, controls, feedback, saving, notifications and deletion**, read [Interaction reference](references/interactions.md).
- For **visual comparisons**, inspect the relevant pages of the optional local PDF at `references/blackberry-10-ui.pdf` or a supplied copy. Use the app screenshots and chart labels. Page margins belong to the publication. Without the PDF, use the included guidance and mark any missing dimensions as estimates or unknowns.

## Compose a screen (pp. 5–18, 22–50)

1. Put the content and the most common next action within easy reach. Favor one-handed portrait use. On tall touch devices place frequent actions in the lower two-thirds. Use flexible stack or dock layouts. On square BB10 phones use portrait only, let titles and filters scroll away when needed, and drop split panes that leave too little content visible.
2. Use a flat black or white canvas, simple shapes and whitespace to separate groups. Give color a job, such as identifying a signature action or selection. Keep status legible without color. Use Slate Pro where available and the Sky Blue accent (#0092CC) unless the app has its own signature color.
3. Choose a list for scanning, grid for visual browsing, free canvas for spatial content or detail view for a single item. Skip redundant titles. Let a tap restore hidden controls in immersive views.
4. Work through the primary flow before alternate paths. Preserve the user's position on return. Check empty, loading, populated, failed and keyboard-open views as applicable.

## Navigation and actions

| Decision | BB10 behavior | Pages |
| --- | --- | --- |
| Equal sections | Use up to four bottom tabs at the root only. Favor the center for the busiest tab. A left sidebar holds overflow tabs in priority order. | 23–26 |
| Hierarchical detail | Put Back at the far left of the bottom bar. Return to the parent inside the current tab. Swipe right on content to go back or drag Back right to peek. Back never exits the app. | 25–27 |
| Same content, different filter | Use two to four segments. Place All or the most used choice first. Remember the filter on return and start at the first segment on a fresh launch. Place local filters directly above the affected content. | 33–34 |
| Frequent actions | Fix the action bar to the bottom. Aim for three or fewer actions. Leave unused space. For a high-frequency action like Compose, raise a circular accent button just above the bar and keep it reachable during scrolling. | 7, 31–32 |
| Other screen actions | Open overflow at the right end of the bar. Put app actions first, platform actions next, then Select More and Delete last. | 35, 77–79 |
| Item actions | Tap performs the obvious action. Hold opens contextual icons, then drag left to expose labels. Keep the default tap action out of that menu. | 79–81 |
| App-wide commands | Swipe down from the top for a maximum of five global commands, with Help far left and Settings far right when present. | 37, 81–82 |
| Temporary multi-field task | Slide in a full-screen sheet from the right. Put Cancel at top left and Save or Send at top right. Allow peek without swipe dismissal. Restore the underlying position on completion. | 35, 84–85 |

For the signature action, compare the **rendered** circle, glyph center, neighboring controls, left and right insets, labels and overlap against p. 31 and the project's reference. Page 31 illustrates a centered, raised action with labels. Treat a project's icon-only bar or specific circle diameter as a local choice unless separately documented. In typing-heavy views, keep essential actions clear of the keyboard, using the title bar when needed.

## Verify behavior and fidelity (pp. 51–61, 73–75, 110–114, 147)

- The guide gives a custom hit-area minimum of 101 × 101 px (7.2 mm) and calls for density-aware sizing. Check physical size on the target device. For ports use the host's units and minimums. Verify a generous release region and separate targets. A screenshot alone cannot establish the hit area.
- Leave bezel gestures to the system. Provide a discoverable equivalent for gestures unavailable on a port. Support visible trackpad focus and logical traversal on Classic. Keep gestures reversible and transitions responsive. Limit combined effects to two per element.
- Test larger type, screen-reader labels, non-color cues and keyboard reach. Compare actual margins, alignment, type, rendered glyph bounds and theme colors at the chosen viewport. Separate measured differences from visual estimates.
- For an audit, prioritize findings by task impact. Give the observation, source page and concrete correction. For an implementation, report the states and devices actually checked.

## Optical review

Apply these five checks to peer icons, controls and repeated UI elements. This is an additional review standard introduced in this skill. Historical platform specifications still apply.

1. **Visually aligned** — compare visible edges, baselines, spacing and internal details across each row and column.
2. **Visually proportional** — preserve natural shapes and balance visual weight, stroke thickness, detail and negative space against the group.
3. **Visually centered** — center each symbol within its container, then center the complete object in its slot. Account for asymmetric details and directional shapes.
4. **Visually the same height** — compare apparent tops and bottoms. Adjust rounded or pointed extremes when they look shorter than flat edges.
5. **Visually the same width** — compare apparent side edges and breathing room independently of height. Redraw narrow or wide forms as needed without stretching them.

Render the set side by side at actual target size, including its smallest export. Compare visible artwork before effects, then inspect the finished result in context. Use guides to catch offsets and remove them for a final visual check. Equal canvases and passing bounds checks alone cannot establish optical balance. Preserve hit areas and intentional hierarchy. Correct outliers and recheck their neighbors. Report any unverified size or deliberate exception.

Compare action glyphs within their density bucket. Center the signature glyph inside its raised circle and preserve the circle’s intentional prominence.
