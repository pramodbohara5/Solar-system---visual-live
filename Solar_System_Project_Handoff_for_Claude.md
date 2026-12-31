# Solar System / Galaxy 3D Live — Project Handoff for Claude AI

## 1. Project identity and where to work

- **GitHub repository:** https://github.com/pramodbohara5/Solar-system---visual-live
- **Branch:** `main`
- **Main file:** `index.html`
- **Live GitHub Pages URL:** https://pramodbohara5.github.io/Solar-system---visual-live/
- Continue in this existing repository. Do not create a new repository or replace the project with an unrelated template.

## 2. What the user is building

A polished, mobile-first 3D universe explorer. The main visual should be the Milky Way / galaxy and, as the user zooms in, the Solar System, Sun, planets, Earth and Moon. The user wants natural-looking, smooth, responsive movement and useful details, not a cluttered science-fiction particle animation.

The user communicates in romanized Nepali. Keep explanations simple and concise. They expect changes to be made directly in GitHub and want the live URL after successful commits.

## 3. Core visual and UX requirements

### Main display
- The universe / galaxy must remain the visual focus.
- Do not cover the galaxy or planets with oversized menus, toolbars, labels, or control panels.
- Keep universe details in a small, neat information card that does not obstruct the main visual.
- Use a clean, consistent font and consistent colour palette (dark/black space background with blue, green, and white accents).
- Menus should be compact, aligned, and comfortable on both mobile and desktop. The user previously disliked oversized controls and desktop-style layouts on mobile.
- Avoid decorative/random-looking floating particles that do not represent meaningful objects. The galaxy may contain stars to represent the galaxy, but do not present random points as actual satellites, asteroids, or live tracked objects.
- On close Solar System / planet zoom, fade or hide the distant galaxy star field so it does not look like unexplained particles around the planets.

### Navigation and menu
- Keep the main display clean.
- Put zoom, rotation, revolution, pause/play, speed and other controls inside a clearly organised Settings / Control Center menu box.
- Menu should open and close reliably, remain usable on mobile, and not overlap the important universe details.
- The user specifically requested that the menu box contain all zoom-in / zoom-out and rotation / revolution controls.
- Planet and universe details should be shown separately in a small non-obstructive details card.

## 4. Required interactions

### Zoom
- Two-finger pinch on mobile: spread fingers to zoom in, bring them together to zoom out.
- Zoom in/out should be smooth and proportional to the user's gesture.
- Zoom should not jump suddenly, overshoot, or move to an unexpected place.
- Double-tap / double-click zoom should not cause a large sudden jump.
- Zoom range should let the user explore from the galaxy down to the Solar System and individual planets.
- Provide accessible Zoom In and Zoom Out controls in the menu.
- Keep a zoom slider available in Settings.

### Rotation / 360-degree view
- Manual drag rotation should work naturally and smoothly.
- On mobile, one-finger drag should rotate the view when Drag Rotate is enabled.
- On desktop, mouse drag should rotate when enabled.
- Auto 360-degree rotation should be available with an on/off toggle.
- Provide a rotation-speed slider.
- Rotation must not make the camera spin unexpectedly or make the view difficult to control.

### Planetary revolution and rotation
- The Sun should remain the central reference for the Solar System.
- Planets should orbit / revolve around the Sun.
- Planets should also rotate on their own axes.
- Moon should orbit Earth.
- Motion should be smooth and visible, with a speed that is easy to observe. The user recently asked to make revolution/rotation more noticeable after it had become too slow.
- Pause / Play should pause and resume planetary movement consistently across all controls.
- Reset should return to the intended Galaxy starting view and restore control states.

### Selection and details
- User should be able to select a planet (including by tapping/clicking the visible planet where feasible).
- Provide a planet selector in Settings.
- Selecting a planet should smoothly focus/zoom to it.
- Show concise facts/details for the selected planet without blocking the view.
- Include Sun, all eight planets, Earth and Moon in the experience.

## 5. Earth, Moon and live data expectations

The user wants Earth and Moon to have realistic-looking visuals and access to live satellite / mission information, ideally similar to Google Earth / live maps.

Important truthfulness requirement:
- Do not claim that a locally rendered Three.js Earth or Moon model is live satellite video or live imagery unless a real data feed has actually been integrated.
- The current page has external NASA resources for real imagery / mission exploration:
  - NASA Worldview: https://worldview.earthdata.nasa.gov/
  - NASA Eyes: https://science.nasa.gov/eyes/
  - NASA Solar System Eyes: https://eyes.nasa.gov/apps/solar-system/
  - NASA Moon Trek: https://trek.nasa.gov/moon/
- Keep these links clearly described as external NASA resources.
- The current page states that its 3D Earth and Moon are visual models, not live satellite video.
- The user would like future improvements to include better Earth texture, more accurate planet appearance, live satellite / mission data, and Earth surface exploration. Do not fake live data.

## 6. Project history and problems to avoid

