# Instagram Agent

## Goal

Instagram Agent helps creators and small businesses plan, write, and publish Instagram content with less manual work. It uses an OpenAI-compatible LLM for text, can generate images locally, and publishes to an Instagram Business or Creator account through the Facebook Graph API. It is for solo operators who want an always-on assistant they can run from a terminal, a web dashboard, or an HTTP API.

## Existing Features

- Content generation commands for chat, posts, captions, hashtags, and content strategies, with streaming output and optional reasoning display.

- FreeLLMAPI (OpenAI-compatible) integration with automatic model selection and flexible config from environment variables, `.env`, or `~/.config/instagram-agent/config.ini`.

- Facebook/Instagram OAuth flow (`auth`) with a callback page, long-lived token storage, account ID discovery, and 60-day token refresh.

- Direct publishing through the Instagram Content Publishing API: single image posts, carousels of 2–10 images, and Reels, with container polling and automatic caption generation.

- Dry-run mode to preview generated captions before publishing.

- Insights for a single media item and account-level metrics by period (day, week, days_28).

- Local text-to-image generation with MFlux (FLUX.1 on Apple Silicon) using prompt, seed, steps, size, and guidance options.

- Flask HTTP API and built-in HTML dashboard with `serve` mode (default port 21420), including OAuth connect, Generate, Publish, Image, and Insights tabs.

- Configurable OAuth redirect URI for reverse-proxy deployments.

## Next Steps

Features to build next to increase value and drive adoption:

1. **Scheduling and content calendar**: Add a publish queue with scheduled times and a calendar view. Creators can plan a week of posts and let the agent publish at the right time.

2. **Media asset library**: Let users upload images and videos, store them, and reuse them across posts. Instagram needs public media URLs, so add managed hosting or signed uploads to remove the manual URL step.

3. **Unified generate-to-publish flow**: Connect image generation, caption writing, and publishing in one dashboard flow with preview and approval. This shortens the path from idea to live post.

4. **Analytics history and reports**: Store insights over time, show growth trends and best posting times, and export CSV. This gives creators a reason to return daily.

5. **Brand voice and templates**: Save tone, hashtag sets, and recurring post templates per account. Agencies can keep a consistent voice across clients.

6. **Multi-account support**: Manage several Instagram accounts from one install with per-account tokens and settings. This fits agencies and multi-brand owners.

7. **Secure token storage and Docker packaging**: Move tokens to OS keychain or encrypted storage and ship a Docker image and service file. Easier installation and safer defaults will drive adoption.

8. **Tests and CI**: Add mocked tests for Graph API and LLM calls plus a CI workflow. This makes contributions and releases safer.
