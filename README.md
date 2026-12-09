[![Speed & Reaction Training — visual overview and mobile interface schematic](<img width="1120" height="540" alt="image" src="https://github.com/user-attachments/assets/e67f7d0a-b906-403f-be54-2c4699fe4a2a" />)](https://speed-reaction-training.vercel.app/)

<img width="1120" height="540" alt="image" src="https://github.com/user-attachments/assets/e67f7d0a-b906-403f-be54-2c4699fe4a2a" />

<h1 align="center">Speed &amp; Reaction Training</h1>

<p align="center"><strong>Sports science, practical drills, and a mobile-first field guide for physical fitness coaches.</strong></p>

<p align="center">
  <img alt="HTML5" src="https://img.shields.io/badge/HTML5-static-E34F26?style=flat-square&amp;logo=html5&amp;logoColor=white">
  <img alt="CSS3" src="https://img.shields.io/badge/CSS3-responsive-1572B6?style=flat-square&amp;logo=css3&amp;logoColor=white">
  <img alt="Language Persian" src="https://img.shields.io/badge/Language-Persian%20%7C%20RTL-168478?style=flat-square">
  <img alt="Edition V3" src="https://img.shields.io/badge/Edition-V3-10373b?style=flat-square">
  <img alt="Dependencies zero" src="https://img.shields.io/badge/Dependencies-zero-168478?style=flat-square">
  <img alt="Vercel ready" src="https://img.shields.io/badge/Vercel-ready-000000?style=flat-square&amp;logo=vercel">
</p>

<p align="center">
  <a href="https://speed-reaction-training.vercel.app/"><img alt="Visit live website" src="https://img.shields.io/badge/Live%20Website-Open%20now-168478?style=for-the-badge&amp;logo=vercel"></a>
</p>

<p align="center">
  <a href="https://speed-reaction-training.vercel.app/v3"><strong>Open mobile guide</strong></a> ·
  <a href="#editions">Explore editions</a> ·
  <a href="#curriculum">Curriculum</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#deployment">Deployment</a> ·
  <a href="#persian">فارسی</a>
</p>

---

## Overview

Speed & Reaction Training is a self-contained, Persian-language coaching resource that connects the science of movement speed and reaction time with practical exercise design. It is intended for fitness coaches, sports instructors, coaching students and learners across disciplines.

The latest edition is optimized for field use: consult the session plan, jump to a drill, review coaching cues, and return to theory on a phone without navigating a complex application.

| **90 minutes** | **8 practical drills** | **3 editions** | **0 runtime packages** |
| :---: | :---: | :---: | :---: |
| Extended session | V2 / V3 curriculum | Preserved learning formats | Static web delivery |

## Editions

| Edition | Best for | Scope | Source |
| --- | --- | --- | --- |
| **V3 · Mobile Field Guide** | Coaching on a phone | 90 min · 8 drills · quick navigation · collapsible notes | [Live V3](https://speed-reaction-training.vercel.app/v3) · [Source](speed-coaching-v3.html) |
| **V2 · Complete Workshop** | Detailed preparation and instruction | 90 min · theory, coaching scripts, practical work, assessment | [Live V2](https://speed-reaction-training.vercel.app/v2) · [Source](speed-coaching-v2.html) |
| **V1 · Introduction** | Short learning sessions | 30 min · 6 drills · browser reaction test and ruler-drop calculator | [Live V1](https://speed-reaction-training.vercel.app/v1) · [Source](speed-coaching.html) |

V3 is the recommended edition for mobile use. V1 and V2 are retained as independent historical editions. Live links open the hosted editions; source links open the original HTML files in GitHub.

## Curriculum

The extended workshop divides its 90 minutes into three complementary modules.

```mermaid
flowchart LR
    A["Movement speed · 15 min"] --> B["Reaction time · 15 min"]
    B --> C["Practical workshop · 60 min"]
```

| Module | Topics | Learning outcome |
| --- | --- | --- |
| Movement speed | Acceleration, movement mechanics, neuromuscular factors, technique | Identify determinants of fast movement and select suitable drills |
| Reaction time | Simple and choice reactions, stimulus processing, decision-making | Distinguish reaction latency from movement execution |
| Practical workshop | Warm-up, eight drills, assessment, cool-down | Deliver a structured session using simple equipment |

### Practical exercise library

| # | Drill | Primary emphasis |
| :---: | --- | --- |
| 01 | Five-meter acceleration | Initial acceleration |
| 02 | Rapid line steps | Footwork and movement frequency |
| 03 | Planned change of direction | Braking and reacceleration |
| 04 | Auditory-cue start | Simple reaction |
| 05 | Dropped-ball catch | Visual response |
| 06 | Left-or-right cue | Choice reaction |
| 07 | Go / No-go | Response selection and inhibition |
| 08 | Partner mirror drill | Reactive agility |

The extended editions include coaching cues, progression, recovery, assessment and session timing. Exercises use accessible equipment such as cones, a ball, floor markings and a ruler.

## Design & architecture

- **Mobile first:** Persian RTL typography, responsive layouts and quick-access navigation in V3.
- **Self-contained:** each edition is an independent HTML document with inline styles and a shared, hosted typography stylesheet.
- **Progressive simplicity:** V2 and V3 use native HTML interaction rather than JavaScript; V1 includes small browser-based assessment tools.
- **Static hosting:** no backend, database, authentication, package manager or compilation step.
- **Offline reading:** download an HTML edition and open it locally; the hosted Vazirmatn font and external scientific references require connectivity; system font fallbacks remain available.

```mermaid
flowchart TD
    U["Browser · mobile / desktop"] --> I["index.html · edition selector"]
    I --> V1["V1 · introduction"]
    I --> V2["V2 · extended workshop"]
    I --> V3["V3 · mobile field guide"]
    V1 --> J["Embedded CSS + JavaScript"]
    V2 --> H["Embedded CSS + native HTML"]
    V3 --> H
```

### Repository structure

```text
website-speed-reaction-training/
├── index.html                  # Edition selector
├── speed-coaching.html         # V1 · introductory workshop
├── speed-coaching-v2.html      # V2 · complete workshop
├── speed-coaching-v3.html      # V3 · mobile field guide
├── docs/
│   └── overview.svg            # Documentation artwork
├── assets/
│   ├── typography.css          # Hosted Vazirmatn web font
│   └── favicon.svg             # Site identity
├── robots.txt                  # Crawler directives
├── sitemap.xml                 # Canonical public routes
├── vercel.json                 # Static deployment and route aliases
├── CHANGELOG.md                # Edition history
├── .gitignore
└── README.md
```

## Quick start

Clone and serve the repository:

```bash
git clone https://github.com/amastaneh/website-speed-reaction-training.git
cd website-speed-reaction-training
python -m http.server 8000
```

Open [localhost:8000](http://localhost:8000). Alternatively, open any HTML file directly in a modern browser. No installation or build command is required.

## Deployment

<p>
  <a href="https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Famastaneh%2Fwebsite-speed-reaction-training"><img src="https://vercel.com/button" alt="Deploy with Vercel"></a>
</p>

Import the GitHub repository into Vercel and select **Other** as the framework preset. Keep the repository root as the output directory and leave installation and build commands empty.

| Route | Destination |
| --- | --- |
| `/` | Edition selector |
| `/v1` | Introductory workshop |
| `/v2` | Complete workshop |
| `/v3` | Mobile field guide |

The aliases are configured in [vercel.json](vercel.json). Production: [https://speed-reaction-training.vercel.app](https://speed-reaction-training.vercel.app/).

## Scientific references & responsible use

The editions contain their own reference lists, including resources from the National Strength and Conditioning Association (NSCA) and journal articles indexed in PubMed and PubMed Central. Selected reading:

- [NSCA — Designing Speed Training Sessions](https://www.nsca.com/education/articles/kinetic-select/designing-speed-training-sessions/)
- [NSCA — Assessing Speed and Agility Related to Sport Performance](https://www.nsca.com/education/articles/kinetic-select/assessing-speed-and-agility-related-to-sport-performance/)
- [NSCA — 5 Reaction Drills to Build Quickness](https://www.nsca.com/education/articles/kinetic-select/5-reaction-drills-to-build-quickness/)

This is an educational resource, not individualized medical or training advice. Adapt drills, intensity, space and recovery to participants' abilities. Browser reaction tests and ruler-drop measurements are approximate educational assessments, not laboratory-grade measurements.

## Contributing

Corrections, accessibility improvements, translations and evidence-informed drill refinements are welcome through [issues](https://github.com/amastaneh/website-speed-reaction-training/issues) and pull requests. Keep editions independently usable, preserve RTL behavior, and distinguish evidence from coaching recommendations. See [CHANGELOG.md](CHANGELOG.md) for edition history.

## License

This repository is public. No explicit reuse license has been added; public visibility alone does not grant permission to redistribute or modify the content.

---

<a id="persian"></a>
<div dir="rtl" align="right" lang="fa">

<h2>سرعت عمل و سرعت عکس‌العمل</h2>

<p>منبع آموزشی فارسی برای مربیان آمادگی جسمانی، مدرسان ورزشی و علاقه‌مندان به علوم تمرین؛ با تمرکز بر مبانی علمی سرعت، عوامل مؤثر بر عملکرد، طراحی تمرین و ارزیابی عملی.</p>

<h3>نسخه‌های آموزشی</h3>

<ul>
<li><a href="https://speed-reaction-training.vercel.app/v3"><strong>نسخه سوم:</strong></a> راهنمای همراه مربی، بهینه‌شده برای موبایل، با دسترسی سریع به تمرین‌ها و متن پیشنهادی ارائه.</li>
<li><a href="https://speed-reaction-training.vercel.app/v2"><strong>نسخه دوم:</strong></a> کارگاه کامل ۹۰ دقیقه‌ای شامل مباحث نظری و هشت تمرین عملی.</li>
<li><a href="https://speed-reaction-training.vercel.app/v1"><strong>نسخه اول:</strong></a> آموزش مقدماتی ۳۰ دقیقه‌ای همراه با شش تمرین و ابزارهای تعاملی سنجش.</li>
</ul>

<h3>ساختار کارگاه</h3>
<p>۱۵ دقیقه سرعت عمل، ۱۵ دقیقه سرعت عکس‌العمل و ۶۰ دقیقه تمرین عملی شامل گرم‌کردن، تمرین‌ها، ارزیابی و سردکردن.</p>

<h3>نحوه استفاده</h3>
<p><a href="https://speed-reaction-training.vercel.app/"><strong>ورود به وب‌سایت آموزشی</strong></a> · <a href="https://speed-reaction-training.vercel.app/v3">نسخه ویژه موبایل</a></p>
<p>فایل HTML موردنظر را دریافت و در مرورگر باز کنید یا پروژه را روی Vercel منتشر کنید. نیازی به نصب نرم‌افزار، پایگاه داده یا فرایند ساخت نیست. نسخه سوم برای استفاده در سالن ورزشی و نمایشگر موبایل پیشنهاد می‌شود.</p>

<p><strong>نکته:</strong> تمرین‌ها را متناسب با توانایی افراد و شرایط محیط اجرا کنید. منابع علمی در انتهای نسخه‌های آموزشی درج شده‌اند.</p>

</div>

---

<p align="center"><sub>Built for learning. Designed for the field. · Persian / RTL · Static web</sub></p>
