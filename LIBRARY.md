# UI Design-System Library

12 design-system specs harvested from aura.build templates — our reference shelf for skinning the
Life-OS dashboard surfaces (**Home / Financial / Review / Work / System / Claude**). Each entry is a
"skin" you can lift wholesale or cherry-pick from.

_Source: 12 DESIGN.md extractions (colors, type, components, motion, deps). Compiled 2026-07-04._

---

## Summary matrix

| # | Template | Best-fit surface | Light/Dark | WebGL |
|---|----------|------------------|------------|:-----:|
| 1 | State Street Financial Services | Financial | Light | Yes (Three.js) |
| 2 | Sakura Enterprise SaaS | Review | Dark | No |
| 3 | UI Style Variant Generator | System / Claude | Dark shell | No |
| 4 | Velox Lending Platform | Financial (alt) | Dark | Yes (Unicorn) |
| 5 | Neural Core Interface | Claude | Dark | Yes (Three.js) |
| 6 | AI Telemetry Platform | System | Dark | Yes (Unicorn) |
| 7 | Strata AI Infrastructure | Work (alt) | Light+Dark | No (canvas) |
| 8 | Nexus Core — Autonomous | Claude (alt) | Dark | Yes (Three.js) |
| 9 | Nexora AI Workflow | Work | Dark | No |
| 10 | Nexus Idea Arcade | Home (alt) | Dark | No (Matter.js) |
| 11 | Apex Creative Growth Studio | Home | Dark | No (canvas) |
| 12 | Nebula SaaS Data Platform | Review / Financial (alt) | Dark | Yes (Three.js) |

## Top pick per surface

- **Home → Apex Creative Growth Studio.** Bento grid = life-cards mosaic; warm lime energy + premium feel makes a welcoming front door, not a cold tool.
- **Financial → State Street Financial Services.** The only warm, light, editorial finance-native skin — calm and trustworthy for a fresh-start money view. Serif authority, paper texture.
- **Review → Sakura Enterprise SaaS.** Literally a task-feed / approval-queue UI (active/completed states, activity timeline) — maps 1:1 to working the pending queue.
- **Work → Nexora AI Workflow Automation.** A workflow/automation command center with an analytics hub — the right shape for projects + throughput.
- **System → AI Telemetry Platform.** Monitoring/telemetry dashboard (throughput, threat radar, activity log, JetBrains-mono readouts) — a natural fit for the SYSTEM background-activity panel.
- **Claude → Neural Core Interface.** The immersive 3D neural core reads as "the AI brain"; HUD chrome + "Initialize" language suits the orchestrator console.

---

## 1. State Street Financial Services
**Vibe:** "Digital Vellum" — editorial, warm, intellectual; a prestige financial house rendered in cut-paper and 3D data.
- **Palette:** paper `#FDFCF8`, ink `#1C1917`, sepia `#78350F`, rust `#9A3412` (sparing accents), stone `#E7E5E4`, dark `#0C0A09` (footer).
- **Type:** Cormorant Garamond (serif headlines, tight 0.95 leading) + Inter (body) + JetBrains Mono (labels/dates). Three-typeface editorial hierarchy.
- **Signature moves:** Three.js particle icosahedron reacting to a "Flux" slider; 40px grid overlays; vellum-glass panels (12px blur, 85% opacity); crisp 2px radius; hover-reveal wireframe 3D assets.
- **Deps:** Tailwind CDN, Google Fonts, Lucide + Iconify, **Three.js r128** (real WebGL). Self-contained except fonts/CDNs.
- **Best fit:** **Financial (light).** The rare warm editorial skin — reads as trust and heritage, not a trading terminal. Ideal for a calm net-worth / accounts view.

## 2. Sakura Enterprise SaaS
**Vibe:** "Deep Space" productivity intelligence — dark, neon-blue, task-centric command surface.
- **Palette:** bg `#050505`, surface `#0a0a0a`/`#121212`, primary blue `#2563eb`, indigo `#6366f1`, cyan `#06b6d4`; status green `#4ade80` / amber `#f59e0b`.
- **Type:** Oswald (condensed architectural headlines) + Inter (all UI). Mono for timestamps/percentages.
- **Signature moves:** "Electric Card" with inner blue glow + gradient border; task feed with active/completed states; activity timeline w/ color-coded nodes; SVG feature animations (orbits, ripples, scanning sweep); `animate-ping` live dots; big 32px radii.
- **Deps:** Tailwind CDN, Lucide, Oswald/Inter fonts, UnicornStudio JS, **Unsplash avatars + Midjourney logo (need re-hosting)**. No true WebGL.
- **Best fit:** **Review (dark).** Task-feed + approval states + activity log map directly onto working the historian's pending queue.

