# USTP CI/CD Tetris

[![Build](https://github.com/imprint6/ustp-cicd-ws2026/actions/workflows/build.yml/badge.svg?event=push)](https://github.com/imprint6/ustp-cicd-ws2026/actions/workflows/build.yml)
[![Publish](https://github.com/imprint6/ustp-cicd-ws2026/actions/workflows/publish.yml/badge.svg)](https://github.com/imprint6/ustp-cicd-ws2026/actions/workflows/publish.yml)
[![Release](https://github.com/imprint6/ustp-cicd-ws2026/actions/workflows/release.yml/badge.svg)](https://github.com/imprint6/ustp-cicd-ws2026/actions/workflows/release.yml)
[![Spellcheck](https://github.com/imprint6/ustp-cicd-ws2026/actions/workflows/spellcheck.yml/badge.svg)](https://github.com/imprint6/ustp-cicd-ws2026/actions/workflows/spellcheck.yml)
[![Coverage](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/imprint6/ustp-cicd-ws2026/badges/coverage-badge.json)](https://github.com/imprint6/ustp-cicd-ws2026/actions/workflows/build.yml)

A browser-based Tetris web application built with TypeScript and Vite.

## Live Demo

Play the latest published version on GitHub Pages:
[https://imprint6.github.io/ustp-cicd-ws2026/](https://imprint6.github.io/ustp-cicd-ws2026/)

## Local Development

### Prerequisites

- Node.js (version 22 or newer)
- npm

### Install Dependencies

```bash
npm install
```

### Run Development Server

```bash
npm run dev
```

### Build Application

Compiles TypeScript and creates the production bundle in `dist/`:

```bash
npm run build
```

Preview the production build locally:

```bash
npm run preview
```

### Run Unit Tests

Run the test suite once:

```bash
npm test
```

Run unit tests with code coverage report:

```bash
npm run test:coverage
```