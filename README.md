# 🔗 Link Reactor — WordPress Link Management & Shortcodes

**Fuel your links. Power your shortcodes. Redirect, track, and manage URLs — all from one powerful dashboard.**

[![Download](https://img.shields.io/badge/download-v1.0.5-blue.svg)](https://github.com/gataurus/link-reactor/releases/latest)
[![WP Directory](https://img.shields.io/badge/WordPress-Directory-brightgreen.svg)](https://wordpress.org/plugins/link-reactor)
[![License](https://img.shields.io/badge/license-GPL%20v2-green.svg)](LICENSE)
[![PHP](https://img.shields.io/badge/PHP-7.4+-purple.svg)](https://php.net)
[![WordPress](https://img.shields.io/badge/WordPress-5.3+-blue.svg)](https://wordpress.org)
[![Languages](https://img.shields.io/badge/languages-10-orange.svg)](#-internationalization)

**Author:** [gataurus](https://github.com/gataurus)  
**Plugin Page:** [WordPress.org/plugins/link-reactor](https://wordpress.org/plugins/link-reactor)  
**Official Website:** [link-reactor.com](https://link-reactor.com/)  
**PRO Version:** [Upgrade to PRO](https://link-reactor.com/#pricing)

---

## 🚀 Features

- 🔄 **Smart Redirects** — 301, 302, 307 redirects with custom URL prefixes
- 🎛️ **Multi-Prefix per Link** — one link key, several prefixes (`/go/`, `/ref/`, `/promo/`, …) with a visual prefix builder
- 🎯 **Clean URLs** — Remove prefixes entirely for short links (`yoursite.com/sale`)
- 📈 **Click Tracking** — Detailed logs with IP, UA, referrer, and device type
- 🧱 **Shortcode Blocks** — Embed custom HTML, JS, or CSS anywhere
- 💻 **Editor Button** — Quick insertion via Classic Editor and Gutenberg
- 🌍 **10 Languages** — Auto-detection (RU, EN, DE, FR, IT, ES, PT, ZH, JA, KO)
- 🎨 **Modern UI** — Dark mode, live search, and infinite scroll

Full feature list: [link-reactor.com](https://link-reactor.com/)

---

## 🆕 What's new in v1.0.5

🔗 **Reliable short links: non-Latin keys, empty targets, page caches and UI polish.**

- 🌍 **Non-Latin keys** — Short links with Cyrillic or other non-Latin characters now resolve correctly; the request path is decoded before sanitization
- 🎯 **Empty targets** — A link with an empty target URL now returns a normal 404 instead of sending visitors to the homepage
- 🧭 **Duplicate keys** — When a key exists in more than one row, the newest row with a target URL always wins
- 🗄️ **Page-cache protection** — Creating, updating, enabling or deleting a link purges its public URLs from LiteSpeed Cache, WP Rocket, W3 Total Cache, WP Fastest Cache, Breeze and Cache Enabler; redirects are sent with `no-cache` headers
- 🎛️ **URL prefix builder** — Both base addresses are enabled for new links, clicking a row toggles it reliably, and the checkbox is drawn by the plugin for immediate visual feedback
- 🧱 **Unified shortcode table** — Consistent row rendering across initial load, live search, category filtering, and infinite scroll
- 🧹 **Click counter reset** — Resetting a link's click counter now also clears its detailed click log rows
- 🌐 **Translations** — Added missing panel header translations (`block_add_title`, `block_edit_title`) to `window.forgeL10n`
- ✨ **UI polish** — Category pills, status badges with live indicator dots, tactile copy feedback, styled empty states, footer KPI capsules, and refined dark-theme colors for the code validator

### Previous releases

**v1.0.4** — 🎛️ Multi-prefix support per link key and a visual URL prefix builder.
- Added a visual URL prefix builder in the link form: toggle the global prefix, direct link (`/key`), or add any number of custom prefixes under a single link key
- Full redirect support across all configured prefixes for the same key with unified click tracking
- Expanded `custom_trigger` column capacity to `varchar(255)` with automatic schema upgrade

**v1.0.3** — 🛠️ Code editor tools, a syntax checker and layout fixes.
- Copy, Clear, Validate and Fullscreen buttons in the shortcode code field
- HTML/CSS/JS validator with line-numbered errors; saving is blocked while errors remain
- Fixed non-ASCII shortcode slugs, restored space to Key/Title columns, resolved a Plugin Check error and five warnings

**v1.0.2** — 🔧 Release hardening and bug fixes.
- Fixed editing links/shortcodes loaded after the first 20 items (infinite scroll)
- Deleting a link now also removes its click statistics records
- Admin actions now redirect after processing; settings changes redirect after saving
- Removed the global locale switch that could change the language of the whole site/admin
- Added conflict protection: the free version skips loading while Link Reactor PRO is active
- Added suggested privacy policy text for click-tracking data

**v1.0.1** — 🔧 Maintenance release — hardening, speed, and UX polish.
- Added permission checks to all admin actions
- Replaced inline JS with safer confirmation dialogs
- Faster redirects — direct key lookup instead of scanning all links
- Statistics cached for 5 minutes with automatic refresh
- Theme choice persists across pages
- Data preserved on uninstall — tables and options stay intact

[View full changelog](https://github.com/gataurus/link-reactor/releases/latest)

---

## 📥 Download

**[Download latest release (v1.0.5)](https://github.com/gataurus/link-reactor/releases/latest)**

Or install directly from WordPress admin: **Plugins → Add New → search "Link Reactor"**

---

## 🔓 Upgrade to PRO

Take your link management to the next level with advanced analytics, testing tools, and enterprise-grade features.

| Feature | 🆓 Free | ⚡ PRO |
|---------|---------|---------|
| **Unlimited links & shortcodes** | ✅ | ✅ |
| Click tracking & detailed logs | ✅ | ✅ |
| Live search & category filter | ✅ | ✅ |
| Editor button (Classic + Gutenberg) | ✅ | ✅ |
| 10 languages + dark mode | ✅ | ✅ |
| **Advanced click analytics** (charts, KPI, CSV) | ❌ | ✅ |
| **A/B testing** with sticky cookies | ❌ | ✅ |
| **Link expiration** with fallback URLs | ❌ | ✅ |
| **Device targeting** (iOS / Android / Desktop) | ❌ | ✅ |
| **Password protection** | ❌ | ✅ |
| **CSV import & export** | ❌ | ✅ |
| **Lifetime updates & support** | ❌ | ✅ |

**[Get PRO Now →](https://link-reactor.com/#pricing)** — One-time payment. No subscriptions.

---

## 🌐 Official Website

Visit **[link-reactor.com](https://link-reactor.com/)** for:
- 📊 Full Free vs PRO comparison table
- 💰 Pricing plans in multiple currencies
- ❓ FAQ and documentation
- 📧 Support contact form

---

## 📄 License

GNU General Public License v2.0 — see [LICENSE](LICENSE)

---

**🔗 Developed by [gataurus](https://github.com/gataurus) | [link-reactor.com](https://link-reactor.com/)**
