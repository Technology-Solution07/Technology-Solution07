# Hi, I'm Muhammad Fahd Esmael 👋

**Founder of [Cameron4U](https://cameron4u.com) · AI-native product builder**

Based in Malaysia. I turn a business idea into a live product, from website and mobile app to payments, admin and operations, by directing AI coding tools the way a tech lead directs a team.

---

## 🍓 Cameron4U: homestays and motorbike rentals in Cameron Highlands

[cameron4u.com](https://cameron4u.com) · [Google Play](https://play.google.com/store/apps/details?id=my.cameron4u.app) · App Store (coming soon)

A live marketplace where local **homestay owners and motorbike shops** list their places and bikes, and **customers search, book and pay in full** inside the app or on the website. One account can both book and rent out, with a switch into vendor mode.

<p>
  <img src="images/explore.jpg" width="240" alt="Explore: homestays and motorbikes in Cameron Highlands">
  <img src="images/homestay.jpg" width="240" alt="Homestay page with photos, amenities and the full price">
  <img src="images/motorbike.jpg" width="240" alt="Motorbike rental by 6 hours, 12 hours or days">
</p>

**Built solo with an AI pair programmer, from the first commit (Oct 2026) to launch (Nov 2026).** Android app live since 28 Nov 2026.

### What it does

- **Customers:** search by area and dates, book homestays or motorbikes (6 h / 12 h / days), pay online by FPX, chat with the host, and cancel with clear refund rules.
- **Vendors:** listings with photos and calendars (iCal sync with other booking sites), instant or request-to-book, bookings, deposits, earnings and payouts.
- **Admin:** approves vendors and listings, handles complaints and deposit claims, pays vendors, and changes every fee and rule from a settings page, with no code change.
- **Berry, the WhatsApp assistant:** answers customers and vendors on WhatsApp with AI and hands the chat to the team when needed.
- **Info Cameron:** a free local directory (food, towing, workshops, clinics…) ordered by what people open most.
- **Bilingual:** English and Bahasa Melayu across the app and the website.

### 🤖 How I build: AI-assisted, human-led

I work with **Claude Code** as my engineering partner. The AI writes most of the code; I own everything around it:

- **Product & rules:** I decide what to build, write the specification and business rules (fees, refunds, payouts, deposits), and turn real customer and vendor feedback into changes.
- **Review & testing:** every change goes through automated tests, static analysis and my own testing on the website, Android and iPhone before it ships.
- **Shipping & operations:** releases, app store submissions (Google Play, App Store), payments setup, monitoring, costs and support for real users.
- **Speed:** from idea to a live, paid marketplace with web, admin, iOS and Android in about six weeks.

### Engineering highlights (what the system does under the hood)

- **Money done right:** amounts stored as integer cents, an append-only ledger with reversing entries, and all pricing, fees, refunds and payouts in one domain layer.
- **Tested:** 900+ automated tests (Pest), static analysis at PHPStan level 6, and code style checks before every release.
- **Swappable integrations:** payments, payouts, SMS OTP, OCR, e-mail, push and maps each sit behind an interface with a fake driver, so everything runs locally without real services.
- **Security:** encrypted vault for sensitive IDs and bank details, private documents behind short-lived signed links, admin two-factor login, and a Content Security Policy.
- **Real time and mobile:** live chat over WebSockets, push notifications, and over-the-air app updates.
- **Operations:** scheduled jobs (expiring unpaid orders, reminders, payouts, image resizing), error monitoring, and auto-deploy on every push.

---

## 🛠️ Tech stack

- **Backend & web:** PHP · Laravel · Livewire · Filament · MySQL · Tailwind CSS · Laravel Reverb (WebSockets)
- **Mobile:** React Native · Expo (EAS builds, OTA updates) · TypeScript · TanStack Query
- **Cloud & tools:** Laravel Cloud · Cloudflare · GitHub · Sentry · Pest · PHPStan
- **Integrations:** Billplz (FPX payments and payouts) · Claude API · WhatsApp Cloud API · Google Cloud Vision (OCR) · Google Maps · Firebase Cloud Messaging · Telegram Bot API

<p>
  <img src="https://img.shields.io/badge/Laravel-FF2D20?logo=laravel&logoColor=white" alt="Laravel">
  <img src="https://img.shields.io/badge/PHP-777BB4?logo=php&logoColor=white" alt="PHP">
  <img src="https://img.shields.io/badge/Livewire-4E56A6?logo=livewire&logoColor=white" alt="Livewire">
  <img src="https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white" alt="MySQL">
  <img src="https://img.shields.io/badge/React_Native-20232A?logo=react&logoColor=61DAFB" alt="React Native">
  <img src="https://img.shields.io/badge/Expo-000020?logo=expo&logoColor=white" alt="Expo">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white" alt="Tailwind CSS">
  <img src="https://img.shields.io/badge/Cloudflare-F38020?logo=cloudflare&logoColor=white" alt="Cloudflare">
</p>

---

## 📫 Contact

- Website: [cameron4u.com](https://cameron4u.com)
<!-- Add your LinkedIn or a work e-mail here if you want recruiters to reach you. -->

> The Cameron4U source code is private because it runs a live business. I'm happy to demo the product and walk through how it is built and run.
