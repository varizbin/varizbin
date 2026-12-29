<p align="center">
  <a href="https://varizbin.ir">
    <img src="./assets/banner.svg" alt="Varizbin — Automated Card-to-Card Payment Verification" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://varizbin.ir"><img src="https://img.shields.io/badge/Website-varizbin.ir-00C58A?style=flat-square" alt="Website" /></a>
  <a href="https://varizbin.ir/docs"><img src="https://img.shields.io/badge/Docs-API%20v1-18181B?style=flat-square" alt="API Docs" /></a>
  <a href="https://github.com/varizbin/varizbin-openapi"><img src="https://img.shields.io/badge/OpenAPI-3.1%20%2B%20Postman-FF6C37?style=flat-square" alt="OpenAPI & Postman" /></a>
  <a href="https://varizbin.ir/download"><img src="https://img.shields.io/badge/Android-Download%20APK-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android App" /></a>
  <a href="mailto:info@varizbin.ir"><img src="https://img.shields.io/badge/Support-info%40varizbin.ir-27272A?style=flat-square" alt="Support" /></a>
</p>

**Varizbin (واریزبین)** automates card-to-card payment verification for **Telegram & Bale bots** and quick payment links. Payments go **directly to the seller's bank card** with zero commission — SMS parsing happens locally on the seller's Android phone, and verified orders trigger signed **`X-Varizbin-Signature`** webhooks or long-polling responses.

---

## Official SDKs & API Specs

All SDKs are **zero-dependency**, **MIT-licensed**, support both **Webhook** and **Long Polling**, and include Telegram/Bale bot examples, framework integrations, and offline unit tests.

| Repository | Language / Spec | Version | CI Status | Key Examples |
|---|---|---|---|---|
| [varizbin/varizbin-php](https://github.com/varizbin/varizbin-php) | PHP 8.1+ | `v1.0.0` | [![CI](https://github.com/varizbin/varizbin-php/actions/workflows/ci.yml/badge.svg)](https://github.com/varizbin/varizbin-php/actions/workflows/ci.yml) | Raw Bot · Laravel Webhook · Nutgram |
| [varizbin/varizbin-node](https://github.com/varizbin/varizbin-node) | Node.js 18+ (ESM) | `v1.0.0` | [![CI](https://github.com/varizbin/varizbin-node/actions/workflows/ci.yml/badge.svg)](https://github.com/varizbin/varizbin-node/actions/workflows/ci.yml) | Raw Bot · grammY · Telegraf |
| [varizbin/varizbin-python](https://github.com/varizbin/varizbin-python) | Python 3.10+ | `v1.0.0` | [![CI](https://github.com/varizbin/varizbin-python/actions/workflows/ci.yml/badge.svg)](https://github.com/varizbin/varizbin-python/actions/workflows/ci.yml) | Raw Bot · aiogram v3 · python-telegram-bot |
| [varizbin/varizbin-go](https://github.com/varizbin/varizbin-go) | Go 1.21+ | `v1.0.0` | [![CI](https://github.com/varizbin/varizbin-go/actions/workflows/ci.yml/badge.svg)](https://github.com/varizbin/varizbin-go/actions/workflows/ci.yml) | Raw Bot · Webhook · Telebot v4 |
| [varizbin/varizbin-csharp](https://github.com/varizbin/varizbin-csharp) | C# / .NET 8+ | `v1.0.0` | [![CI](https://github.com/varizbin/varizbin-csharp/actions/workflows/ci.yml/badge.svg)](https://github.com/varizbin/varizbin-csharp/actions/workflows/ci.yml) | Raw Bot · ASP.NET Core · Telegram.Bot |
| [varizbin/varizbin-openapi](https://github.com/varizbin/varizbin-openapi) | OpenAPI 3.1 · Postman · Insomnia | `v1.0.0` | [![CI](https://github.com/varizbin/varizbin-openapi/actions/workflows/ci.yml/badge.svg)](https://github.com/varizbin/varizbin-openapi/actions/workflows/ci.yml) | HMAC Pre-request Script · All 5 Webhook Events |

---

## Core API Capabilities

- **HMAC-SHA256 Signing** with mandatory `X-Nonce` replay protection and `X-Content-SHA256` on receipt uploads
- **Unique Amount Matching** to disambiguate concurrent orders of the same base amount
- **Signed Webhooks** (`order.paid`, `order.manual_review`, `order.rejected`, `order.expired`, `order.canceled`) with `X-Varizbin-Signature`
- **Test Mode Sandbox** (`pk_test_*` / `sk_test_*`) with `POST /api/v1/orders/{id}/simulate-pay`
- **33+ Iranian Banks & Neobanks** supported locally on Android

---

## Quick Links

- **Website:** [https://varizbin.ir](https://varizbin.ir)
- **Developer Docs:** [https://varizbin.ir/docs](https://varizbin.ir/docs)
- **Guides:** [https://varizbin.ir/guides](https://varizbin.ir/guides)
- **Download Android App:** [https://varizbin.ir/download](https://varizbin.ir/download)
- **All SDKs Bundle (ZIP):** [https://varizbin.ir/downloads/varizbin-sdks.zip](https://varizbin.ir/downloads/varizbin-sdks.zip)
- **Support Email:** [info@varizbin.ir](mailto:info@varizbin.ir)

---

<p align="center" dir="rtl">
  <strong>واریزبین</strong> — تأیید خودکار پرداخت کارت‌به‌کارت برای ربات‌های تلگرام و بله · مستقیم به کارت فروشنده، صفر کارمزد
</p>
