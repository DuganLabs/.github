# DuganLabs

A small constellation of products, all built on the same open-source substrate.

## Open source

- **[BaseNative](https://github.com/DuganLabs/public/tree/main/apps/basenative-framework)** — signal-based web runtime + the meta-repo for our patterns. Auth, OG image rendering, virtual keyboard, admin tooling, shared lint/tsconfig, CLI scaffolding (`bn`). Everything we build for ourselves first lives here.
- **[T4BS](https://github.com/DuganLabs/public/tree/main/apps/t4bs-game)** — five-letter battle of bullshit. The flagship public showcase for what BaseNative enables. Live at [t4bs.com](https://t4bs.com).

## Proprietary

- **GreenPut** — building.
- **PendingBusiness** — building.
- **WarrenDugan** — personal site.

## Where the code lives

The open-source work is in one public monorepo, [DuganLabs/public](https://github.com/DuganLabs/public): BaseNative, T4BS and the shared deploy tooling and reusable workflows.

## Pattern

> Build it open in BaseNative. Consume it everywhere. No proprietary business logic leaks into the open layer.

Every infra concern (lint, tsconfig, CI/CD, deploy, secrets) is defined once, in BaseNative or the monorepo, and consumed by every project — open and proprietary alike.