## 3. UI Style Variant Generator
**Vibe:** Precision tool shell — deep-dark sidebar/toolbar framing a bright work canvas.
- **Palette:** neutral-950 `#0a0a0a` shell, neutral-900 `#171717` surface, neutral-800 `#262626` borders, white `#ffffff` canvas, blue `#3b82f6` (selection only).
- **Type:** Space Grotesk (headings/wordmark) + Inter (UI) + Geist/Space Mono (technical labels, prompt preview).
- **Signature moves:** fixed 288px sidebar w/ categorized nav + numeric badges; 56px toolbar breadcrumbs; backdrop-blur-xl glass; shadow-2xl "prototype" canvas lifted off dark bg; active-item 0.5px indicator bar.
- **Deps:** Tailwind CDN, Iconify, huge Google Fonts bundle. Fully self-contained (no images). Lightweight, no WebGL.
- **Best fit:** **System / Claude (dark shell).** Its app-shell (sidebar + canvas + prompt popover) is the natural chrome for a config/console surface where content is the payload.

## 4. Velox — Intelligent Lending Platform
**Vibe:** "Cyber-Financial" — dark violet-charcoal, neon gradients, data-rich fintech dashboard.
- **Palette:** dark `#08060E`, card `#13102A`, primary violet `#8B6CF6` → magenta `#D946EF` gradient; emerald `#10B981`, amber `#F59E0B`, rose `#F43F5E`; text `#F4F0FA`/gray `#A89EC4`.
- **Type:** Inter only — ultra-light (weight 100) large headings, weight 200 body, uppercase tracked labels, Fira Code/SF Mono for API snippets.
- **Signature moves:** fixed **Unicorn Studio "Azure Wave" WebGL bg** (55%); gradient-border mask technique; cursor-following flashlight glow; bento 12-col mosaic; conic-gradient CTA rotation; heavy backdrop-blur glass.
- **Deps:** Tailwind CDN, Font Awesome, **Unicorn Studio embed (external host)**, Unsplash images, inline-SVG noise. WebGL via external embed.
- **Best fit:** **Financial (dark, alt).** If Alvaro wants a data-heavy dark money cockpit instead of State Street's paper calm — lending metrics, approval rates, sparklines.

## 5. Neural Core Interface
**Vibe:** Cyber-industrial HUD — a living 3D particle core you can detonate; scientific, kinetic.
- **Palette:** bg `#030305`, primary cyan `#22d3ee`, secondary magenta `#ff00aa`, wireframe `#0f172a`, neutral `#a3a3a3`, alert red `#f87171`.
- **Type:** Space Grotesk throughout (500/600 headlines w/ white→neutral gradient, 300/400 body) + monospace HUD readouts w/ 0.2em tracking.
- **Signature moves:** **Three.js icosahedron core** (breathing wireframe shell + 200 ambient particles) that disintegrates into 5,000 particles on click; GSAP elastic entrance; mouse-velocity glitch/chromatic-aberration on text; Bloom post-processing; fixed-viewport HUD (no scroll).
- **Deps:** Tailwind CDN, Iconify, **GSAP**, **Three.js 0.160 modules** (real WebGL). Motion-heavy — needs `prefers-reduced-motion` guard. Self-contained.
- **Best fit:** **Claude (dark).** The neural core = the AI brain; "Initialize" CTA + HUD chrome make the orchestrator/agent console feel alive and central.