The user has repeatedly tested changes and reported that some earlier attempts did not work or did not look right. They are frustrated by repeated cosmetic changes that do not fix actual behaviour.

Past feedback included:
- Galaxy / solar system was placed in a corner or was too small.
- Rotation was happening when the user wanted a static display.
- Zoom was too fast or jumped suddenly.
- Double-click zoom caused a sudden jump.
- Galaxy / Solar System visual was not natural enough.
- Controls and labels appeared over the display and disturbed the view.
- Menu alignment and size were wrong.
- Random-looking particles appeared and the user asked what they were.
- Earth did not look live / realistic enough.
- User wants all planets visible and wants to pause them to inspect.
- The user has asked to remove unnecessary galaxy guide lines / glowing markers while keeping the Solar System and the galaxy itself.
- Do not repeatedly claim a feature is fixed unless code has been inspected and the user has tested it.

## 7. Latest known implementation state (31 Dec 2026)

The project currently uses Three.js in `index.html`.

Known existing features from the current code:
- 3D galaxy made with a Three.js star point field.
- Solar System anchored inside the galaxy.
- Sun and eight planet meshes.
- Earth and Moon visual models.
- Planet labels and a details area.
- Settings / Control Center panel.
- Galaxy / Solar System / Earth / Focus actions.
- Planet selection.
- Pause / Play and Reset.
- Custom animated camera zoom.
- Mouse wheel zoom.
- Two-finger pinch zoom.
- Optional manual drag rotation.
- Optional 360-degree auto rotation and speed slider.
- Keyboard shortcuts: `+` / `=` zoom in, `-` / `_` zoom out, `G` Galaxy, `P` pause, Escape closes settings.
- NASA external live-data links.

Recent commits made during the latest conversation:
1. `969c9258afa7e9b3e5b0b23c3a74beae3ffe8c7f` — hide distant galaxy particles when viewing the Solar System.
2. `0b62dff9245f55e4459b8d528983f47e36219fb9` — improve smooth touch zoom, rotation and clear universe controls.
3. `ec7cc1380d5372ba30059cf70011064748196019` — keep universe details visible beside the control menu.

The latest content SHA recorded after the last commit was `16d08bc7c47a92be2067516372d353c9f5114c37`. Always fetch the latest `index.html` from GitHub before making another edit; do not assume this SHA remains current.

### Important caution about latest code
- A final CSS override was appended to keep the info card visible and keep the control dock hidden.
- The latest movement update added Settings buttons for Drag Rotate, Auto Orbit, Zoom In and Zoom Out, plus a Settings rotation-speed slider.
- It also changed the planetary orbit / spin / Moon movement multipliers to make movement more visible.
- Mobile one-finger drag rotation was added when Drag Rotate is enabled.
- These changes were committed, but the user has not yet confirmed that all interactions work correctly on their phone. Test the live page and fix actual problems rather than assuming success.
- Inspect the DOM/CSS carefully: the file has accumulated several CSS override blocks. Consolidate styles safely when practical, without changing the established visual direction.
- Confirm the Settings menu is usable and the information card is visible but not obstructive.
- Confirm mobile pinch zoom and one-finger drag rotation do not conflict.
- Confirm pause/play affects all planetary motion, including the Moon.
- Check JavaScript console/runtime issues and Three.js CDN loading if the page appears blank.

## 8. Safe GitHub editing workflow

Use the GitHub repository already connected to ChatGPT. Before every edit:
1. Fetch the latest `index.html` from `main`.
2. Inspect the relevant HTML, CSS and JavaScript before changing it.
3. Make a targeted change; avoid blind string replacements if the code structure has changed.
4. Update the file using the freshly fetched SHA.
5. Verify the commit succeeded.
6. Give the user the live GitHub Pages link.
7. Be clear about what is committed versus what has actually been tested.

Do not overwrite the whole project with a new starter template. Preserve existing features unless the user explicitly asks to remove them.

## 9. What the user asked most recently

The user's latest request was:

“Two finder zoom in zoom out aani rotation revolution sabai hunu paryo menu box banayaera universe ko detail chekei tyo nachekiney gari smooth aaunu paryo”

Meaning:
- Two-finger zoom in / zoom out.
- Rotation and planetary revolution should all work.
- Put all controls inside a menu box.
- Show universe details separately so the details do not cover the universe.
- Everything should feel smooth.

The last response reported that these changes were committed, but user testing is still needed.

## 10. Guidance for continuing with the user

- Do not ask the user to repeat the requirements already written here.
- Make direct, careful changes in the existing GitHub repository when asked to proceed.
- Prefer fixing interaction / layout quality over adding decorative features.
- Keep the main universe visible and uncluttered.
- Explain in simple romanized Nepali when responding to the user.
- After each successful update, share: https://pramodbohara5.github.io/Solar-system---visual-live/
- If something cannot be implemented as true live data, explain the limitation honestly and use verified data sources rather than simulated claims.
