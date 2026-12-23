### Game UI

Menus, HUDs and options screens are **documents** (`Assets/UI/<Name>.tui`, JSON) of widgets: `panel` (containers, layout
`row` / `column` / `grid`, `clip`, `modal`), `text` (`@key` texts are localised), `image` (radial / linear `fill` for cooldowns),
`button`, `toggle`, `slider`, `progress` (health / stamina with a trailing "damage" bar, colour by value, segments), `input`,
`dropdown`, `list` (only visible rows drawn), `spacer`, `scroll` (a scrolling area: wheel, the focused child kept in view, a bar),
`tabs` (pages behind a tab strip: each child one page), `render_view` (a live camera picture: minimap, rear mirror, portrait; `camera`,
`resolution`, `rate` = every N frames), `world` (follows an entity in 3D: nameplates, prompts, waypoints; `target` or `$owner`,
`world_offset`, `clamp_to_screen`, `fade_distance`). Text with `rich: true` takes `<b>..</b>`, `<c=#rrggbb>..</c>`,
`<img=Assets/UI/coin.png>` (an inline icon). Every widget has a Unity-style rect (`anchor` min / max 0..1 of the
parent, `pivot`, `offset`, `size` in px at the document's `reference_size`), `visible`, `enabled`, `alpha`, colours,
border, rounding, padding, and a 2D transform around its pivot that turns its children too and never re-lays anything out:
`rotation` (degrees), `scale`, `scale_xy`, `skew`, `translate` (px; works inside row / column / grid panels). The hit test
follows the transform. Text has `reveal` (0..1 of the characters: typewriter) and counters (`{n}` in the text shows `number`
with `decimals` and a `thousands` separator); images play sprite-sheet flipbooks (`frames` [columns, rows], `frame` or `fps`,
`frame_count`, `frame_loop`); `transition` / `transition_ease` shape how hover / press looks blend. `ui_widget_types` lists
every property with its default and range. A document scales to the view
by `scale_mode` (`scale_with_height` default) and the player's UI scale (`UI::SetScale`, accessibility).

- **Show it**: a UI Canvas component on any entity (`update_entity ui_canvas={document: "Assets/UI/Hud.tui", order}`) or a
  script (`UI::Show("Pause")`). Canvases draw in `order`; the top document under the mouse takes input.
- **Input**: mouse; keyboard / gamepad focus with spatial navigation (arrows / d-pad move, Enter / A submit, Escape / B =
  `UI::Cancelled()`), sliders and dropdowns step with left / right. Typing goes to the focused `input`.
- **Scripts** poll events and change any property: `if (UI::Clicked("Pause/Resume")) ...`, `UI::SetValue("Hud/Health", hp)`,
  `UI::Changed("Options/Volume")` + `UI::Value(...)`, `UI::SetText`, `UI::Play("Hud", "damage")` (a document animation, see
  Motion), `UI::SetLanguage("de")`, `UI::IsPointerOverUI()` (don't shoot through menus).
- **Looks** (any widget, also per theme state): `rounding_corners` (a radius per corner), `gradient` linear / radial / conic over
  `gradient_colors` (2..16, `gradient_stops`, `gradient_angle` CSS-style, `gradient_center`, `gradient_scale`; `gradient_offset` +
  `gradient_repeat` for a moving sheen), `box_shadow_color` / `_offset` / `_blur` / `_spread` (soft, CSS-like), `glow_color` /
  `glow_size` (light round the shape: put it on a theme's focused / hovered state to show the selection), `inner_glow_color` /
  `inner_glow_size`, `background_image` with `background_slice` (9-slice: the border keeps its size), images with `slice`. Text in any
  widget: `font` (a ttf / otf in the project, glyphs it lacks come from the engine font; shipped in the build), `text_outline` +
  colour, `text_shadow_color` / `_offset` / `_blur`, `text_gradient` (colours top to bottom by default). Gradients and colours
  animate like any property. Shapes are meshes on the CPU: a blurred text shadow or a thick outline draws the text many times, so keep
  them for titles and HUD numbers.
- **Effects** (drawn by the UI renderer's shader): `blend` normal / add (glows, light beams) / multiply (darken by the colour) /
  screen (lighten), for the widget and its children. Frosted glass: `backdrop_blur` (px) blurs the game view behind the widget's shape,
  with `backdrop_tint` (alpha: how much shows) and `backdrop_saturation`; it blurs the 3D view only, not UI drawn under it, and is
  made only while some widget uses it. A `clip` panel or a scroll view that is rounded or turned cuts its children to its exact shape
  (two such clips deep; deeper ones cut to their box). On HDR displays `multiply` and `screen` mix with the UI under them, not the 3D view.
- **Motion** (MCP `ui_set_animation`): an animation is a timeline of keyframed tracks, `[tracks]` or `{tracks, loop: none |
  repeat | ping_pong, repeat, speed, duration, markers: [{t, name}]}`. A track animates one property (`key`) of a `widget`, of
  `widgets` [names], or of a widget's `children: true` with `stagger` seconds between them (negative: last first). Either
  `keys: [{t, v, ease}]` (seconds; a key without `v` uses the value when it starts; `ease` is the curve into that key) or a tween
  `from` (default: current) / `to` / `dur`; plus `delay`, `loop`, `repeat`, `relative` (values added to the value before),
  `fill` (`forwards` keeps the end value, `none` goes back). Numbers, colours and vectors blend; text and flags switch at a key.
  Easing: `linear`, `hold`, `in_` / `out_` / `in_out_` + `quad cubic quart quint sine expo circ back elastic bounce`,
  `out_back(2.5)` (overshoot), `steps(n)`, `cubic_bezier(x1, y1, x2, y2)`, CSS `ease` / `ease_in` / `ease_out` / `ease_in_out`,
  `spring` or `spring(stiffness, damping, mass)` (shaped so it settles at the key). Animated properties win over the theme;
  animating transforms, alpha or colours never re-lays the document out. Animations named `show` / `hide` play by themselves when a
  document is shown / hidden (a hidden document stays on screen until `hide` ends). Scripts: `UI::Play`, `UI::Stop(doc, anim,
  restore)`, `Pause`, `Resume`, `Seek(doc, anim, s)`, `SetSpeed` (negative: backwards), `IsPlaying`, `AnimationTime`,
  `Finished(doc, anim)` and `Marker(doc, name)` (this update). Claude checks motion with `ui_frames` (a contact sheet of moments)
  and drives it live with `ui_play`.
- **Themes**: `Assets/UI/<name>.tuitheme` = `{class: {normal | hovered | pressed | focused | selected | disabled: {property: value}}}`;
  a document names it (`"theme": "Assets/UI/Main.tuitheme"`, MCP `ui_set_theme document=`), a widget picks a class with `style`;
  states blend smoothly with hover / press; the widget's own properties win. One theme restyles every menu at once.
- **Nameplates**: a document with a `world` widget targeting `$owner`, copied per entity: `UI::Instance("Nameplate", enemy)` returns
  "Nameplate#12" (address `"Nameplate#12/Name"`); it follows the entity, fades with distance and goes away with it.
- **Modal panels** (`modal: true`) take all input while visible: scripts' `Input::` keys and mouse read idle (Escape still passes,
  `UI::Cancelled()` closes menus). `UI::Focus("Pause/Resume")` puts the gamepad focus on a widget (a menu opening). Focused
  `input` widgets place the system IME (Chinese / Japanese / Korean composition) at their caret.
- **GPU**: the UI renders on the game's GPU in the same frame; the project's `gpu_preference` (MCP `lighting gpu_preference=`:
  `high_performance` default, `minimum_power` for battery, `any`) picks that GPU for the editor and game builds at start.
- **Testing UI with Claude**: `ui_preview` (a document at any size / UI scale / focus / hover / values, nothing saved),
  `ui_frames` (an animation at several moments, one contact sheet), `ui_play` (play / stop / pause / seek / speed on screen now),
  `ui_simulate` (click, navigate, type, submit, cancel: events reach scripts in Play).
- **Localisation**: `Assets/Localization/<lang>.json` ({key: text}, MCP `ui_set_localization`); missing keys show the key.
- **Rendering and cost**: drawn after the 3D frame at the output resolution (after DLSS / TAA upscaling: text stays sharp
  at any render scale) on the game's GPU in the same frame (no cross-GPU copies); every canvas goes into one batched draw
  list (one draw call per texture / clip run); layout is retained (rebuilt only when a property, the view size or a tween
  changes); off-screen widgets and invisible subtrees are culled; `list` draws only its visible rows. `ui_stats` reports
  widgets, drawn, layouts rebuilt, vertices, draw commands and CPU ms. Game builds pack documents, themes, string tables and
  the images documents use. Screenshots of `view=game` include the UI (`ui=false`: without).
- Design notes: `docs/specs/Game UI - Design.md`. Not done: a runtime image atlas and cached static layers (each image is its own
  draw-call run; a whole HUD costs ~0.06 ms of CPU, so neither pays yet).
