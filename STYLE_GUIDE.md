# Plus 1 Group Tools — Style Guide ("Aurora")

This guide is for anyone (including Claude) adding or changing a page on this site.
Follow it so every tool looks and behaves the same.

## 1. How the site is built

- **One file:** the whole site is `index.html`, hosted as a static GitHub Pages site. There's no build step, server or framework.
- **Libraries:** only two, loaded from jsDelivr: Chart.js 4.4.6 for charts and ExcelJS 4.4.0 for Excel exports. Don't add others unless they're essential.
- **Fonts:** Geist (body and headings) and Geist Mono (badges and small codes), from Google Fonts.
- **One page per tool:** each tool is a `<div id="tool-…" role="tabpanel">` with its own `<script>` block, wrapped in an IIFE so names don't clash.
- **Shared helpers:** the first script defines these globals, and every tool can use them:
  - `formatWithCommas(x)` and `attachCommaFormat(input)` add live thousands separators to dollar inputs.
  - `parseMoneyInput(str)` turns a formatted input back into a number.
- **Styling:** all CSS lives in the single `<style>` block. The theme tokens and shared components come first, followed by a section per tool (`.cc-*`, `.wc-*`, `.bg-*`).

## 2. Design tokens (in `:root`)

Always use the variables, never raw hex, so a future colour change happens in one place.

| Token | Value | Use for |
|---|---|---|
| `--brand` | #F58921 | Primary buttons, bars, active marks, fills |
| `--brand-dark` | #D97516 | Hover on orange |
| `--brand-text` | #B45309 | **Orange text** on light backgrounds (passes AA contrast) |
| `--brand-light` | #FFB36B | Orange text and values **on dark (ink) cards** |
| `--brand-tint` | #FFF1DE | Badges, readouts, highlighted rows |
| `--brand-soft` | #FFF8F0 | Faint highlight, hover |
| `--ink` | #17120D | Text, and the dark accent card |
| `--ink-2` | #3A2E24 | Secondary headings |
| `--muted` | #6B5847 | Labels and hints (readable on white and glass) |
| `--muted-2` | #9A8573 | Placeholders and decoration only, never for text people need to read |
| `--line` / `--line-soft` | #EADBCB / #F3EAE0 | Input borders / table rules |
| `--canvas` | #FFF8F1 | Page background (the aurora sits on top) |
| `--glass` / `--glass-border` | white at 84% / 95% | Every card and panel |
| `--track` | #F6EEE6 | Track behind segmented controls and sliders |
| `--pos` / `--neg` | #15803D / #B91C1C | Good / bad numbers (always paired with a sign or word) |
| `--radius-md` / `-lg` / `-xl` / `-pill` | 14 / 28 / 40 / 999 px | Inputs / cards / hero / pills |
| `--shadow-md`, `-ink`, `-brand` | | Card / dark card / orange button |