## 6. AI Telemetry Platform
**Vibe:** "Dark System" — data-rich monitoring console; emerald/cyan telemetry over charcoal.
- **Palette:** base `#0A0A0A`, surface `#171717`, emerald-500 `#10B981` (primary data), cyan-400 `#22D3EE` (secondary); amber/orange warnings; text neutral-50/neutral-400.
- **Type:** Geist (geometric headlines) + Inter (body) + **JetBrains Mono** (all telemetry readouts, logs, status). Tabular-nums for stable data.
- **Signature moves:** multi-line SVG telemetry chart w/ `animateMotion` data-packet circles; segmented threat-radar donut; activity log modules; CMD+K command bar w/ window dots; SVG noise texture; emerald glows; Intersection-Observer scroll reveals.
- **Deps:** Tailwind CDN, Iconify, Google Fonts, **Unicorn Studio embed** (background, optional). Mostly self-contained; WebGL bg is decorative.
- **Best fit:** **System (dark).** Purpose-built monitoring language — throughput, health nodes, activity log — for the SYSTEM background-activity panel.

## 7. Strata Landing Page (AI Infrastructure)
**Vibe:** "Infrastructure-as-code" — cinematic, high-contrast, alternating light/dark; global-topology authority.
- **Palette:** cream `#F5F5F2` (light sections) + charcoal `#10141B` (dark sections); functional blue `#4DA3FF` (only accent); text `#0A0A0A`/`#5F6672`, dark-muted white/55.
- **Type:** **Bebas Neue** (all-caps compressed 0.9 leading display) + Inter (body) + uppercase tracked mono-style labels.
- **Signature moves:** alternating light/dark sectional rhythm; SVG topology map w/ animated dash flow lines + `animate-ping` datacenter nodes; **canvas 3D-dot globe** (requestAnimationFrame); GSAP ScrollTrigger; grid-pattern backgrounds; big 28px radii.
- **Deps:** Tailwind CDN, Iconify, GSAP + ScrollTrigger, Google Fonts, **background video (external CDN, token-signed → will expire)**. Canvas globe, no WebGL lib.
- **Best fit:** **Work (light+dark, alt).** The strong Bebas display + section rhythm suits a projects/portfolio overview; the light/dark alternation gives range. (Kill the token'd video.)

## 8. Nexus Core — Autonomous Systems
**Vibe:** "Hard Tech" — terminal-grade dark, mono labels, cyan glow; rigid modular chassis.
- **Palette:** bg `#050505`, surface `#0a0a0a`/`#080808`, cyan `#00e5ff` (single accent), white text w/ 50%/30% opacity tiers, white/10 borders.
- **Type:** Bricolage Grotesque (light 300 compressed display) + Inter (300 body) + **JetBrains Mono** (nav, labels, tags — uppercase, tracking-widest).
- **Signature moves:** `max-w-7xl` chassis w/ 20px radius + shadow-2xl floating over cyan floor-glow; `divide-x`/`divide-y` schematic gridding; **Three.js isometric "Logic Core"** w/ rotating rings + floating nodes; sharp 4px interior radii; emissive 3s pulse.
- **Deps:** Tailwind CDN, Iconify, Google Fonts, **Three.js r128** (real WebGL). Self-contained.
- **Best fit:** **Claude (dark, alt).** "Initialize your network" console + logic-core visualization is an alternate orchestrator skin if Neural Core is too motion-heavy.

## 9. Nexora AI Workflow Automation
**Vibe:** Command-center automation — deep navy, cyan glow, dense analytics dashboard.
- **Palette:** bg `#05070d`/`#030610`, surface `#07101c`, cyan `#22d3ee`, blue `#3b82f6`, violet `#a855f7`; text white / white-45; cyan glow borders.
- **Type:** Inter only — extreme weight variance (300 nav → 700 headings), tight -0.03em heading tracking, wide 0.14–0.24em uppercase labels.
- **Signature moves:** dashboard command center (blurred sidebar w/ cyan active bars, 4-col metric grid: Workflow Runs / Tasks / Time Saved / Cost); animated engagement line chart w/ clip-path draw loop; conic-gradient donut w/ CSS `@property`; glow buttons; staggered row-reveal.
- **Deps:** Tailwind CDN, Lucide, Inter font, **Supabase-hosted avatar (re-host)**. CSS/SVG motion, no WebGL.
- **Best fit:** **Work (dark).** Workflow-runs + tasks + time-saved analytics is the exact vocabulary of a projects/throughput surface.

## 10. Nexus Idea Arcade
**Vibe:** "Glass-Arcade" — retro-futuristic 80s CRT meets cosmic; neon, pixel, playful.
- **Palette:** bg `#02030A`/`#08051A`, surfaces `#100A24`/`#171032`; neons cyan `#35DDF2`, pink `#F45BA8`, gold `#E8B85D`, blue `#5E8CFF`, purple `#A477FF`; warm white `#F8F3FF`.
- **Type:** **VT323** (arcade display) + Space Grotesk (interface headlines) + Space Mono (body/UI). Terminal/hacker aesthetic.
- **Signature moves:** CRT scanline overlay + radial vignette; **zero radius, clip-path notched corners**; Matter.js physics hero; pulsing cores w/ orbital rings; 8px pixel particles; blinking cursor terminal; neon-fill button hovers.
- **Deps:** Tailwind CDN, Iconify, GSAP + ScrollTrigger, **Matter.js** (physics, not WebGL), Google Fonts. Self-contained.
- **Best fit:** **Home (dark, alt).** If Alvaro wants personality/play over polish — a fun gamified front door. Loud; use selectively.

## 11. Apex Creative Growth Studio
**Vibe:** Premium creative studio — deep black + neon lime, bento grid, kinetic scroll; authoritative and tech-forward.
- **Palette:** bg `#080808`, panels `#0e0e0e`/`#141414`, text `#f4f4f0`, **lime `#c8f23e`** (single accent) + soft/deep lime variants, muted `#9a9a93`, cream `#e9ebd9` (inverted pricing panel).
- **Type:** **Syncopate** (extended uppercase display) + Inter (body) + Space Grotesk (numbers/stats/bento headings).
- **Signature moves:** dense **bento-box grid** (10/6-col spans); kinetic sticky word-by-word manifesto reveal; custom two-part lime cursor (dot + expanding ring); JS 3D tilt on bento cards; scroll-progress lime bar; 28px radii; canvas bubbles + blurred blobs.
- **Deps:** Tailwind CDN, Google Fonts only. **Fully self-contained** (canvas, no external images/WebGL). Clean.
- **Best fit:** **Home (dark).** Bento = life-cards mosaic; lime energy + premium motion makes a warm, personal, non-clinical front door. Self-contained = easy to host.

## 12. Nebula SaaS Data Platform
**Vibe:** Premium dark data platform — periwinkle/violet accents, kinetic type, animated data viz.
- **Palette:** bg `#090a0c`, panels `#0f1217`/`#131720`, accents periwinkle `#6b7cff` + violet `#8e7bff` (brand gradient) + cyan `#4fd1e0` (success); text `#f4f5f7`, muted/faint grays; white 5–8% lines.
- **Type:** Inter only — tight -0.03em bold headings; kinetic display type up to 184px w/ stroke+fill; 1.6 body line-height.
- **Signature moves:** **Three.js canvas bg** + grid mask + corner atmospheric glows; interactive before/after compare slider (clip-path handle); numbered workflow module cards (Connect/Model/Observe/Detect/Act); X-ray scroll timeline; KPI widgets w/ delta colors; SVG stroke-dashoffset chart draws.
- **Deps:** Tailwind CDN, Inter font. **Self-contained** (Three.js bg optional w/ no-js fallback). Clean.
- **Best fit:** **Review / Financial (dark, alt).** Its KPI widgets, compare slider, and data-stage cards suit a review/analytics surface or a dark data-first money view.

---

### Notes for skinning
- **Self-contained winners** (easiest to host, no external image/embed dependencies): **Apex (11)**, **Nebula (12)**, **UI Style Variant Generator (3)**. Prefer these when the artifact CSP or offline-host matters.
- **Re-host required:** Sakura (Unsplash/Midjourney), Velox (Unsplash + Unicorn embed), Nexora (Supabase avatar), Strata (token-signed video — will expire), AI Telemetry / Velox (Unicorn Studio external embeds).
- **Real WebGL (Three.js/heavy GPU):** State Street (1), Neural Core (5), Nexus Core (8), Nebula (12 optional). Guard all with `prefers-reduced-motion`.
- **Mono for data:** JetBrains Mono recurs across the technical skins (State Street, AI Telemetry, Nexus Core) — a safe house mono for readouts.
- **Single-accent discipline** is the common thread of the strongest skins (Apex lime, Nexus cyan, Strata blue). Pick one accent per surface.
