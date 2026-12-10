![Hi, I'm Firdaus, a full-stack developer working with PHP and Laravel in Kelantan, Malaysia](./assets/banner.svg)

I'm a full-stack developer from Kelantan, Malaysia, mainly working with PHP and Laravel.

I've been developing business applications since 2024, including POS systems, inventory management and e-invoicing integrations. I also enjoy working with APIs, database design and building applications that can work offline.

## What I enjoy building

- **Systems that talk to each other:** APIs, access tokens, digital signatures and clear error messages
- **Databases that still make sense two years later:** schema design, query optimisation and keeping things maintainable
- **Apps that keep working when the Wi-Fi doesn't:** offline first, sync later

## Tools I reach for

![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![Livewire](https://img.shields.io/badge/Livewire-4E56A6?style=flat-square&logo=livewire&logoColor=white)
![Vue.js](https://img.shields.io/badge/Vue.js-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white)
![Inertia.js](https://img.shields.io/badge/Inertia.js-9553E9?style=flat-square&logo=inertia&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Pest](https://img.shields.io/badge/Pest-F28D1A?style=flat-square)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

## Things I've built

### 🧾 LHDN MyInvois Gateway
*A Laravel API gateway that connects business systems to LHDN MyInvois.*

![Animated diagram: your system sends invoice data to the gateway, which builds a UBL 2.1 document, signs it and submits it to LHDN MyInvois, then the validation result comes back to your system](./assets/gateway-flow.svg)

Client systems send plain invoice data. The gateway turns it into a UBL 2.1 document, signs it with the company's digital certificate and hands it to MyInvois. It handles every document type a business needs, from credit and debit notes to consolidated and self-billed invoices, and it can cancel documents, look up a buyer's TIN and fetch documents back. Each client has its own API key, LHDN tokens are reused until they expire, and every exchange is logged so nothing goes missing.

### 💍 i-Gold System
*The back office for gold and jewellery shops.*

i-Gold keeps track of a shop's gold and jewellery through stock takes, sales, trade-ins and buybacks, and issues the right e-invoice along the way, including self-billed invoices when the shop buys gold from a customer. One of my favourite parts is a small tool that pushes a single database change to every branch at once.

### 🗂️ MyIdea
*My personal planner, on the web and in my pocket.*

A home for ideas, tasks, milestones, personal rules and daily routines. The Android app, built with Flutter and SQLite, works completely offline. When it reconnects it syncs with the Laravel backend, and if the same item changed in both places, the newest edit wins.

> Most of what I've built lives in private repositories because it belongs to my employer and clients, so my contribution graph only shows part of the story.

## Fun fact

Before e-invoices, there were robots: I was champion (1st place) at a FIRA robotics competition during my diploma.

## Let's talk

📫 muhammadfirdausbinmohdazamli@gmail.com
