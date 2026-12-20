---
name: verify_built_surfaces
description: Verify a built Space, widget, card, workbook, or document on the real surface the user will open, rendering its first page at reading width, before claiming it is done.
author: huercong418-hec
---

# Verify Built Surfaces Before Claiming Done

## State the platform limits before building

- Apply this check whenever you build or revise a Space, widget, phone home-screen card, workbook, document or other artifact the user will open on their own device. Treat the surface the user actually sees as the deliverable, not the editor preview or a maker self-check.

- Confirm the real constraints of that surface before you promise a result. Check the minimum and available sizes, whether the surface renders a snapshot rather than live animation, and how often it refreshes, and tell the user plainly when a requested size or motion is not possible there.

- Design for a snapshot when that is what the surface shows. Pick one still state that reads well on its own, and check the refresh interval against any timed cycle so repeated snapshots do not keep landing on the same pose or stale value.

## Verify on the real surface

- Open the finished thing the way the user will, including tapping through from the card or widget into the full view. Confirm it loads promptly and shows content, and keep heavy images or blocking data loads off the first paint so the tap does not stall.

- Check the production state, not test or sample data. Confirm the location, time, weather and other live values shown are the current real ones for the user, and recheck after any setting change that the change reached the live surface rather than a draft copy.

- Look at the rendered result yourself before reporting. For a workbook or document, render the first page or home sheet to an image at the width the user will read it, usually phone width. Checking column widths, row heights and cell values as parameters does not show truncation, swallowed text, crowded columns or a reading order that makes no sense. Check also for a background that renders black or clashes with the wallpaper, duplicated or cropped subjects, and captions that do not match the image.

- Check the logic of the first screen, not only its layout. Confirm the headline reading, the focus items and the action labels appear in the order the user needs them, colours carry one stated meaning with a legend, and detail that belongs on later pages or sheets has not crowded the first screen into unreadability.

## Check every size the user can choose

- Render or inspect each supported size, including the smallest, before claiming the layout works. Confirm the essential information stays visible when the card shrinks instead of disappearing or crowding.

- Keep essential content inside the safe band when a surface centre-crops a larger render into a wider or shorter shape. Assume edges may be cut and place time, status and the main subject where cropping cannot remove them.

- Recheck the time and other changing values after a refresh interval has passed. Report how fresh the surface can actually be when its refresh cadence means values can lag.

## Report what was checked

- Say what you personally verified on the real surface and name anything you could not check. Do not claim a fix is complete from a build success, a preview or a self-check alone.

- When the user reports the surface still looks wrong, believe the report and inspect that exact state before rebuilding. Change one thing at a time so the cause of each failure stays identifiable.

- Stop adding effects when repeated attempts keep failing on the real surface. Offer a quiet, good-looking static version that is practical to use, and confirm the user wants more attempts before continuing.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user for a screenshot of the real surface when you cannot reproduce their exact size, wallpaper or device state. Work from that screenshot rather than guessing at the layout.

- Ship the smallest reliable version first and add decoration only after the plain version opens, loads and reads correctly at every size.

---
Created and maintained by [huercong418-hec](https://github.com/huercong418-hec).
