<p align="center">
  <a href="https://angular2-hn.firebaseapp.com">
    <img alt="Angular HN" title="Angular HN" src="http://i.imgur.com/J303pQ4.png" width="150">
  </a>
</p>

<p align="center">
  A progressive Hacker News client built with Angular
</p>

<p align="center">
  <a href="https://angular2-hn.firebaseapp.com">View App</a>
</p>

<p align="center">
  <a href="/CONTRIBUTING.md"><img alt="PRs Welcome" src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg"></a>
  <a href="https://travis-ci.org/housseindjirdeh/angular2-hn"><img alt="Build Status" src="https://travis-ci.org/housseindjirdeh/angular2-hn.svg?branch=master"></a>
</p>

---

:zap: **Fast:** Service Worker App Shell + Dynamic Content model to achieve faster load times with and without a network.

:iphone: **Responsive:** Completely responsive UI that can be installed to your mobile home screen to provide a native feel.

:rocket: **Progressive:** [Lighthouse](https://github.com/GoogleChrome/lighthouse) score of 87/100.

<p align="center">
  <img src = "http://i.imgur.com/fzJzLFO.png" width=500>
</p>

## Table of Contents

- [Mobile Preview](#mobile-preview)
- [Laptop Preview](#laptop-preview)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
- [Available Scripts](#available-scripts)
- [Building for Production](#building-for-production)
- [Testing](#testing)
- [PWA Features](#pwa-features)
- [Themes](#themes)
- [Areas of Improvement](#areas-of-improvement)
- [Contributing](#contributing)
- [Contributors](#contributors)

## Mobile Preview

<p align="center">
  <img src = "http://i.imgur.com/ZloA1hn.gif">
</p>

## Laptop Preview

<p align="center">
  <img src = "http://i.imgur.com/MrKHaln.gif">
</p>

## Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (version 10.x or higher)
- **npm** (usually comes with Node.js)
- **Angular CLI** (optional but recommended): `npm install -g @angular/cli`

## Getting Started

### Installation

1. Clone the repository:
```bash
git clone https://github.com/Devin-Enterprise/angular2-hn.git
cd angular2-hn
```

2. Install dependencies:
```bash
npm install
```

### Development Server

Run the development server:
```bash
npm start
```

Navigate to `http://localhost:4200/`. The app will automatically reload if you change any source files.

**Note:** Service Worker features are only enabled in production builds, so offline functionality will not be available during development.

## Available Scripts

- `npm start` - Run the development server
- `npm run build` - Build the project for production
- `npm test` - Run unit tests with Karma
- `npm run lint` - Lint the codebase
- `npm run e2e` - Run end-to-end tests with Protractor

## Building for Production

Build the project:
```bash
npm run build
```

The build artifacts will be stored in the `dist/` directory. The production build includes:
- Ahead-of-Time (AOT) compilation
- Optimized and minified bundles
- Service worker generation for offline support
- Asset optimization

## Testing

### Unit Tests

Run unit tests with Karma:
```bash
npm test
```

### End-to-End Tests

Run e2e tests with Protractor:
```bash
npm run e2e
```

## PWA Features

This app is a Progressive Web App (PWA) with the following features:

### Service Worker

The app uses [Angular Service Worker](https://angular.io/guide/service-worker-intro) to provide offline support and faster load times. The service worker is automatically generated during the production build process and configured via `ngsw-config.json`.

**Features:**
- App shell caching for instant loading
- Dynamic content caching
- Offline fallback support

**Note:** Service Worker functionality is only available in production builds. To test service worker features locally, build the app for production and serve the `dist/` directory with a static file server.

### Web App Manifest

With Chromium-based browsers for Android (Chrome, Opera, etc.), this app includes a Web App Manifest that allows you to install it to your homescreen for a native app-like experience.

<p align="center">
  <img src = "http://i.imgur.com/1RaaNkr.png">
</p>

## Themes

Built-in theme engine!

Current themes:
* Default
* Night
* Black (AMOLED)

More to come!

## Areas of Improvement

- Realtime updating using the Firebase SDK (may need to add option to settings so service worker can still rely on REST endpoints)
- Server-side rendering

Feel free to send feedback on [twitter](https://twitter.com/hdjirdeh) or [file an issue](https://github.com/hdjirdeh/angular2-hn/issues/new)! Feature requests are always welcome.

## Contributing

Contributions are welcome! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for details on how to get started.

## Contributors

A million thanks to some awesome people :)

* [Ashwin Sureshkumar](https://github.com/ashwin-sureshkumar)
* [Mateusz](https://github.com/mateuszwitkowski)
* [Jordi Collell](https://github.com/jordic)
* [Ben Brooks](https://github.com/bbrks)
* [Zach Berger](https://github.com/zachberger)
* [blAck PR](https://github.com/blackpr)
* [Bram Borggreve](https://github.com/beeman)
* [Antonio Indrianjafy](https://github.com/Antogin)
* [Addy Osmani](https://github.com/addyosmani)
* [Majid Hajian](https://github.com/mhadaily)
* [Jeff Cross](https://github.com/jeffbcross)
* [Minko Gechev](https://github.com/mgechev)
