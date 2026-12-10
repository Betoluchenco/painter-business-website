# Professional painter · business website with customer area

**Live:** [rubenpintor.betoluchenco.es](https://rubenpintor.betoluchenco.es/) · **Portfolio:** [betoluchenco.es/home/en](https://betoluchenco.es/home/en/)

> 🔒 Source code is private (client project). This repository is a case study: what the product does and how it was built.

Sales website for a professional painter in Barcelona, built with one measurable goal: visitors should end up asking for a quote. The form is multi-step but works just the same with JavaScript turned off, because a customer with an old phone counts too. Anyone can create an account to follow each request and see the history of what was painted at their home — which product and when — exactly what is needed years later when it is time for a touch-up. Every request reaches the painter's phone on Telegram instantly. Reviews are verifiable: only people with a finished job in their name can leave one, and the painter can reply or hide them, but never edit or delete them.

| | | |
|---|---|---|
| ![Screenshot 1](img/01.webp) | ![Screenshot 2](img/02.webp) | ![Screenshot 3](img/03.webp) |

## Highlights

- **A form that never breaks** — Multi-step with JavaScript and single-page without it. All validation is repeated on the server: the browser side is convenience, not security.
- **Customer area** — Each customer sees where their quote stands and the history of jobs done at their home, without having to call and ask.
- **Instant phone alert** — Every request arrives on Telegram with all the details and the phone number as a call link: see the alert and call in one tap.
- **Genuinely verified reviews** — Only people with a finished job can review. Reviews can be answered or hidden, never edited or deleted, in line with consumer review regulations.
- **Locked down by design** — Content policy with a per-request nonce and no inline scripts, custom captcha on sign-up, per-IP limits and credentials kept out of the web root.
- **Account deletion that respects the books** — Deleting an account anonymises instead of erasing: personal data disappears and the service record, which is mandatory documentation, is kept.

## Stack

PHP 8 · MariaDB · strict CSP with nonces · Cloudflare Turnstile · Telegram Bot API · Brevo SMTP · CSRF tokens · DB rate limiting · GDPR

<details>
<summary><strong>🇪🇸 Español</strong></summary>

Web comercial para un pintor profesional en Barcelona: formulario multipaso que funciona sin JavaScript, área de clientes con historial de trabajos, aviso instantáneo por Telegram y reseñas verificadas.

El código es privado: este repositorio es la ficha del proyecto.
</details>

---
Built end to end by [Alberto](https://github.com/Betoluchenco) · [LinkedIn](https://www.linkedin.com/in/betoluchenco/)
