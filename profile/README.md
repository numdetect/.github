# NumDetect

NumDetect offers 20 phone products and 5 email products. All 25 support file uploads. Single checks are available for 22 products.

[**Website**](https://numdetect.com) · [**API documentation**](https://numdetect.com/docs/) · [**Pricing**](https://numdetect.com/pricing/) · [**Get an API key**](https://dashboard.numdetect.com/register?utm_source=github&utm_medium=referral&utm_campaign=numdetect_profile)

## Official example repositories

Each repository has an OpenAPI contract, `product.json`, `llms.txt` and runnable clients in Python, Node.js, Go, Java, C#, PHP and Shell.

| Product guide | Input | Single checks | File checks |
|---|---|---|---|
| [WhatsApp](https://github.com/numdetect/whatsapp-number-checker-api) | Phone | `whatsapp`, `whatsapp_business`, `whatsapp_active`, `whatsapp_profile` | `whatsapp`, `whatsapp_business`, `whatsapp_active`, `whatsapp_profile` |
| [Telegram](https://github.com/numdetect/telegram-number-checker-api) | Phone | `telegram` | `telegram`, `telegram_active`, `telegram_profile` |
| [iMessage and RCS](https://github.com/numdetect/imessage-rcs-checker-api) | Phone | `imessage` | `imessage`, `rcs` |
| [Viber](https://github.com/numdetect/viber-number-checker-api) | Phone | `viber` | `viber` |
| [Zalo](https://github.com/numdetect/zalo-number-checker-api) | Phone | `zalo` | `zalo` |
| [Facebook](https://github.com/numdetect/facebook-account-checker-api) | Phone or email | `facebook`, `facebook_email` | `facebook`, `facebook_email` |
| [Instagram](https://github.com/numdetect/instagram-account-checker-api) | Phone or email | `instagram`, `instagram_email` | `instagram`, `instagram_email` |
| [Threads](https://github.com/numdetect/threads-account-checker-api) | Phone | `threads` | `threads` |
| [X](https://github.com/numdetect/x-account-checker-api) | Phone | `twitter` | `twitter` |
| [VK](https://github.com/numdetect/vk-account-checker-api) | Phone | `vk` | `vk` |
| [Apple](https://github.com/numdetect/apple-account-checker-api) | Phone or email | `apple`, `apple_email` | `apple`, `apple_email` |
| [Amazon](https://github.com/numdetect/amazon-account-checker-api) | Phone | `amazon` | `amazon` |
| [Microsoft](https://github.com/numdetect/microsoft-account-checker-api) | Phone | `microsoft` | `microsoft` |
| [Netflix](https://github.com/numdetect/netflix-account-checker-api) | Phone or email | `netflix`, `netflix_email` | `netflix`, `netflix_email` |
| [Spotify](https://github.com/numdetect/spotify-email-checker-api) | Email | `spotify_email` | `spotify_email` |

### Reading results and costs

- Telegram Activity, Telegram Profile and RCS are bulk only. iMessage supports single and bulk checks.
- Phone and email inputs belong in separate jobs. Upload a UTF-8 CSV or text file of up to 100 MB and 1,000,000 rows.
- Phone billing groups use country and product. Email lists have one group per product. The minimum charge covers 500 entries per group, or 1,000 for Telegram Profile. Smaller groups are accepted.
- A single check with an unknown or failed answer is free for that product. A completed bulk group includes unknown results in its charge. An unknown result cannot establish absence, identity or permission to contact someone.

[Product catalog](https://numdetect.com/products/) · [Pricing](https://numdetect.com/pricing/) · [API documentation](https://numdetect.com/docs/)

[Technical articles and discussions](https://github.com/numdetect/numdetect-resources)

*Last reviewed: 2026-12-14.*
