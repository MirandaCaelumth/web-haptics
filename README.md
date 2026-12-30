# WebHaptics

Haptic feedback for the mobile web. Supports React, Vue, and Svelte.

## Installation

```sh
npm i web-haptics
```

## Usage

```tsx
import { useWebHaptics } from "web-haptics/react";

function App() {
  const { trigger } = useWebHaptics();

  return <button onClick={() => trigger("success")}>Tap me</button>;
}
```

See the [package README](packages/web-haptics/README.md) for Vue, Svelte, and vanilla examples.

# Contributing

## Install dependencies

```sh
pnpm install:all
```

## Dev/Watch Library and Example

```sh
pnpm dev
```

## Build Library

```sh
pnpm build
```

## Found this useful?

Follow me on [Twitter](https://twitter.com/lochieaxon).

## Other projects

You might also like:

- [Torph](https://torph.lochie.me) - Dependency-free animated text component.
- [easing.dev](https://easing.dev) - Easily create custom easing graphs.

# Acknowledgements

- Special thanks to [Alex](https://x.com/alexvanderzon) for assistance with the site design.


## CSRF Protection

web-haptics enables CSRF protection by default.

### How it works
- Double Submit Cookie pattern
- Cookie `XSRF-TOKEN` set on first GET
- Must send `X-XSRF-TOKEN` header on all mutating requests
- Automatic in Angular/React with axios/fetch interceptors

### Exempt paths (safe)
```yaml
repo:
  security:
    csrf:
      exempt-paths:
        - /api/auth/login
        - /api/auth/refresh
        - /actuator/health
```

### Disable CSRF for pure API sites
If you use only bearer tokens (no cookies), CSRF is not needed and can be disabled.


## 🙏 Acknowledgements
Thanks to these awesome open-source projects:
- https://github.com/xxx/xxx
- https://github.com/xxx/xxx
## 📄 License
![License-MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
[MIT](https://opensource.org/licenses/MIT)


## ⚠️ Disclaimer
This repo is for technical research only.
Users must obey local laws and website terms of service.
Illegal usage is prohibited. All liabilities belong to users.
## 📌 Feedback
Report bugs via https://github.com/MirandaCaelumth/web-haptics/issues
## 📄 License
![License-MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
[MIT](https://opensource.org/licenses/MIT)


## Code Style

web-haptics follows standard code style conventions:

- **Java**: Google Java Format (enforced by `spotless`)
- **Kotlin**: ktlint with `.editorconfig`
- **SQL**: Uppercase keywords, 2-space indent, trailing commas

### Check & Fix
```bash
# Check style
./mvnw spotless:check

# Auto-fix
./mvnw spotless:apply

# Static analysis
./mvnw checkstyle:check pmd:check spotbugs:check
```
