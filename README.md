[Facebook Poster](https://apify.com/viralanalyzer/facebook-poster?fpr=data)

# Facebook Page Poster — Auto-Post via Browser Automation — $0.35/post

> English | Portugues

Post images, videos, and text to Facebook Pages via browser automation (Playwright + stealth). Full account control: post, manage page, reply comments.

---

## Features

| Feature | Description |
| --- | --- |
| **Image Posts** | JPG, PNG, WEBP via URL or base64 |
| **Video Posts** | MP4 via URL download + upload |
| **Text Posts** | Plain text posts to Page feed |
| **Captions** | Unlimited characters with hashtags |
| **Stealth Mode** | Chrome fingerprint, WebGL spoof, webdriver removal |
| **Residential Proxy** | Apify residential network — avoids IP blocks |
| **Session Persistence** | Cookies saved in KV Store (7-day TTL) |
| **Dry Run** | Test without posting — screenshot proof |

## Pricing

| Usage | Cost |
| --- | --- |
| 1 post | $0.35 |
| Trial | 1 free post per run |

Pay-per-event: you only pay for successfully shared posts.

## Input Parameters

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `username` | string | Yes* | Facebook email or phone |
| `password` | string | Yes* | Facebook password |
| `cookies` | string | Yes* | Browser cookies JSON (skip login) |
| `pageUrl` | string | No | Facebook Page URL to post to |
| `caption` | string | No | Post text/message |
| `hashtags` | array | No | Hashtags to append |
| `imageUrl` | string | No | Image URL to post |
| `imageBase64` | string | No | Base64-encoded image |
| `videoUrl` | string | No | Video URL (MP4) |
| `proxyCountry` | string | No | Proxy country (default: US) |
| `dryRun` | boolean | No | Test mode — fill form but don't post |

*Either username+password or cookies required.

## Output

```
{
    "success": true,
    "platform": "facebook",
    "caption": "First 100 chars...",
    "proof": { "screenshotKey": "proof-facebook-post-2026-04-09" }
}
```

## LGPD / Privacy

- Credentials: `isSecret: true` — encrypted by Apify, never in logs
- Cookies: KV Store with 7-day TTL — auto-expire
- No third-party data accessed — posts to your own Page only

---

## Portugues

Poste imagens, videos e texto em Paginas do Facebook via automacao de navegador. Controle total da conta: postar, gerenciar pagina, responder comentarios.

| Uso | Custo |
| --- | --- |
| 1 post | $0.35 |
| Trial | 1 post gratis por run |

**Funcionalidades**: Imagens, videos, texto, hashtags, stealth mode, proxy residencial, persistencia de sessao, modo dry-run.

**Privacidade (LGPD)**: Credenciais criptografadas (`isSecret`), cookies com TTL de 7 dias, nenhum dado de terceiros acessado.