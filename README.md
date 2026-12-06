<p align="center">
  <img src="AgroNexa AI_ Smarter Growing Futures.png"
       alt="AgroNexa AI Banner"
       width="100%">
</p>

# 🌱 AgroNexa AI
### Multimodal Crop Diagnostics & RAG-Based Digital Agricultural Advisory System

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=1000&color=16A34A&center=true&vCenter=true&width=850&lines=Smart+Agriculture+Powered+by+AI;Gemini+Vision+Crop+Disease+Diagnosis;Verified+ICAR+%26+PAU+Advisory+Knowledge;Voice+%7C+Text+%7C+Image+%7C+Live+Weather" />

![Project](https://img.shields.io/badge/Project-AgroNexa%20AI-16A34A?style=for-the-badge)
![React](https://img.shields.io/badge/React-19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-5+-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Express](https://img.shields.io/badge/Express-4-000000?style=for-the-badge&logo=express&logoColor=white)
![Gemini AI](https://img.shields.io/badge/Google-Gemini%20AI-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white)

**Growing a Smarter Agricultural Future Through Artificial Intelligence.**

</div>

---

## 🌍 About the Project

**AgroNexa AI** is a full-stack multimodal agricultural advisory and crop health web application inspired by **Smart India Hackathon 2025 (SIH25076)**.

It brings together **Google Gemini multimodal vision**, a **verified agronomy citation registry (ICAR / PAU / IARI / MoA&FW)**, **live Open-Meteo weather & geocoding intelligence**, **spray suitability evaluation**, and **11-language regional UI & voice support** in a single React + TypeScript + Express platform.

### 🎯 Our Mission

To make reliable agricultural knowledge, crop disease triage, and weather-aware field guidance accessible to every farmer in their preferred language.

---

## 🚨 Problem Statement

Farmers face several challenges in modern agriculture:

- Difficulty identifying crop diseases, pest damage, and nutrient deficiencies at an early stage.
- Limited access to verified fertilizer, crop protection, and spraying protocols.
- Lack of weather-aware spraying and irrigation guidance (wind drift, rain wash-off, evaporation risk).
- Language barriers when accessing technical agricultural resources.
- Limited access to agricultural extension officers and Krishi Vigyan Kendra (KVK) specialists.
- Generic AI answers that lack verified institutional citations or safety guardrails.

---

## 💡 Implemented Features & Capabilities

### 🌿 1. AI Crop Disease Diagnosis (`POST /api/diagnosis`)
- Upload crop, leaf, stem, or field images (`.jpg`, `.png`, `.webp`), with optional crop hints and regional context.
- Client-side image resizing and JPEG compression (up to `1280px`) via HTML5 Canvas (`src/services/diagnosisService.ts`) before upload.
- Server-side multimodal analysis powered by **Google Gemini (`@google/genai`)** with structured JSON schema output (`server.ts`) returning:
  - Plant/crop verification (`isPlantImage`) and crop identification (common + scientific name)
  - Detected condition, confidence percentage, severity (`Healthy`, `Mild`, `Moderate`, `Severe`), yield impact estimate, and recommended action window
  - Observed visual symptoms, immediate **Protection Guide**, long-term prevention tips, and **4 structured Next Step cards** (`Cultural`, `Biological`, `Chemical (Safety First)`, `Monitoring`)
  - Matched verified ICAR/PAU citations and mandatory KVK safety disclaimer

### 🤖 2. RAG-Backed Agricultural Assistant & Citation Registry
- Interactive advisory chat (`AgriculturalAssistant.tsx`) backed by `src/services/aiService.ts` and `src/services/ragService.ts`.
- Matches farmer queries against verified Indian agronomy references (`VERIFIED_RAG_SOURCES`), including:
  - **Punjab Agricultural University (PAU)** — Wheat Yellow Rust & Rabi Package of Practices
  - **ICAR-NRRI** — Integrated Management of Rice Blast & Sheath Blight
  - **IARI, New Delhi** — Standard Operating Procedures for Chemical & Bio-pesticide Spraying
  - **ICAR-CICR** — Cotton Leaf Curl Virus (CLCuV) & Whitefly Management
  - **ICAR-IIVR** — Early Blight of Tomato Diagnostics
  - **MoA&FW** — PMKSY Micro-Irrigation Guidelines
- Inspectable citation details via `SourceDetailModal.tsx`, confidence scoring, and low-confidence expert escalation flags.

### 🎙️ 3. Multilingual UI & Browser Voice Interaction
- **11 supported Indian & global languages** in `src/context/LanguageContext.tsx`: English, Punjabi, Hindi, Bengali, Tamil, Telugu, Marathi, Gujarati, Kannada, Malayalam, and Odia.
- Hands-free voice query capture via the browser **Web Speech API** (`SpeechRecognition` / `webkitSpeechRecognition` in `VoiceInterfaceModal.tsx`) mapped to regional BCP-47 tags (e.g., `pa-IN`, `hi-IN`, `en-IN`).

### 🌦️ 4. Live Weather Intelligence & Spray Advisory
- **Live Weather & Climate Dashboard** (`WeatherView.tsx`, `src/services/weatherService.ts`):
  - Real-time weather and 7-day forecasts fetched from the **Open-Meteo Forecast API** (`api.open-meteo.com`).
  - Automatic GPS location detection via the browser **Geolocation API** paired with **BigDataCloud Reverse Geocoding** (`api.bigdatacloud.net`), plus preset Indian agricultural belts (Jalandhar, Ludhiana, Karnal, Bathinda, Nagpur, Pune).
  - Computed agronomic risk indicators: Fungal Disease Risk, Rain Wash-Off Risk, Crop Heat Stress, Humidity Risk, and Spray Suitability.
- **Weather-Aware Spray Advisory** (`SprayAdvisory.tsx`, `src/services/sprayEvaluationService.ts`, `src/services/geocodingService.ts`):
  - Resolves custom farm town/city/district queries using the **Open-Meteo Geocoding API**.
  - Evaluates 12-hour hourly spray windows against crop- and product-specific thresholds (wind speed, wind gusts, thermal inversion calm-wind checks, rain-fast window probability, ambient temperature, relative humidity, and **wet-bulb depression / Delta T** calculated using Stull's 2011 empirical formula).
  - Strictly enforces safety-first guidance (no pesticide dosage prescriptions; advises verifying statutory labels and consulting local KVK officers).

### 👨‍🌾 5. Farm Operations, History & Expert Escalation
- **Farmer Dashboard** (`FarmerDashboard.tsx`) with quick multimodal actions and live weather overview.
- **My Crops & Farm Management** (`MyCropsView.tsx`, `FarmManagementView.tsx`) with `localStorage` persistence for crop plots, soil types, irrigation methods, and growth stages.
- **Advisory History & Expert Consultation** (`AdvisoryHistoryView.tsx`, `ExpertConsultationView.tsx`) for reviewing past diagnoses and escalating unresolved cases to agricultural experts.
- **Role-Based Demo Mode & Admin View** (`AuthContext.tsx`, `AuthView.tsx`, `AdminDashboardView.tsx`, `ProfileSettingsView.tsx`) supporting Farmer, Expert, and Admin personas.

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    A["Farmer / User Browser"] --> B["React 19 + TypeScript + Vite SPA"]

    B --> C["Multimodal Inputs"]
    C --> D["Crop Photo Upload (Canvas Resize)"]
    C --> E["Voice Query (Web Speech API)"]
    C --> F["Text Query & Farm Context"]

    D --> G["Express Backend (POST /api/diagnosis)"]
    G --> H["Google Gemini API (@google/genai)"]
    H --> I["Structured JSON Diagnosis + Safety Disclaimer"]

    E --> J["AI Advisory & RAG Matcher"]
    F --> J
    J --> K["Verified ICAR / PAU / IARI Citations"]

    B --> L["Geolocation + Open-Meteo Geocoding & Weather APIs"]
    L --> M["Delta-T & Spray Suitability Engine"]

    I --> N["Farmer Dashboard, History & Expert Escalation"]
    K --> N
    M --> N
```

---

## 🛠️ Technology Stack (Actual Implementation)

### Frontend
![React](https://img.shields.io/badge/React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite_8-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS_v4-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)

- **UI & Animation**: `react` `^19.0.1`, `react-dom` `^19.0.1`, `tailwindcss` `^4.3.3` (`@tailwindcss/vite`), `lucide-react` `^0.546.0`, `motion` `^12.23.24`
- **Browser APIs**: Web Speech API (`SpeechRecognition`), Geolocation API, HTML5 Canvas, `localStorage`

### Backend & Tooling
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express_4-000000?style=for-the-badge&logo=express&logoColor=white)
![Bun](https://img.shields.io/badge/Bun-000000?style=for-the-badge&logo=bun&logoColor=white)

- **Server & Runtime**: `express` `^4.21.2`, `tsx` `^4.21.0`, `dotenv` `^17.2.3`, `esbuild` `^0.25.0`, `bun.lock`

### AI, Weather & Geospatial APIs
![Google Gemini](https://img.shields.io/badge/Google_GenAI_SDK-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white)
![Open-Meteo](https://img.shields.io/badge/Open--Meteo_API-FF7A00?style=for-the-badge)

- **Multimodal Vision AI**: `@google/genai` (`^3.6.1`) running server-side in `server.ts`
- **Weather & Geocoding**: Open-Meteo Forecast API, Open-Meteo Geocoding API, BigDataCloud Reverse Geocoding API

---

## 📁 Project Structure

```text
AgroNexa-Ai-main/
├── public/
│   └── assets/aistudio/              # Static visual assets
├── src/
│   ├── components/
│   │   ├── admin/                    # AdminDashboardView.tsx
│   │   ├── assistant/                # AgriculturalAssistant.tsx
│   │   ├── auth/                     # AuthView.tsx
│   │   ├── crops/                    # MyCropsView.tsx
│   │   ├── dashboard/                # FarmerDashboard.tsx
│   │   ├── diagnosis/                # CropDiagnosis.tsx
│   │   ├── expert/                   # ExpertConsultationView.tsx
│   │   ├── farm/                     # FarmManagementView.tsx
│   │   ├── history/                  # AdvisoryHistoryView.tsx
│   │   ├── landing/                  # LandingPage.tsx
│   │   ├── layout/                   # AppLayout, Navbar, Sidebar, MobileBottomNav
│   │   ├── profile/                  # ProfileSettingsView.tsx
│   │   ├── spray/                    # SprayAdvisory.tsx
│   │   ├── ui/                       # VoiceInterfaceModal, SourceDetailModal
│   │   └── weather/                  # WeatherView.tsx
│   ├── context/                      # AuthContext, LanguageContext, ToastContext
│   ├── services/                     # aiService, cropService, diagnosisService,
│   │                                 # expertService, farmService, geocodingService,
│   │                                 # historyService, ragService, sprayService,
│   │                                 # sprayEvaluationService, weatherService
│   ├── types/                        # Shared TypeScript interfaces (index.ts)
│   ├── App.tsx
│   ├── main.tsx
│   └── index.css
├── server.ts                         # Express server + /api/diagnosis + Vite middleware
├── index.html                        # HTML entry point & Google Fonts
├── metadata.json                     # App permissions (camera, mic, geolocation)
├── package.json                      # Dependencies & scripts
├── tsconfig.json                     # TypeScript configuration
├── vite.config.ts                    # Vite + React + Tailwind v4 configuration
├── bun.lock                          # Bun lockfile
├── .env.example                      # Environment variable template
└── README.md
```

---

## 🚀 Getting Started

### 1. Prerequisites
- **Node.js** (v20+ recommended) or **Bun**
- A **Google Gemini API Key** (`GEMINI_API_KEY`) for live crop image diagnosis (`/api/diagnosis`)

### 2. Install Dependencies
```bash
npm install
# or
bun install
```

### 3. Configure Environment Variables
Copy `.env.example` to `.env` and set your Gemini API key:
```bash
cp .env.example .env
```

```env
GEMINI_API_KEY="YOUR_GEMINI_API_KEY"
APP_URL="http://localhost:3000"
```

### 4. Run in Development
```bash
npm run dev
```
This starts `server.ts` via `tsx`, mounting Vite in middleware mode on `http://localhost:3000`.

### 5. Typecheck & Production Build
```bash
npm run lint     # Runs tsc --noEmit
npm run build    # Builds frontend assets into dist/
NODE_ENV=production npm start
```

---

## 🔐 Responsible AI & Agronomic Safety

AgroNexa AI is designed as an agricultural decision-support platform, not a replacement for qualified agricultural experts:

- Crop diagnosis outputs explicitly state prediction confidence and advise verifying treatments with local **Krishi Vigyan Kendra (KVK)** or extension specialists.
- Spray suitability evaluations never prescribe pesticide dosages and highlight label compliance, drift thresholds, and rain-fast intervals.
- All RAG citations point to documented ICAR, PAU, IARI, CICR, IIVR, or MoA&FW reference identifiers.
- Note: The chat assistant (`aiService.ts`) currently uses a curated client-side knowledge base and `localStorage` for demo persistence, while crop image diagnosis (`POST /api/diagnosis`) and weather/geocoding features make live API calls.

---

## 🔮 Future Scope

- Connect the conversational assistant (`aiService.ts`) directly to live server-side Gemini + vector embedding retrieval over full ICAR/SAU PDF bulletins.
- Persistent backend database storage (replacing `localStorage` demo persistence) for multi-device farmer profiles, crop logs, and expert escalation tickets.
- Offline-first PWA support for low-connectivity rural regions.
- Soil health card & satellite NDVI integration.

---

## 🤝 Contributing

Contributions are welcome!

1. Fork this repository.
2. Create a feature branch: `git checkout -b feature/your-feature-name`
3. Commit your changes: `git commit -m "Add: describe your feature"`
4. Push to your branch: `git push origin feature/your-feature-name`
5. Submit a pull request.

---

## 📌 Project Information

| Field | Details |
|---|---|
| Project Name | AgroNexa AI |
| Source | Smart India Hackathon 2025 |
| Problem Statement ID | SIH25076 |
| Domain | Agriculture and Artificial Intelligence |
| Project Category | Multimodal AI / Generative AI |
| Status | Active Development (Web Prototype) |

---

## 👨‍💻 Development Team

**AgroNexa AI Development Team**

Building intelligent agricultural solutions through Multimodal AI, Web Engineering, and Verified Agronomy Data.

---

<div align="center">

### 🌱 Technology for Farmers. Intelligence for Agriculture.

**AgroNexa AI — Growing a Smarter Agricultural Future.**

<img src="https://capsule-render.vercel.app/api?type=waving&color=16A34A&height=120&section=footer" width="100%" />

</div>
