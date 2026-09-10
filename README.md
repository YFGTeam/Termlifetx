[README.md](https://github.com/user-attachments/files/32077527/README.md)
# termlifetx.com

Plain-English life insurance education for Texas families, built by Your Finance Group.
One file, no build step, no framework. Open `index.html` in a browser and it works.

## What's in the repo

| File | What it is |
|---|---|
| `index.html` | The entire site — HTML, CSS, JavaScript, and every graphic (all inline SVG). This is the only file that gets deployed. |
| `README.md` | This file. |

There are no dependencies to install. The page loads fonts from Google Fonts and, if you turn it on, one analytics script. Everything else is inside `index.html`.

## Deploying

Upload `index.html` to any web host as the index page. Netlify, Cloudflare Pages, Vercel, GitHub Pages, or a plain cPanel `public_html` folder all work — drag the file in and point the domain at it. There is nothing to build, compile, or configure on the server.

## The five things you'll actually change

Open `index.html`, search for `const CONFIG`, and you'll find one block near the top of the script:

```js
const CONFIG = {
  agency:      "Your Finance Group",
  agentName:   "Curtis",
  phone:       "(555) 555-0100",
  email:       "yourteam@yourfinancegroup.com",
  calendarUrl: "",
  formEndpoint:"",
  analytics:   { provider: "", id: "" },
  debugEvents: false,
  voiceUrl:    "",
  voiceLength: "1:12"
};
```

**`email`** — where "Have a human call me" sends people. Already set to yourteam@.

**`formEndpoint`** — leave blank and the form opens a prefilled email in the visitor's mail app. Paste a Formspree, Netlify Forms, or CRM URL and submissions POST there automatically instead, worksheet number included. Recommended before launch.

**`analytics`** — `provider` is `"plausible"`, `"fathom"`, or `"ga4"`; `id` is your domain, site ID, or Measurement ID. Blank means no tracking. Every funnel event is already wired (`section_viewed`, `life_event_opened`, `worksheet_run`, `talk_clicked`, `lead_submitted`, and more). Set `debugEvents: true` to watch them in the browser console while testing.

**`voiceUrl`** — a public link to an .mp3. Blank shows "Recording coming soon" with the transcript still readable. Update the transcript paragraph in the `#vTranscript` block to match what you recorded.

**`phone` / `agentName`** — used in the voice note header and the success message after someone submits the form.

## Where the words live

All content is plain-text data near the top of the script, one block per section. You can rewrite any of it without touching layout or code.

| Block | What it holds |
|---|---|
| `EVENTS` | The 25 life events — title, hook line, body, "what changed," "what to do." |
| `WARM` | The warm opening line for each life event, with context-aware variants. |
| `PRODUCTS` | The 19 products — what it is, cost meter, who it's for, what to watch. |
| `STORIES` | Case studies and articles. See "Adding a story" below. |
| `FAQS` | Straight-answers section. |
| `TXFACTS` | The Texas rules cards. |
| `ROAD` | The five stops on the highway roadmap. |
| `LADDER`, `FACTORS`, `CLASSES` | The "How it's priced" panel. |
| `PRESETS` | Starting numbers for the four household types in the calculator. |

Texas figures used in defaults and copy: median home price ~$344K (Redfin, Jul 2026), median household income $81,490 (FRED, 2024), UT Austin in-state cost of attendance ~$135K for four years (2026–27), funeral costs $7K–$11K. Refresh these once a year.

## Adding a story

Add an object to the `STORIES` array. Two shapes:

```js
// A case study — renders as four panels plus a takeaway
{kind:"case", tag:"New parents", label:"Composite · details changed",
 t:"Headline", k:"One-line hook shown before it's opened",
 meta:{ages:"31 & 33", where:"Williamson County", came:"What brought them in"},
 situation:"...", found:"...", did:"...", outcome:"...", takeaway:"..."}

// An article — renders as a long read; a paragraph starting with "## " becomes a subheading
{kind:"article", tag:"How-to", label:"Article",
 t:"Headline", k:"One-line hook", meta:{read:"4 min"},
 body:["Paragraph.", "## Subheading", "Paragraph."]}
```

The `tag` becomes a filter chip automatically. Keep the "Composite · details changed" label on anything written from memory; only drop it when a client has given real permission. Texas insurance advertising rules are strict about testimonials — anonymized education is fine, a client endorsing a product is a different animal.

## Things it already handles

- Light, dark, and system themes.
- Phones down to 390px wide.
- Reduced-motion preference (all animation switches off).
- Spam on the form (hidden honeypot field).
- Keyboard navigation throughout, including the calculator and the pricing panel.

## Before launch

- [ ] Set `formEndpoint` so leads land somewhere automatically
- [ ] Pick an analytics provider and set the ID
- [ ] Record the voice note; paste the URL and transcript
- [ ] Add the agency's legal name and TDI license number to the footer disclosure
- [ ] Have someone read section 10 ("Read this first") and the footer against your compliance requirements
- [ ] Add a favicon and a share image
- [ ] Write a privacy policy page that names the analytics tool you chose
- [ ] Add UTM tags to any link you promote so you can see which channel produces calls

## Disclaimer

This site is educational. It is not individualized insurance, tax, or legal advice, and nothing on it is a quote or an offer. All figures are illustrations from published averages. Verify anything here with a licensed Texas agent and the Texas Department of Insurance (tdi.texas.gov, 1-800-252-3439).
