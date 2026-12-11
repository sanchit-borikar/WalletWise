# WalletWise

**Compare card rewards against a purchase, fees, and your own wallet.**

[![CI](https://github.com/sanchit-borikar/WalletWise/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/sanchit-borikar/WalletWise/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/sanchit-borikar/WalletWise)](LICENSE)
[![Top language](https://img.shields.io/github/languages/top/sanchit-borikar/WalletWise)](https://github.com/sanchit-borikar/WalletWise)
[![Last commit](https://img.shields.io/github/last-commit/sanchit-borikar/WalletWise)](https://github.com/sanchit-borikar/WalletWise/commits/main)

WalletWise is a React Native app for Indian credit card users. Its TypeScript engine ranks cards from a local catalogue and supports wallet, budget, purchase, and trip-planning flows. An optional Aura service adds an assistant; the core app can use its local engine without that service.

> **Status:** Personal project. This repository does not include a public hosted demo. Map and assistant features need their documented configuration.

## What it does

- Keeps a local wallet of cards and their reward details.
- Ranks eligible cards for a purchase using category, merchant, and fee information.
- Includes screens for budgets, card discovery, missed rewards, trips, learning topics, and location search.
- Provides an optional Node.js Aura API with a Groq-backed assistant and a local document index.

## Architecture

```mermaid
flowchart LR
  Person[Person] --> App[Expo / React Native app]
  App --> Engine[Local TypeScript engine]
  Engine --> Catalog[Card catalogue and reward rules]
  App --> Map[Location search service]
  App -. optional .-> Aura[Node.js Aura API]
  Aura --> LLM[Groq tool-calling model]
  Aura --> Index[Local card-document index]
```

The main app and ranking rules live in `src/`; the optional assistant service lives in `server/`. Map search uses the Mapbox token configured for the app.

## Run locally

Requirements: Node.js and npm. Install the dependencies from the repository root:

```sh
git clone https://github.com/sanchit-borikar/WalletWise.git
cd WalletWise
npm ci
cp .env.example .env
npm run start:expo
```

Set `EXPO_PUBLIC_MAPBOX_TOKEN` in `.env` for map search. Expo substitutes `EXPO_PUBLIC_*` values into the app bundle; never put private credentials in those variables.

To start the optional assistant service, follow [the server setup guide](server/README.md) and set its server-only values in `server/.env`. Do not copy server credentials into the mobile app's `.env`.

## Checks

```sh
npm run lint
npm test
```

The tests cover the local TypeScript engine and server safety behavior. The GitHub Actions workflow runs lint and tests on pushes and pull requests.

## Screenshots

<!-- Replace these paths with real captures before publishing. -->

![WalletWise home screen](docs/screenshots/walletwise-home.png)
<!-- Capture: Android emulator, 390x844 viewport, home tab showing the recommendation entry point; use the bundled sample data, no personal card data. -->

![WalletWise recommendation](docs/screenshots/walletwise-recommendation.png)
<!-- Capture: enter a sample merchant/category and show the ranked card result plus the fee/reward explanation. Blur any personal or account information. -->

## Engineering notes

The repository contains local ranking logic alongside an optional LLM-backed service. That split keeps the core decision path available without a model call, while the assistant has a separate server configuration.

**Personalize before publishing:** add one concrete challenge you personally solved and what you learned from it. The code alone cannot establish your individual learning story.

## Roadmap

- Add a reproducible demo dataset and screenshots that do not contain personal data.
- Add an end-to-end test for a card recommendation flow.
- Document how catalogue data is refreshed and reviewed.
- Publish the optional Aura service only after its environment variables and deployment limits are documented.

## License

MIT. See [LICENSE](LICENSE).

## Links

- [Source code](https://github.com/sanchit-borikar/WalletWise)
- [Issues](https://github.com/sanchit-borikar/WalletWise/issues)
