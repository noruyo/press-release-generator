# Press Release Generator

**Generate professional, publication-ready press releases in minutes using Claude AI.**

![Status](https://img.shields.io/badge/status-production%20ready-green) ![License](https://img.shields.io/badge/license-MIT-blue) ![Version](https://img.shields.io/badge/version-1.0-blue)

---

## What Is This?

A productivity tool that converts announcement details (who, what, when, why, quote, company info, contact) into a professionally formatted press release in seconds.

**Time saved:** 45 minutes of formatting → 10 minutes total (5 mins input + 5 mins generation)

---

## Quick Start

### Web Version (Recommended)
```
1. Open: press-release-generator-web.html in your browser
2. Paste: Your free Anthropic API key
3. Fill: The form on the left
4. Click: "Generate Press Release"
5. Export: Download, copy, or paste into Word
```

### CLI Version
```bash
npm install -g ui-ux-pro-max-cli
export ANTHROPIC_API_KEY="sk-ant-..."
node press-release-generator.js
```

---

## Files You Need

| File | Purpose | Use Case |
|------|---------|----------|
| **press-release-generator-web.html** | Full web app | Everyone – open in browser |
| **press-release-generator.js** | Command-line tool | Developers & automation |
| **PUBLISHING_PACKAGE.md** | Master guide | Start here for everything |
| **SETUP.md** | Detailed setup | If you need help |
| **PRESS_RELEASE_GENERATOR_DESIGN_SYSTEM.md** | Design docs | If you want to customize |

**Start with:** `press-release-generator-web.html` + `PUBLISHING_PACKAGE.md`

---

## Features

✨ **Professional output** – Publication-ready format  
⚡ **Fast generation** – 2-5 seconds from submit to release  
💰 **Cheap to run** – ~$0.01-0.02 per release  
📱 **Mobile-responsive** – Works on desktop, tablet, phone  
♿ **Accessible** – WCAG AAA compliant  
🎨 **Beautiful UI** – Clean, trustworthy design  
📤 **Easy export** – Text download or copy to clipboard  

---

## How It Works

1. **You provide:** Organization, announcement, date, location, quote, boilerplate, contact info
2. **Claude generates:** Professional press release with headline, lead, quote, about section, contact
3. **You export:** Download as text or copy to clipboard for pasting into Word/Google Docs

---

## API Setup (Free)

```bash
# Get free API key
1. Go to: https://console.anthropic.com
2. Sign up (free)
3. Click: "API Keys"
4. Click: "Create Key"
5. Copy: Key starts with sk-ant-

# You get:
- $5 free credit (enough for 250-500 releases)
- No auto-billing
- Can regenerate key anytime
```

---

## Design System

Built with **UI/UX Pro Max** professional design system:

- **Colors:** Deep Charcoal (#1A1A1A), Amber CTA (#D97706), Success Green (#10B981)
- **Typography:** Inter (UI) + Georgia (press release preview)
- **Spacing:** 8px base unit system
- **Layout:** Split-view form + live preview
- **Interactions:** Smooth 150-300ms transitions, visible focus states
- **Accessibility:** WCAG AAA, full keyboard nav, screen reader ready

See `PRESS_RELEASE_GENERATOR_DESIGN_SYSTEM.md` for complete specs.

---

## Best Practices

### Good Press Release Headlines
- ✅ "TechFlow Launches 8-Week Accelerator for B2B SaaS Founders"
- ❌ "TechFlow Announces New Program"

### Good Quotes
- ✅ Natural, specific, personal, 1-2 sentences
- ❌ Generic, corporate-speak, longer than 2 sentences

### Good Details
- Include numbers (500 participants, 8-week program, 3x ROI)
- Mention dates (launches Aug 15, applications open July 20)
- Say who benefits (for founders, first-time entrepreneurs)

See `PUBLISHING_PACKAGE.md` for more tips.

---

## Examples

### Tech Product Launch
```
Organization: TechFlow
Announcement: Launching AI writing assistant
Date: August 15, 2026
Location: San Francisco
Quote: "Writing used to take hours. Now it takes minutes."
```

### Non-profit Event
```
Organization: Community Forward
Announcement: Annual leadership summit
Date: September 1, 2026
Location: New York
Quote: "This is where we build the next generation of social impact leaders."
```

### Service Launch
```
Organization: Nexus Ventures
Announcement: New accelerator cohort for female founders
Date: June 1, 2026
Location: Austin
Quote: "We built this because we were that founder once – stuck, needing guidance."
```

---

## Customization

### Change Colors
Edit `press-release-generator-web.html`, find `:root`:
```css
--color-cta: #D97706;  /* Change to your brand color */
```

### Change Fonts
```css
--font-sans: 'Inter', sans-serif;    /* UI font */
--font-serif: 'Georgia', serif;      /* Preview font */
```

### Add Your Branding
- Change header: "My Company Press Release Generator"
- Update subtitle
- Match colors to your brand

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| "API Key Invalid" | Verify starts with `sk-ant-`, copy fully, recreate at console.anthropic.com |
| "Rate Limited" | Wait 1 minute, don't spam the Generate button |
| "Generic output" | Add more specific details to your inputs |
| "Copy not working" | Try different browser or manually select + Ctrl+C |

See `SETUP.md` for more troubleshooting.

---

## Security

- 🔒 API key only used for current session (not saved)
- 🔒 Your text sent to Claude API only
- 🔒 Releases saved to your computer (your folder)
- 🔒 No tracking, no analytics
- 🔒 Key is free to regenerate if compromised

Treat your API key like a password – don't share it.

---

## What's Included

```
press-release-generator/
├── press-release-generator-web.html     ⭐ Start here (web app)
├── press-release-generator.js           (CLI version)
├── README.md                            (this file)
├── PUBLISHING_PACKAGE.md                (master guide)
├── SETUP.md                             (detailed setup)
├── PRESS_RELEASE_GENERATOR_DESIGN_SYSTEM.md  (design specs)
└── UI_UX_PRO_MAX_GUIDE.md               (design skill reference)
```

---

## Get Started

### Right Now (2 minutes)
1. ✅ Open `press-release-generator-web.html` in browser
2. ✅ Get free API key from https://console.anthropic.com
3. ✅ Paste key into prompt
4. ✅ Test with sample announcement

### Today (15 minutes)
1. Read `PUBLISHING_PACKAGE.md` (quick overview)
2. Fill in your first press release
3. Generate and review
4. Save to a folder for future reference

### This Week
1. Create releases for upcoming announcements
2. Share with team for feedback
3. Build a library of your releases
4. Set up a regular schedule

---

## FAQ

**Q: Is this free?**  
A: Yes. Download and use. You pay ~$0.01-0.02 per press release to Claude (you get $5 free credit with signup).

**Q: Do you track my data?**  
A: No. This tool doesn't track you. Your API key is session-only.

**Q: Can I use it offline?**  
A: No, you need internet to call Claude API. But generation is instant.

**Q: Can I customize the output?**  
A: Yes. Edit the system prompt in the JavaScript to change the style, length, tone, etc.

**Q: Can I embed this on my website?**  
A: Yes, as an iframe or standalone page. See `SETUP.md` for hosting options.

**Q: What if I don't like the output?**  
A: Edit your inputs (be more specific), regenerate, or edit the text directly before publishing.

---

## Support

- 📖 **Setup help:** See `SETUP.md`
- 🎨 **Design customization:** See `PRESS_RELEASE_GENERATOR_DESIGN_SYSTEM.md`
- 🔑 **API issues:** https://console.anthropic.com
- 📚 **Claude docs:** https://docs.anthropic.com

---

## Built With

- **Claude Sonnet 4** – AI generation
- **UI/UX Pro Max** – Design system
- **Vanilla JavaScript** – No dependencies
- **Google Fonts** – Inter & Georgia

---

## License

MIT License – Use freely, modify as needed, credit appreciated.

---

## Next Steps

1. **Download** `press-release-generator-web.html`
2. **Get API key** from https://console.anthropic.com (free)
3. **Open** HTML file in browser
4. **Generate** your first press release
5. **Share** with your team

**Questions?** Check `PUBLISHING_PACKAGE.md` for complete guide.

---

**Happy press release writing! ✌️**

Make announcements faster. Focus on the story, not the formatting.
