# Changelog

Every version is published as a GitHub release when a merge changes the version in `package.json` (`.github/workflows/auto-release.yml`). Add a `## <version>` section here in the same change.

## 0.1.0

First versioned release of Klik, a mobile-first AI camera that re-renders a photo through a configurable chain of image models.

- Capture from the device camera (front or back) or upload.
- Seven style controls: style mode, aesthetic, colour grade, camera simulation, texture, ambience and resolution.
- Provider chain with drag-to-reorder priority: Google Gemini, OpenAI gpt-image-1, xAI Grok, fal.ai Flux, then a local WebGL filter pipeline that works with no API key.
- The result shows which provider rendered it; before/after slider and one-tap download.
- Email and password sign-in through Supabase, with per-user encrypted key storage.
