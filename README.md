# Yukun Wang — research portfolio

Bilingual personal research homepage in a light, Apple-style design: ivory background, white cards, a single blue accent, pill buttons, serif headings and system sans-serif body text. The page opens with a photo cover (`assets/cover.jpg`, phones get `assets/cover-mobile.jpg`) followed by a plain serif title, the introduction and the portrait. Sections run News and Education, Paper (AHEADance), then Internships. Published at [lbtwyk.github.io](https://lbtwyk.github.io/) using GitHub Pages from the root of `main`.

Static HTML, CSS, and JavaScript; no build step. Chinese is the default. The language control saves the visitor's choice; `?lang=zh` and `?lang=en` provide direct links.

## Local preview

Run `python3 -m http.server 8000` from this repository and open `http://localhost:8000`.

## Media

Four simulation films, each 144 frames / 4.8 seconds at 30 fps, H.264, no audio. Videos loop when visible, preserve a visitor's pause, and do not autoplay when reduced motion is requested.

`scripts/video-sources.json` records original evidence references, categories, source cut ranges, timing segments, and final-frame holds. Regenerate from the original workspace using a Python environment with PyAV and Pillow:

```sh
python scripts/prepare_videos.py /path/to/original/workspace
```

The original recordings are unchanged. Recovery belongs to the demonstration collection pipeline; upper/lower model execution clips come from separate September evaluations. Full-batch results remain in the original technical report.

The technical report dated September 23, 2026 takes precedence over older resume stage scores for the UBTECH project. Education and research experience follow the latest resume. No private report, model, dataset, or resume PDF is published here.

AHEADance (Research section) shows the project's YouTube video and `assets/videos/aheadance-real-song-switch.mp4`: a real Unitree G1 switching and stopping songs through a microphone, re-encoded for the web (960×716, H.264 CRF 25, mono AAC 96 kb/s, 80 s, about 14 MB) from the 136 MB original. The older simulation clip `foredance-song-switch.mp4` is no longer shown.

## Collection and inference

Collection is the fully automated planner/collector: cross-shelf demonstration generation and shelf-edge collision recovery. The recovery film uses the accepted r04d lower-insertion collision trajectory, preserving contact, retreat, replanning, and final release.

Inference is the learned policy making action decisions from observations and a task instruction. The upper and lower films end after release and visible hand withdrawal, before unrelated post-task motion. The upper clip uses successful seed 2026080604 from the latest September 23 upper evaluation, selected for visually balanced left/right movement; it still has pitch during lifting. Source cut endpoints are 8.0 seconds and 49.6 seconds; originals are retained. A short final-frame hold makes the completed placement visible without retaining the subsequent motion. Public labels describe capabilities, not export timing or dataset counts.

## Resume demo sections (2026-10-14)

- `?lang=zh#tsinghua`: two real-robot excerpts from user-supplied `rl-co-introduction.mp4`: 98.000–123.296296 s and 123.296296–143.111111 s. Original task/comparison/speed labels retained; narration removed for standalone playback. H.264 MP4 with fast-start metadata.
- `?lang=zh#ubtech`: existing four simulation demonstrations, unchanged.
- `?lang=zh#foredance`: clearly labelled video placeholder, ready for the user's upcoming demo.
- Checked six videos load in Chrome and mobile layout has no horizontal overflow.

## Copy refresh (2026-10-14)

Bilingual profile, ForeDance, internship introductions, demo captions, keywords, and search/share descriptions align with the current CV. Focus: multimodal motion generation, whole-body control, VLA, and sim-to-real learning. Text/keyframe conditioning remains explicitly planned. Video assets and anchors are unchanged. English and Chinese layouts checked at 1050 px and 390 px without horizontal overflow.

## ForeDance song-switch demo (2026-10-14)

Replaced the ForeDance placeholder with the user-supplied `train_switch_slow_a_seed1234.mp4`: full 60 seconds, 1920×1080, original H.264 video and AAC audio retained without re-encoding. Fast-start container and a poster added. User-initiated playback preserves audio; this video is excluded from viewport autoplay. Existing internship videos are unchanged. Local Chrome playback and 390 px mobile layout verified.

2026-10-15: Replaced the ForeDance clip with user-supplied `foredance-diff展示.mp4`, showing generated reference and SONIC execution side by side. Retained the full 60 seconds and original video/audio streams; refreshed poster and media cache versions.

## aheadance update (2026-10-26)

Public project name is `aheadance`. Chinese and English copy follows the approved CV, with concise streaming generation and whole-body control descriptions, 90.6 ms generation per 0.53 s motion and user-confirmed ~0.8 s real-robot end-to-end latency. Text/keyframe conditioning remains planned. The existing demo is labelled simulation; all media and analytics are retained. `#aheadance` is the current anchor and `#foredance` remains compatible with existing CV links.

## Academic structure (2026-10-29)

Keeps the original pixel-art banner, gold-and-cream palette and demo cards. Adds a News section and an Education section, renames Projects to Research, and rewrites the About, AHEADance and UBTECH introductions as short research questions rather than CV bullets. Degree shown as integrated master's (MEng) / 本硕连读. AHEADance copy does not add the manuscript title or component names (paper under double-anonymous review). All videos, analytics and anchors (`#aheadance`, `#foredance`, `#ubtech`, `#tsinghua`, demo ids) are retained. English and Chinese checked at 1280 px and 390 px with no horizontal overflow; all seven videos load.

## Wide layout (2026-10-29)

Same palette, pixel banner and demo cards, rearranged to cut scrolling: a two-column header (identity and education beside about and news), AHEADance with its video beside the text, and each internship with text on the left and its demos on the right (UBTECH 2×2, Tsinghua side by side). Below 900 px everything stacks in reading order (identity, about, news, education; project text before its video). Checked at 1440, 1024, 820 and 390 px in both languages: no horizontal overflow, all anchors present, all seven videos load.

## Portrait and institution marks (2026-10-29)

- `assets/portrait.jpg` sits beside Education in the hero (moves right under the nameplate on phones), framed with the slate border and pixel offset shadow.
- `assets/logos/` holds the UCL, UBTECH, Tsinghua and ZGCA marks plus the UTars robot picture, cropped from the resume's source files (see `assets/logos/SOURCES.md`). Marks sit on cream chips so dark or purple artwork stays readable on the dark page; photos and marks opt out of the global pixelated image scaling.

## Chinese banner (2026-10-29)

`assets/banner-zh.png` is the Chinese nameplate (王宇堃 · UCL Robotics & AI 本硕连读 · 机器人学习 / 具身智能) on the same frame, dot grid and robot. It is drawn by `make_banner_zh()` in `scripts/generate_assets.py` with macOS's built-in 16 px bitmap font (`NISC18030.ttf`, no antialiasing) so the glyphs stay true pixels; the page shows it in place of `banner.png` when Chinese is selected.

## Alternative light design (2026-11-06)

`/explore/?lang=zh` is an independent, Apple-inspired light design for review; the pixel homepage remains unchanged. The final direction is a professional academic page with restrained type sizes, fine dividers, subtle rounded panels, and the full original Chinese/English section text and seven videos. No promotional slogans or oversized headings. `/compare/` embeds both versions with links to their full pages. Both preview pages request no indexing. The alternate language choice uses separate storage and videos play on request, with one playing at a time. Existing media assets are shared rather than duplicated.

## Main-site typography (2026-11-06)

Kept the pixel design as the main site. After comparing three font previews, the user selected C: Georgia for Latin text, Songti SC for Chinese on macOS, SimSun fallback, then generic serif. The selected preview’s regular body weight, font smoothing and heading weights are applied. Banner images, content, colors and layout are unchanged. The light alternative remains separate.

## Photo cover replaces the pixel nameplate (2026-11-20)

- The hero now opens with `assets/cover.jpg` (2292×510, shown at about 2× density on a 1120 px page): the same collage as the LinkedIn banner, rebuilt with sharper sources. Left to right: Franka grasping grapes (a frame at 15 s of the user's 1080p phone video `IMG_1664.MOV`), the Franka bowl task (`assets/collage-franka.jpg` with the "8 x" speed badge cropped out), four Unitree G1 dance styles (frames at 172 s and 205 s of the AHEADance YouTube video), and UTars (`assets/collage-utars.jpg`).
- Phones (≤600 px) load `assets/cover-mobile.jpg` (1296×600, five tiles) so every robot stays visible instead of a centre crop.
- The title is ordinary text below the cover (王宇堃 / Yukun Wang, plus one subtitle line). The pixel nameplates are no longer shown, and the four-tile gallery under the introduction was removed because the cover now carries those images. `og:image` points to the cover.
- Checked at 1280, 768 and 375 px in both languages: no horizontal overflow, and the right cover file loads at each width.


## Shorter page (2026-11-20)

- Page height in Chinese: desktop 4248 → 3376 px, phone 7355 → 4902 px.
- News is one card with six one-line items in two columns on desktop (newest research on the left: now HOI, AHEADance on arXiv / T-RL, AHEADance on the real G1; career on the right: UBTECH, Tsinghua, UCL start), one column below 900 px. The separate Education card was dropped because the introduction and the UCL item already cover it. `#education` stays as an empty anchor so old links still land near the top.
- The AHEADance points, the UBTECH text (one question plus three bullets) and the Tsinghua text (one paragraph) are shorter. Each video keeps its title; the description under it was removed.
- Tsinghua now sits text-left, videos-right like UBTECH. On phones every video row is a sideways swipe instead of a vertical stack.
- Checked at 1280, 768 and 375 px in both languages: no horizontal overflow, all seven videos and the YouTube embed present, and all old section anchors (`#aheadance`, `#ubtech`, `#tsinghua`, `#planning`, `#recovery`, `#upper`, `#lower`, `#foredance`, `#demos`, `#education`) still exist.

## RSS 2027 submission card (2026-12-05)

The Papers section adds a second card (`#rss2027`) after AHEADance: RSS 2027 stage-1 submission *From Language to Contact: Object-Centric Generation and Execution for Humanoid Loco-Manipulation*, authors in OpenReview order with Tianhu Peng and Yukun Wang marked as co-first authors (user's decision, 2026-12-05). Copy (rewritten the same day in an ambitious tone at the user's request) gives the vision, the pipeline and one preliminary result (two-network pipeline, closed-loop simulation, same VLM requirements: 56.7% object-space vs 36.9% body-space joint success, i.e. task completed in the requested manner); no paper link while under review. The News entry for HOI now announces the submission.

Two side-by-side comparison clips (`hoi6-hand-push`, `hoi6-platform`) mirror the interview deck: the project's own representative videos of the final stage-1 models (`runs/EXP-20261202-plan-space/eval/videos/render.py`, picks 02 `wm__box_093_pushbox-in_d_r0` (task: push with the palms; the direct arm pushes with its thigh) and 07 `a1__carry_box_20-25-30_293_5811952_000`; each is the start closest to its outcome class's median, sampling seed 0, VLM-read spec). Columns: object-first (arm T), direct body planning (arm TD), expert reference replay. Re-rendered with English on-screen text only (translated copies of the render scripts; same runs, strides and picks; the research repository is untouched), then scaled to 1350 px wide (H.264 CRF 26, no audio). Clip 02 plays at 1×, clip 07 at 2× (the direct arm fails). Clip 02 replaced pick 03 (a foot-flick task) at the user's request the same evening. These replace the earlier three-clip triplet (carry / hand push / foot push on one start). Copy marks the paper as an RSS stage-1 submission, labels the pipeline as the preliminary architecture, and states directly that the object planner is embodiment-agnostic (user's call, 2026-12-05; cross-robot transfer is not yet tested, so keep that for Q&A).

## HOI result update (2026-12-07)

At the user's request the RSS card now reports the latest post-submission result: 70.5% task completed as asked on the 534 held-out test starts (object planner with no body input and only the current camera frame), against 43.2% for the best direct whole-body planner on the same starts and judge. The submission's 56.7% vs 36.9% used an older judge and is not comparable; under the current judge the submitted version scores 66.7% vs 43.2%. The Vision and Architecture points now say the object planner reads no robot body state. The demo note says the clips show the submitted stage-1 model.
