<h1 align="center">Minimal Portfolio</h1>

<p align="center">A recruiter-focused developer portfolio built around clarity, useful content and a minimal design.</p>

<p align="center">
  <img alt="React 19" src="https://img.shields.io/badge/React%2019-147E9B?style=flat-square&amp;logo=react&amp;logoColor=white" />
  <img alt="Vite" src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&amp;logo=vite&amp;logoColor=white" />
  <img alt="Tailwind CSS 4" src="https://img.shields.io/badge/Tailwind%20CSS%204-087E8B?style=flat-square&amp;logo=tailwindcss&amp;logoColor=white" />
  <img alt="React Router" src="https://img.shields.io/badge/React%20Router-CA4245?style=flat-square&amp;logo=reactrouter&amp;logoColor=white" />
</p>

<p align="center">
  <a href="https://minimal-portfolio-ten-chi.vercel.app/">Live demo</a> · <a href="#getting-started">Getting started</a> · <a href="https://github.com/RohanShrivastava08/Minimal-Portfolio/issues">Report an issue</a>
</p>

## Overview

A personal portfolio for Rohan Shrivastava, designed to make experience, selected work and technical skills easy to explore. The application prioritizes readable content, responsive navigation and a predictable assistant powered by local resume data.

## Key features

- Dedicated Home, Experience, Projects, Skills, Education, Volunteering and Contact routes.
- Responsive layout and light/dark theme support.
- Centralized resume data for consistent content.
- Rule-based portfolio assistant with no generative AI API dependency.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Application | React 19 · Vite 7 · JavaScript |
| UI | Tailwind CSS 4 · Lucide React |
| Navigation | React Router 7 |
| Assistant | Local rule-based logic |

## Architecture

```text
React Router → portfolio pages → centralized resume data → local assistant
```

## Getting started

### 1. Clone and install

Use a compatible Node.js version (Node.js 22.12+ recommended) and npm. The repository includes a package lockfile.

```bash
git clone https://github.com/RohanShrivastava08/Minimal-Portfolio.git
cd Minimal-Portfolio
npm ci
```

### 2. Configure the application

No external AI service or API key is required for the documented portfolio assistant.

Use Node.js 22.12 or newer for the Vite 7 toolchain. Update `src/data/resumeData.js` to customize portfolio content, and `src/config/features.js` to enable or disable the assistant.

### 3. Start the development server

```bash
npm run dev
```

Open `http://localhost:5173` (or the URL printed by the development server).

## Usage

1. Browse sections using the navigation.
2. Open the assistant to ask supported questions about the portfolio.
3. Customize the resume data and page content for your own local copy.

## Project structure

```text
src/App.jsx                 # Route definitions
src/layout/Layout.jsx       # Shared page layout
src/components/             # Navigation and shared UI
src/pages/                  # Portfolio pages
src/data/resumeData.js      # Portfolio content
src/ai/portfolioBrain.js    # Rule-based response logic
src/ai/AiAssistant.jsx      # Assistant interface
src/config/features.js     # Feature toggles
```

## Available scripts

| Command | Purpose |
| --- | --- |
| `npm run dev` | `vite` |
| `npm run build` | `vite build` |
| `npm run lint` | `eslint .` |
| `npm run preview` | `vite preview` |

## Notes and limitations

The assistant is rule-based and can answer only supported questions from its local data. It is not an LLM or a general-purpose chatbot.

## Contributing

Issues and pull requests with a clear description are welcome. For larger changes, please discuss the proposal first.

## Author

**Rohan Shrivastava** · [GitHub](https://github.com/RohanShrivastava08) · [Portfolio](https://minimal-portfolio-ten-chi.vercel.app/) · [Peerlist](https://peerlist.io/rohansh08)
