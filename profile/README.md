# NumDetect

See which apps a phone number or email address uses — WhatsApp, Telegram, Facebook and 20+ more — one at a time in real time, or as mixed-country bulk lists.

[**Website**](https://numdetect.com) · [**API documentation**](https://numdetect.com/docs/) · [**Pricing**](https://numdetect.com/pricing/) · [**Get an API key**](https://dashboard.numdetect.com/register?utm_source=github&utm_medium=referral&utm_campaign=numdetect_profile)

## Official example repositories

Each repository has an OpenAPI contract, `product.json`, `llms.txt` and runnable clients in Python, Node.js, Go, Java, C#, PHP and Shell.

| Repository | Product IDs | Checks |
|---|---|---|
| **[WhatsApp](https://github.com/numdetect/whatsapp-number-checker-api)** | `whatsapp`, `whatsapp_business`, `whatsapp_active`, `whatsapp_profile` | Single + bulk |
| **[Telegram](https://github.com/numdetect/telegram-number-checker-api)** | `telegram`, `telegram_active`, `telegram_profile` | Single + bulk |
| **[iMessage and RCS](https://github.com/numdetect/imessage-rcs-checker-api)** | `imessage`, `rcs` | Bulk only |
| **[Viber](https://github.com/numdetect/viber-number-checker-api)** | `viber` | Single + bulk |
| **[Zalo](https://github.com/numdetect/zalo-number-checker-api)** | `zalo` | Single + bulk |
| **[Facebook](https://github.com/numdetect/facebook-account-checker-api)** | `facebook`, `facebook_email` | Single + bulk |
| **[Instagram](https://github.com/numdetect/instagram-account-checker-api)** | `instagram`, `instagram_email` | Single + bulk |
| **[Threads](https://github.com/numdetect/threads-account-checker-api)** | `threads` | Single + bulk |
| **[X](https://github.com/numdetect/x-account-checker-api)** | `twitter` | Single + bulk |
| **[VK](https://github.com/numdetect/vk-account-checker-api)** | `vk` | Single + bulk |
| **[Apple](https://github.com/numdetect/apple-account-checker-api)** | `apple`, `apple_email` | Single + bulk |
| **[Amazon](https://github.com/numdetect/amazon-account-checker-api)** | `amazon` | Single + bulk |
| **[Microsoft](https://github.com/numdetect/microsoft-account-checker-api)** | `microsoft` | Single + bulk |
| **[Netflix](https://github.com/numdetect/netflix-account-checker-api)** | `netflix`, `netflix_email` | Single + bulk |
| **[Spotify](https://github.com/numdetect/spotify-email-checker-api)** | `spotify_email` | Single + bulk |
| [numdetect-resources](https://github.com/numdetect/numdetect-resources) | — | Technical notes, guides and announcements |

## How the API works

- Base URL `https://api.numdetect.com`, header `Authorization: Bearer <key>`. `GET /api/v1/products` lists what is on sale now.
- **Single:** `POST /api/v1/checks` with one phone number or email and several product IDs; answers come back in the response.
- **Bulk:** `POST /api/v1/bulk-jobs` uploads a CSV (mixed countries are grouped automatically); follow `GET /api/v1/bulk-jobs/{id}` or a webhook, then download one `result.csv`.

Prices are on the [pricing page](https://numdetect.com/pricing/); the repositories do not hard-code them.

*Last reviewed: 2026-11-30.*