**Never** use plain `--brand` (#F58921) for small text on white: it fails contrast. Use `--brand-text`.

## 3. Page anatomy

Every tool page follows this skeleton:

```html
<div id="tool-mytool" role="tabpanel" aria-labelledby="tabMytool" hidden>
  <div class="page-head reveal">
    <div class="page-head-text">
      <h1 class="page-title">My Tool Name</h1>
      <p class="page-sub">One sentence on what it does.</p>
    </div>
    <!-- optional: a .bg-seg period switch or similar control, right-aligned -->
  </div>

  <main class="page">
    <aside class="reveal reveal-1">          <!-- 380px inputs column -->
      <div class="panel"> … </div>
    </aside>
    <section class="reveal reveal-2">        <!-- results column -->
      <div class="kpi-row"> … </div>
      <div class="panel"> … </div>
    </section>
  </main>
</div>
```

- **Page head:** the title (the tool's full name) and a one-sentence subtitle, with no pill/badge above the title. The client found it redundant, since it repeated the title.
- **Grid:** `.page` is 380px for inputs plus 1fr for results, and stacks into one column under 980px. Put results-heavy content in the right column.
- **Shrinkable columns:** a tool with its own grid class must also get `min-width: 0` on its columns (see `.page > *, .cc-page > *, …` in the CSS). Otherwise a chart drawn at desktop width stops the columns shrinking, and the page scrolls sideways on phones.
- **Order of the results column:** summary cards (`.kpi-row`) first, then the main table or editable area, then charts.

### Registering a new page (3 edits + 1 optional)

1. **Header tab:** add a button inside `.tool-tabs-inner`:
   `<button class="tool-tab" id="tabMytool" role="tab" aria-selected="false" aria-controls="tool-mytool" type="button">My Tool</button>`
   Keep the tab label short (one or two words), because tabs must fit on one row on desktop.
2. **Panel:** add the tabpanel `div` (above) before the `<footer>`.
3. **Tab map:** add one entry to `tabs` in the "Top-level tool tab switching" script:
   `mytool: { btn: …("tabMytool"), panel: …("tool-mytool"), label: "My Tool Name", exports: true|false, shown: "mytool:shown" }`
   - `exports: true` enables the header "Export to Excel" button; with `false` it stays in place but greyed out (disabled). Never hide it: hiding it makes the tabs jump sideways. For `true`, also branch on `window.__activeTool === "mytool"` inside `handleExport()` in the first script.
   - `shown` dispatches an event when the tab opens. If the tool draws Chart.js charts, listen for it and redraw (`chart.resize()`), because canvases can't size while hidden.
4. **Home card (optional):** add a `.tool-card` button with `data-goto="mytool"` to the Home page's `.tool-cards`. Any element with `data-goto="<key>"` opens that tool.

## 4. Components

| Class | What it is | Rules |
|---|---|---|
| `.panel` (+ `.panel-header`, `.panel-title`, `.panel-subtitle`, `.panel-body`) | Frosted glass card, radius 28 | The default container for everything. Title in sentence case; subtitle is a short caps note on the right. |
| `.kpi-row` > `.kpi` | Summary card: `.label`, `.value`, `.hint` | **Max 4 per row.** Labels in sentence case. Values must fit on one line (font scales to fit). |
| `.kpi.accent` | Dark ink card | **Exactly one per page:** the headline number (surplus, scheduled payment, final balance). |
| `.kpi.orange` | Orange gradient card, dark text | At most one; a secondary highlight (e.g. home loan repayment). |
| `.badge` | Mono pill with dot | **Not used.** The client asked for no pills above titles anywhere, the Home page included; the CSS is kept only in case one is needed inside content. |
| `.btn-primary` | Orange pill | One main action per view (Export, Open…). |
| `.btn-secondary` | White pill, thin border | Second action beside a primary. |
| `.btn-ghost` | Dashed pill, orange text | "+ Add…" and low-emphasis actions. |
| `.btn-icon` | Icon-only, turns red on hover | Remove/delete. Needs a `title` or `aria-label`. |
| `.input` (+ `.field-with-prefix` / `.field-with-suffix`) | 46px tall, radius 14 | Dollar fields are `type="text" inputmode="decimal"` with `attachCommaFormat`. Labels are 13px sentence case above the field. |
| `.bg-seg` / `.cc-mode-group` | Segmented control | Track `--track`; active = white pill with soft shadow and ink text. Sentence-case labels. |
| `.focus-tabs` > `.focus-tab` | Pick one of several items (e.g. loans) | Same look as segmented control. |
| `.ctable` | Comparison table | Total row is dark ink with `--brand-light` total. |
| `.schedule-table` in `.schedule-host` | Long scrolling table | Sticky header, 460px max height, hairline rules. |
| `.chart-host` > `.chart-wrap` | Chart.js container | 320px tall (240px for secondary charts). |
| `.hero`, `.window`, `.tool-card` | Home page only | Don't reuse on tool pages. The hero says only "Pick a tool to get started" (client's request: no extra text), followed by the two buttons and the example preview. |

### Tables inside a budget-style editor (`.bg-table`)
- **Main sections** (Income, Expenses) are orange caps labels with a thin rule above, not coloured bands. **Sub-sections** (Fixed costs, Variable costs) are smaller muted caps.
- **Totals:** section totals sit on a faint warm row. The final **Surplus / (deficit)** row is dark ink with orange-light numbers (red-light if negative).
- **Period columns:** highlight the selected period column with `--brand-soft`.

## 5. Charts (Chart.js)

**Performance rules (these keep typing smooth):**
- **Redraws:** batch input-driven redraws to one per frame with `requestAnimationFrame` (see `scheduleResults()` in the Loan Planner and `recompute()` in the Compound calculator).
- **Update in place:** create a chart once, then update it with `chart.data = …; chart.options = …; chart.update("none")`. Never destroy and re-create a chart on each keystroke.
- **Animation:** only on a tool's first view (`animation: false` after that).
- **Hidden tabs:** never draw a chart while its tab is hidden, because the canvas has no size and the chart appears misplaced (this caused the old Compound graph bug). Skip it while hidden and draw it in the tab's `…:shown` event.
- **Long tables:** build them as one HTML string with `tbody.innerHTML = rows.join("")`, not cell by cell. Reuse `Intl` formatters rather than calling `toLocaleDateString` per row.

- **Fonts:** Geist; ticks 11px in `--muted` (#64748B is also fine); gridlines `#F1F5F9`; no vertical grid.
- **Series order** (`CHART_PALETTE`): orange, navy, slate, then the rest. One series = orange.
- **Highlighting one bar:** current = ink/navy, tested/selected = `--brand`, the rest = light orange `#F9C99A`.
- **Tooltip:** dark (`rgba(15,23,42,.95)`), 8px radius, values formatted as currency.
- **No dual axes.** Two measures on different scales means two charts.

## 6. Excel exports (ExcelJS)

The client's preference is **simple sheets that look like the original spreadsheet**, not dashboards.
- **Same palette as the page:**
  - **Title:** dark ink (#17120D), 20pt bold, with a muted subtitle (#6B5847) for the client/date.
  - **Header row:** orange (#F58921), white bold text.
  - **Section bands:** light orange (#FFF1DE) with an orange (#B45309) caps label.
  - **Totals:** warm fill (#FFF8F0 or #FFF1DE).
  - **Headline row** (Surplus, Total cost of loan): dark ink fill, white label, orange-light (#FFB36B) value, the same as the dark card on the page.
  - **Borders:** thin and warm (#EADBCB). Font Calibri 11.
- **Input cells:** light gray **#F2F2F2** fill with blue (#0000FF) text. Everything else is formulas.
- **Live formulas, not pasted values:** set a `{ formula, result }` pair so the file shows numbers even before Excel recalculates.
- **No extras:** no notes blocks, instructions or what-if tables unless asked. Freeze the header row; print landscape, fit to one page wide.
- **File names:** use letters, digits and `_` only, e.g. `Budget_Planner_<Client>.xlsx`.
- **After any export change:** open the file in Excel or LibreOffice and check there are no `#` errors and the totals match the page.

## 7. Behaviour conventions

- **Defaults:** tools start at **zero** (no example client data). Clear/reset buttons use `.btn-ghost` and confirm first.
- **Live updates:** results update as you type, with no "Calculate" button.
- **Amounts:** use `$` with commas; cents only where they matter (repayments, line items). Percentages to 2 dp.
- **Labels:** sentence case in UI copy ("Total expenses", not "TOTAL EXPENSES"). Caps are only for badges, panel subtitles, table headers and section labels, done with CSS `text-transform`, not typed caps.
- **Australian English:** fortnightly, amortisation, organisation.
- **Footer:** just "© year Plus 1 Group · <tool name>". The client asked for no disclaimer line.

## 8. Don'ts

- **No `backdrop-filter` (blur) anywhere.** It made the site lag badly: scrolling fell from 60 to about 22 frames a second. Cards get their "glass" look from `--glass` (84% white) over the aurora instead.
- Keep `.aurora` as the only fixed background, on its own layer (`transform: translateZ(0)`). Don't add more fixed or animated gradients.
- No coloured side stripes or left-border accents on cards.
- No emoji. Icons are inline stroke SVGs (24×24 viewBox, `stroke-width="2"`, `aria-hidden="true"`).
- No new colours outside the tokens; no pure black (#000).
- No more than one dark accent card per page.
- Don't put `--brand` orange text on white; use `--brand-text`.
- Don't add `localStorage` or network calls; the site must work offline once loaded, and client figures shouldn't persist on shared computers.

## 9. Phones (≤760px)

- **Header:** logo and a compact "Export" button share the top row, and the tabs sit underneath in one row you can swipe. The header background is solid. The " to Excel" part of the button label is wrapped in `.export-more` and hidden on phones; keep that markup.
- **Inputs:** `.field-grid` becomes one field per row. A tool with its own two-column input grid should do the same.
- **Wide tables:** avoid sideways scrolling for anything people edit. The budget table switches to two-line rows under 640px (name on top; amount, frequency and the selected period's value underneath) and hides the other period columns. Read-only tables (schedules, rate tables) may scroll sideways inside their own box.
- **Check:** at 390px wide (an iPhone), on every tab, the page itself must never scroll sideways.

## 10. Accessibility

- **Real elements:** use real `<button>`, `<a>`, `<input>`/`<select>` with a `<label>`. Icon-only buttons get `title` or `aria-label`.
- **Contrast:** text must reach 4.5:1 contrast (3:1 for 24px+). The tokens above already pass; check any new pairing.
- **Touch targets:** 40–44px tall minimum (inputs 46, buttons 44).
- **Tabs:** tab buttons keep `role="tab"`, `aria-selected` and `aria-controls`; panels keep `role="tabpanel"`.
- **Reduced motion:** `prefers-reduced-motion` turns off the reveal animation. Keep any new motion behind the same check.

## 11. Before you ship a change — checklist

1. Open every tab: no console errors, and charts draw at full size after switching tabs.
   Scrolling must stay smooth. If a change adds big shadows, blur or animation, test scrolling with the CPU slowed down 4× in Chrome DevTools (Performance tab).
2. **Desktop:** check at 1440px wide (no wrapped KPI values, no clipped tables). **Mobile:** check at 400px (tabs scroll in one row, panels stack, wide tables scroll sideways).
3. Export every tool that exports; recalculate the file and compare totals with the page.
4. If you touched shared CSS or the tab script, re-test the other tools: the same inputs must give the same numbers as before.
