# Cloudflare Workers AI: model availability

**Checked:** 2026-12-02. Sources below are Cloudflare’s official documentation. This note records published platform facts; it does not test the GEM-Oppserve account or compare model quality.

## Adapter model status

- **Do not use `@cf/zai-org/glm-5.3-flash`.** Cloudflare’s November 5, 2026 notice says it stopped returning responses on November 20, 2026 (HTTP 410). Its model page still displays “Planned Deprecation,” so the dated deprecation notice is the stronger status source. ([deprecation notice](https://developers.cloudflare.com/changelog/post/2026-11-05-planned-model-deprecations/), [model page](https://developers.cloudflare.com/workers-ai/models/glm-5.3-flash/))
- **`@cf/zai-org/glm-4.7-flash`** remains a current catalog model and Cloudflare explicitly names it as available on Workers Free. Its model page lists zero data retention and current unit rates. ([Workers Free availability notice](https://developers.cloudflare.com/changelog/post/2026-07-28-models-require-workers-paid/), [model page](https://developers.cloudflare.com/workers-ai/models/glm-4.7-flash/))
- **`@cf/google/gemma-4-26b-a4b-it`** is also explicitly listed as available on Workers Free; the current model page lists zero data retention and current unit rates. ([Workers Free availability notice](https://developers.cloudflare.com/changelog/post/2026-07-28-models-require-workers-paid/), [model page](https://developers.cloudflare.com/workers-ai/models/gemma-4-26b-a4b-it/))

## Pricing and free allocation

Workers AI has a **10,000 neuron/day** free allocation, resetting daily at 00:00 UTC. Cloudflare lists **$0.011 per 1,000 neurons** above the free allocation on Workers Paid. Its pricing page says per-model pricing is now presented in model units while billing still uses neurons behind the scenes. ([Workers AI pricing](https://developers.cloudflare.com/workers-ai/platform/pricing/))

Current model-page token rates and approximate neuron equivalents, derived from that published neuron price:

| Model | Input / 1M tokens | Output / 1M tokens | Approx. neurons / 1M input, output |
| --- | ---: | ---: | ---: |
| GLM-4.7 Flash | $0.0605 | $0.40 | 5,500; 36,364 |
| Gemma 4 26B A4B IT | $0.10 | $0.30 | 9,091; 27,273 |

Rates are calculated as model-page USD/token rates divided by $0.011 per 1,000 neurons; neuron equivalents are rounded to the nearest whole neuron. They are planning estimates, not a separate Cloudflare neuron-rate table. ([GLM-4.7 Flash rates](https://developers.cloudflare.com/workers-ai/models/glm-4.7-flash/), [Gemma 4 rates](https://developers.cloudflare.com/workers-ai/models/gemma-4-26b-a4b-it/), [neuron pricing](https://developers.cloudflare.com/workers-ai/platform/pricing/))

## Retention and data handling

Cloudflare says standard Workers AI inference inputs and outputs are not retained after they are no longer needed to process the request and return its response, subject to stated legal, safety, and security exceptions. It says it does not train models on Workers AI customer content. It may retain operational metadata such as account/model identifiers, timestamps, sizes, token/neuron counts, latency, and status/error codes. Storage, application logs, AI Gateway logging/caching, and stateful or batch features may retain content under their own feature lifecycle. ([Workers AI data usage](https://developers.cloudflare.com/workers-ai/platform/data-usage/))

Both candidate model pages also carry a “Zero data retention” marker. This describes Cloudflare’s Workers AI handling; it does not override content that the application, a selected stateful feature, or a separately used third-party service stores. ([GLM-4.7 Flash](https://developers.cloudflare.com/workers-ai/models/glm-4.7-flash/), [Gemma 4](https://developers.cloudflare.com/workers-ai/models/gemma-4-26b-a4b-it/), [data usage details](https://developers.cloudflare.com/workers-ai/platform/data-usage/))

## Cardless eligibility and evaluation limits

Cloudflare’s public docs establish a Free neuron allocation and explicitly list GLM-4.7 Flash and Gemma 4 as Free-plan models. They do **not** establish whether this specific Cloudflare account can enable/use Workers AI without adding a card, or whether account-specific checks or onboarding conditions apply. The billing documentation describes payment methods for purchasing products/services, but that does not settle eligibility for this account’s Free-plan inference. Treat cardless setup as unverified until confirmed in the account. ([Free-plan availability](https://developers.cloudflare.com/changelog/post/2026-07-28-models-require-workers-paid/), [Workers AI pricing](https://developers.cloudflare.com/workers-ai/platform/pricing/), [billing profile requirements](https://developers.cloudflare.com/billing/get-started/create-billing-profile/))

These availability, price, and retention facts do not show which candidate extracts GEM opportunities more accurately or reliably. Keep both as evaluation candidates; choose a default only after representative evaluation. Recheck provider docs and actual account access before launch.
