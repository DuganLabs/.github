## DuganLabs

An independent software studio. We build products on an open-source design system and ship every site from one public monorepo on Cloudflare.

### Products

| Product | What it is | Status |
|---|---|---|
| **[BaseNative](https://basenative.com)** | An open-source design system in plain HTML and CSS: 47 accessible components on native elements, light and dark, on a signal runtime under 10 KB gzip with no build step. | Open source, [on npm](https://www.npmjs.com/org/basenative) |
| **[Greenput](https://greenput.com)** | The operating system for trade contractors. Lead to payment in one platform, priced per delivered lead. | Private beta |
| **[PendingBusiness](https://pendingbusiness.com)** | A treasury operating system for one: float capture, last-responsible-moment payments and deterministic cash routing. | Private beta |
| **[T4BS](https://t4bs.com)** | A daily phrase puzzle. Pick a category, solve the hidden phrase. | Live |

### BaseNative

```sh
npm install @basenative/runtime @basenative/components
```

Apache-2.0. Components are templates, token sheets and view models you install, built on `<button>`, `<dialog>`, `<details>` and the popover API. Templates are data the runtime never evaluates, so generated UI runs under a strict CSP. [Source](https://github.com/DuganLabs/public/tree/main/apps/basenative-framework) · [npm](https://www.npmjs.com/org/basenative)

### How we build

Everything lives in **[DuganLabs/public](https://github.com/DuganLabs/public)**: one app per site, one set of [standards](https://github.com/DuganLabs/public/tree/main/standards), enforced in CI. Open source under [Apache-2.0](https://github.com/DuganLabs/public/blob/main/LICENSE).

- **One pipeline.** Nx builds only what changed, once. The same artifact goes to staging, then production, on Cloudflare Workers.
- **Accessible by default.** WCAG 2.2 AA is the bar for every page, in light and dark.
- **Fast and standard.** Baseline Widely available features only. Lighthouse targets of 95+ for performance, accessibility, best practices and SEO.
- **Secure by default.** Per-request CSP nonces, HSTS and strict headers on every site. Secrets stay in a vault, never in git, with secret scanning on every change.
- **Reviewed changes only.** `main` accepts pull requests with passing checks, nothing else.

### Sites

[duganlabs.com](https://duganlabs.com) · [basenative.com](https://basenative.com) · [greenput.com](https://greenput.com) · [pendingbusiness.com](https://pendingbusiness.com) · [t4bs.com](https://t4bs.com) · [boxsized.com](https://boxsized.com)
