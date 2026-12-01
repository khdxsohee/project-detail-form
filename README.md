# 📬 Project Detail Form

> A heavy-duty, modern contact & project inquiry form, **23+ fields**, live validation, autosaving drafts, file attachments, and a polished dark UI. **Zero dependencies. One file.**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/Vanilla_JS-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Dependencies](https://img.shields.io/badge/dependencies-0-34D399)
![License](https://img.shields.io/badge/license-MIT-8B5CF6)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-22D3EE)


---

## 📖 Overview

**Project Detail Form** is a production-grade, single-page contact experience built for a fictional digital product studio ("Halcyon"). Instead of a boring name–email–message box, it collects everything a team actually needs to route and scope an inquiry: identity, project type, services, budget, timeline, preferences, attachments, and consent - all wrapped in a layered, animated dark interface.

Everything runs client-side in **one `index.html` file** with vanilla HTML, CSS, and JavaScript. No frameworks, no build step, no npm install. Open it and it works.

> ⚠️ **Note:** Form submission is currently **simulated on the client** (async delay → success screen). See [Connecting a Real Backend](#-connecting-a-real-backend) to wire it to Formspree, EmailJS, or your own API in a few lines.

---

## ✨ Features

### 🧾 Form & Fields
- **23+ controls across 4 sections** - Identity, Project, Preferences, Finalize
- **Inquiry type cards** - selectable radio cards with icons (New project / Partnership / Support / General)
- **Service chips** - 8 multi-select toggle chips with animated checkmarks
- **Budget slider** - custom gradient range input ($2K → $150K+) with live formatted output and quick presets ($10K / $25K / $50K / $100K)
- **Timeline pills** - ASAP, 1–3 months, 3–6 months, Flexible
- **Smart textarea** - live character counter (40 min / 1200 max) with color states
- **Phone input** - joined country-code selector (12 codes) + number field
- **Conditional logic** - "Best time to reach" auto-disables when Email is the preferred contact method
- **Auto-detected timezone** - via the `Intl` API, shown with UTC offset

### ✅ Validation & Feedback
- Live validation on blur, on change, and on submit - no native browser bubbles (`novalidate` + custom engine)
- Inline error messages with icons, red glow, and shake animation
- Green checkmarks appear on valid fields as you type
- On failed submit: error toast + smooth scroll to the first invalid field + auto-focus
- Optional fields (phone, website) validated only when filled

### 📊 Progress & Navigation
- **SVG progress ring** in a sticky sidebar - tracks 9 required essentials in real time
- Per-section completion checklist with animated green ticks
- Section status chips (`0/3` → `✓ Complete`) on every panel
- **Fixed navbar** with scroll-spy active states and anchor jumps
- Gradient **scroll progress bar** pinned to the top of the viewport
- Mini completion pill in the navbar (visible on mobile too)

### 💾 Drafts & Attachments
- **Autosaving drafts** - debounced `localStorage` persistence with an in-memory fallback
- Draft restored on revisit with a welcome-back toast; one-click **Discard draft**
- **Drag & drop file zone** - up to 5 files, 10 MB each, 16 whitelisted extensions
- File rows with color-coded extension badges, human-readable sizes, duplicate detection, and remove buttons

### 🎉 Submission Experience
- Loading state with spinner → animated stroke-drawn success checkmark
- Unique **reference ID** (e.g. `HCY-2026-K3Z9Q`) with copy-to-clipboard
- Submission summary grid + 3-step "what happens next" timeline
- **Canvas confetti burst** (single terminating rAF loop, DPR-capped, respects reduced motion)
- "Send another message" fully resets state - no stale values, no duplicated listeners

### 🎨 Design & Polish
- Committed dark palette: violet / indigo / cyan / magenta with semantic amber, green, and red
- **Space Grotesk** (display) + **Inter** (body) + **JetBrains Mono** (labels & counters)
- Animated aurora blobs, dot grid, and film-grain overlays
- Staged hero entrance, animated stat counters, scroll-triggered reveals
- **Live studio clock** - real San Francisco time with an Open/Closed badge
- Privacy Policy & Terms **modals** with real copy (ESC / overlay close, focus management)
- Toast notification system (success / error / info, auto-dismiss, capped stack)
- Custom-styled scrollbars, selection color, and focus rings - all in-palette

### ♿ Accessibility & Responsiveness
- `prefers-reduced-motion` support throughout (CSS + JS)
- Keyboard-operable dropzone, `aria-pressed` chips, `aria-live` toasts, labeled radio groups
- Visible `:focus-visible` rings on every interactive element
- Fully responsive with breakpoints at **1080 / 900 / 700 / 640 / 480 px**

---

## 🗂️ Form Sections & Fields

| Section | Fields |
|---|---|
| **01 · Identity** | First name*, Last name*, Work email*, Phone + country code, Company, Role, Website URL |
| **02 · Project** | Inquiry type* (4 cards), Services (8 chips), Budget slider + presets, Timeline* (4 pills), Project details* (textarea) |
| **03 · Preferences** | Contact method* (Email / Phone / Video), Best time to reach, Country*, City, Timezone (auto), Referral source |
| **04 · Finalize** | File attachments (drag & drop), Newsletter toggle, Urgent flag, Terms consent* |

`*` = required (9 essentials tracked by the progress ring)

### Validation Rules

| Field | Rule |
|---|---|
| First / Last name | Required · min 2 characters |
| Email | Required · standard email format |
| Phone | Optional · 6–14 digits when filled |
| Website | Optional · valid URL when filled |
| Inquiry / Timeline | Required · one option selected |
| Project details | Required · 40–1200 characters |
| Country | Required · must select |
| Terms consent | Required · must be checked |
| Files | ≤ 5 files · ≤ 10 MB each · whitelisted extensions only |

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Markup | Semantic HTML5 |
| Styling | CSS3 - custom properties, Grid, Flexbox, keyframe animations |
| Logic | Vanilla JavaScript (ES6+, single IIFE, strict mode) |
| Fonts | Google Fonts (only external resource) |
| Icons | Inline SVG symbol library |
| Effects | Canvas 2D confetti |
| APIs | `localStorage`, `Intl`, `IntersectionObserver`, `Clipboard`, `requestAnimationFrame` |

**No frameworks. No bundler. No dependencies.**

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/khdxsohee/project-detail-form.git
cd project-detail-form
```

### 2. Run it

Just open `index.html` in your browser - or serve it locally:

```bash
# Node
npx serve .

# Python
python -m http.server 8000
```

Then visit `http://localhost:8000` (or the port shown).

---

## 🌐 Deployment (GitHub Pages)

1. Push the repo to GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Choose `main` and `/ (root)`, then save.
5. Your form will be live at:

```
https://khdxsohee.github.io/project-detail-form/
```

Also works out of the box on **Netlify**, **Vercel**, and **Cloudflare Pages** - it's a static file.

---

## 🔌 Connecting a Real Backend

Submission is simulated inside `handleSubmit()` (a `setTimeout` stands in for a network call). To send real data, build a payload from the existing helpers and `fetch` your endpoint:

```js
// Inside handleSubmit(), after validation passes:
const payload = {
  firstName:  val('firstName'),
  lastName:   val('lastName'),
  email:      val('email'),
  phone:      `${val('phoneCode')} ${val('phone')}`,
  company:    val('company'),
  role:       val('role'),
  website:    val('website'),
  inquiry:    getVal('inquiry'),
  services:   [...services],
  budget:     budgetVal.textContent,
  timeline:   getVal('timeline'),
  details:    val('details'),
  contact:    getVal('contact'),
  bestTime:   val('bestTime'),
  country:    val('country'),
  city:       val('city'),
  source:     val('source'),
  newsletter: newsletter.checked,
  urgent:     urgent.checked,
};

const res = await fetch('https://formspree.io/f/YOUR_FORM_ID', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json', Accept: 'application/json' },
  body: JSON.stringify(payload),
});

if (!res.ok) throw new Error('Request failed');
// → then run the existing success block (fillSuccess, confetti, toasts)
```

**Tips:**
- For **file uploads**, switch to `FormData` and append each `File` from the `files` array.
- Works equally well with **EmailJS**, **Web3Forms**, a **Serverless function**, or your own REST API.
- Always re-validate on the server - client validation is UX, not security.

---

## 🎨 Customization

### Branding
Search and replace `Halcyon` / `halcyon.studio` with your own studio name, email, phone, and address. The logo is an inline SVG using the `#lg` gradient.

### Colors
The entire palette lives in CSS custom properties at the top of the `<style>` block:

```css
:root {
  --bg:      #0B0A13;   /* page background      */
  --surface: #14121F;   /* cards & panels       */
  --violet:  #8B5CF6;   /* dominant accent      */
  --cyan:    #22D3EE;   /* secondary accent     */
  --magenta: #F471B5;   /* tertiary accent      */
  --amber:   #FBBF24;   /* warning              */
  --green:   #34D399;   /* success              */
  --red:     #FB7185;   /* danger               */
  --text:    #EFECFA;   /* primary text         */
  --muted:   #9A94B8;   /* secondary text       */
}
```

Change these and the whole UI - gradients, glows, borders, scrollbars, confetti - follows.

### Fonts
Swap the Google Fonts `<link>` and the `--fd` / `--fb` / `--fm` variables.

### Validation & Limits
Rules live in the `V` object; required fields in `REQ`; file limits in `ALLOWED` and `addFiles()`.

---

## 📁 Project Structure

```
project-detail-form/
├── index.html    # Everything - markup, styles, icons, and logic
└── README.md     # You are here
```

---

## 🌍 Browser Support

| Browser | Support |
|---|---|
| Chrome / Edge | ✅ Latest |
| Firefox | ✅ Latest |
| Safari | ✅ Latest (macOS & iOS) |
| Mobile browsers | ✅ Fully responsive |

**Graceful degradation:** `localStorage` falls back to in-memory storage, clipboard falls back to `execCommand`, and all motion is disabled under `prefers-reduced-motion`.

---

## 🗺️ Roadmap

- [ ] Real backend integration (Formspree / serverless)
- [ ] Honeypot + rate-limit spam protection
- [ ] Optional multi-step wizard mode
- [ ] i18n / RTL support
- [ ] Server-side validation schema export
- [ ] Automated UI tests (Playwright)

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

1. Fork the repository
2. Create your branch: `git checkout -b feature/amazing-feature`
3. Commit your changes: `git commit -m "Add amazing feature"`
4. Push: `git push origin feature/amazing-feature`
5. Open a Pull Request

---

## 📄 License

Distributed under the **MIT License**. See below for the short version:

```
MIT License - Copyright (c) 2026 khdxsohee
Permission is granted, free of charge, to use, copy, modify, merge,
publish, and distribute this software, provided the copyright notice
is included in all copies or substantial portions of the Software.
```

---

## 👤 Author

**khdxsohee**

- GitHub: [@khdxsohee](https://github.com/khdxsohee)
- Repository: [project-detail-form](https://github.com/khdxsohee/project-detail-form)

---

<p align="center">
  If this project helped you or inspired your own form, consider dropping a ⭐ on the repo!<br/>
  Built with vanilla web tech and unreasonable attention to detail. 💜
</p>
