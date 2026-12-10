<p align="center">
  <img src="AgroNexa AI_ Smarter Growing Futures.png"
       alt="AgroNexa AI Banner"
       width="100%">
</p>

<h1 align="center">🌱 AgroNexa AI</h1>

<h3 align="center">Intelligent Agricultural Advisory & Crop Health Platform</h3>

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=1000&color=16A34A&center=true&vCenter=true&width=850&lines=Smarter+Farming.+Healthier+Crops.;AI-Powered+Crop+Disease+Diagnosis;Weather-Aware+Spray+Advisory;Multilingual+Agricultural+Assistance" />

![Project](https://img.shields.io/badge/Project-AgroNexa%20AI-16A34A?style=for-the-badge)
![Domain](https://img.shields.io/badge/Domain-AI%20%7C%20Agriculture-228B22?style=for-the-badge)
![Frontend](https://img.shields.io/badge/Frontend-React%2019%20%7C%20TypeScript-3178C6?style=for-the-badge)
![Backend](https://img.shields.io/badge/Backend-Node.js%20%7C%20Express-339933?style=for-the-badge)

**Smarter Farming. Healthier Crops. Better Decisions.**

</div>

---

## 🌍 About AgroNexa AI

**AgroNexa AI** is a full-stack, multimodal agricultural decision-support platform inspired by the Smart India Hackathon problem statement **SIH25076**.

It is designed to help farmers diagnose crop health issues from photos, understand local microclimate conditions, evaluate weather conditions for spraying, access agricultural guidance in regional languages, and manage farm plots and advisory history.

The platform brings crop image analysis, live weather intelligence, weather-aware spray evaluation, multilingual assistance, and expert escalation into one mobile-first application.

### 🎯 Our Mission

To make reliable agricultural knowledge and practical, location-aware farming decision support more accessible to farmers.

---

## 🚨 Problems We Aim to Address

Farmers can face several connected challenges:

- Delayed identification of crop diseases and health problems.
- Weather conditions that make agricultural spraying ineffective or risky.
- Difficulty finding crop- and product-specific spray guidance.
- Limited access to trusted agricultural information in regional languages.
- Difficulty maintaining farm, crop, and advisory records.
- Need for access to agricultural experts when a field issue is complex.

## 💡 Our Solution

AgroNexa AI combines the following capabilities in a single platform:

1. Multimodal AI crop disease diagnosis from uploaded images.
2. Live weather and local microclimate intelligence.
3. Weather-aware spray condition evaluation using verified agricultural guidance.
4. Multilingual agricultural assistant with text and voice interaction.
5. Farm, crop, and advisory history management.
6. Escalation of complex field issues to KVK / PAU agricultural experts.

---

## ✨ Key Features

### 🌿 1. AI Crop Disease Diagnosis

Farmers can upload a crop leaf, stem, or fruit image for AI-assisted analysis.

The diagnosis workflow can return:

- Crop identification.
- Detected condition.
- Disease or condition severity.
- Estimated yield impact.
- Visible symptoms.
- Immediate crop protection guidance.
- Four structured action categories:
  - **Cultural:** practical cultivation and field-management actions.
  - **Biological:** biological control guidance.
  - **Chemical — Safety First:** safety-conscious guidance based on available verified information.
  - **Monitoring:** follow-up checks and observation steps.

**Supported image formats:** JPG, PNG, and WEBP.

**API endpoint:** `POST /api/diagnosis`

The frontend sends the image as Base64 together with its MIME type and optional crop, language, and location context. The Express backend uses the Google GenAI SDK and a structured JSON response schema to produce the diagnosis.

### 🌦️ 2. Live Weather & Microclimate Intelligence

AgroNexa AI uses browser geolocation and Open-Meteo weather services to provide location-aware weather information.

Weather information includes:

- Current temperature and feels-like temperature.
- Relative humidity.
- Wind speed and direction.
- Barometric pressure.
- Wet-bulb depression / Delta T.
- Seven-day agricultural forecast.
- Hourly forecast information.

The platform also calculates agricultural risk indicators:

| Risk indicator | What it helps assess |
|---|---|
| Fungal Disease Risk | Weather conditions associated with fungal disease pressure |
| Spray Suitability | Whether current weather conditions may be suitable for spraying |
| Rain & Wash-Off Risk | Potential for rainfall to affect a spray application |
| Crop Heat Stress | Potential heat-related stress conditions |

Farmers can use GPS-based location detection, city search, and Indian agricultural belt presets.

### 🧪 3. Weather-Aware Spray Advisory

The spray advisory evaluates current and forecast weather conditions in the context of the selected crop, product, and target pest.

**Evaluation inputs include:**

- Target crop.
- Farm location.
- Chemical / product.
- Target pest.
- Sustained wind and wind gusts.
- Wind direction.
- Relative humidity.
- Wet-bulb depression (Delta T).
- Ambient temperature.
- Product-specific rain-fast windows.
- Crop–product label restrictions.

The evaluation engine checks available information against verified **PAU Package of Practices, CIB&RC, and ICAR-IARI** guidance.

It returns one of four outcomes:

| Result | Meaning |
|---|---|
| `Conditions may be suitable.` | Available verified information indicates potentially suitable conditions. |
| `Review required.` | The conditions or guidance need additional review. |
| `Conditions are unsuitable.` | Available information indicates unsuitable conditions. |
| `Insufficient data.` | Required verified crop/product thresholds or weather information are unavailable. |

An expandable **“Why this decision?”** explanation provides a breakdown of the evaluation factors.

> **Safety first:** AgroNexa AI does not invent universal chemical thresholds or automatically recommend pesticide dosages. Product labels and official agricultural guidance must always be checked.

### 🤖 4. Multilingual Agricultural Assistant

The agricultural assistant supports text-based and voice-enabled interaction and is designed for regional-language accessibility.

The project documentation lists support for 12 Indian languages, including:

- English
- Hindi
- Punjabi
- Bengali
- Tamil
- Telugu
- Marathi
- Gujarati
- Kannada
- Malayalam
- Odia

The assistant uses a RAG-style agricultural knowledge reference workflow to provide answers with ICAR / PAU source citations.

### 👨‍🌾 5. Farm & Crop Management

Farmers can manage information about their agricultural activities, including:

- Farm plots.
- Cultivated crops and crop varieties.
- Crop growth stages.
- Crop health statuses.
- Farm-related records.

### 📚 6. Advisory History

The platform maintains advisory history so farmers can refer to previous diagnosis results and agricultural recommendations.

### 🧑‍🌾 7. Expert Escalation

Complex field issues can be escalated to KVK / PAU agricultural experts for further assistance.

---

## 🏗️ System Architecture

AgroNexa AI uses a React frontend, an Express + Vite server, a server-side Google GenAI integration, and external weather and geocoding services.

```mermaid
flowchart TD
    A["Farmer"] --> B["React 19 + TypeScript Interface"]

    B --> C["Farmer Dashboard"]
    B --> D["Crop Diagnosis"]
    B --> E["Live Weather"]
    B --> F["Spray Advisory"]
    B --> G["Agricultural Assistant"]
    B --> H["Farm & Crop Management"]

    D --> I["POST /api/diagnosis"]
    I --> J["Express Backend"]
    J --> K["Google GenAI SDK"]
    K --> L["Structured Diagnosis JSON"]
    L --> D

    E --> M["Browser Geolocation"]
    M --> N["Reverse Geocoding"]
    N --> O["Open-Meteo Weather API"]
    O --> P["Weather & Agricultural Risk Analysis"]

    F --> Q["Open-Meteo Geocoding"]
    Q --> R["Live Weather + Hourly Forecast"]
    R --> S["Delta T Calculation"]
    S --> T["PAU / CIB&RC Evaluation Engine"]
    T --> U["Spray Evaluation Result"]

    G --> V["Multilingual AI & RAG References"]
    H --> W["Farm, Crop & Advisory Records"]
```

## 🔄 How It Works


### 1. Crop Diagnosis Workflow

1. The farmer opens the Crop Diagnosis module.
2. A crop leaf, stem, or fruit image is uploaded.
3. The frontend validates the image MIME type and converts the image to Base64.
4. The frontend sends `imageBase64`, `mimeType`, `cropHint`, `language`, and `location` to `POST /api/diagnosis`.
5. The Express server invokes Google GenAI using the configured structured JSON response schema and agricultural system instructions.
6. The structured diagnosis is returned to the frontend.
7. The result is displayed and saved in the farmer's advisory history.

### 2. Weather-Aware Spray Advisory Workflow

1. The farmer selects the target crop, farm location, chemical/product, and target pest.
2. The application validates the required inputs.
3. The location is geocoded through the Open-Meteo Geocoding API.
4. Current weather and a 12-hour hourly forecast are retrieved through the Open-Meteo Forecast API.
5. Delta T is calculated using Stull's psychrometric formula.
6. The spray evaluation service checks six weather and product-related factors against available verified PAU / CIB&RC crop-product profiles.
7. The application displays the evaluation outcome and the **“Why this decision?”** breakdown.

### 3. Live Weather Workflow

1. The browser requests the farmer's location through the Geolocation API.
2. Reverse geocoding resolves the coordinates into a readable locality and state.
3. Open-Meteo provides current weather readings and seven-day daily/hourly forecasts.
4. The application calculates agricultural risk indicators.
5. Weather conditions and risk cards are displayed in the dashboard and weather view.

---

## 🛠️ Technology Stack

### Frontend

![React](https://img.shields.io/badge/React-19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)

- React 19
- TypeScript
- Vite 8
- Tailwind CSS v4
- Lucide React
- Motion

### Backend & AI

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google_GenAI-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white)

- Node.js
- Express 4
- TypeScript server executed with `tsx`
- Google GenAI SDK (`@google/genai`)
- dotenv

### External APIs & Location Services

- **Open-Meteo Forecast API:** current weather, hourly forecasts, and seven-day forecasts.
- **Open-Meteo Geocoding API:** converts village, town, and district names into coordinates.
- **BigDataCloud Reverse Geocoding API:** converts browser GPS coordinates into readable locality and state labels.
- **Browser Geolocation API:** obtains the user's current field coordinates, with browser permission.

---

## 📁 Project Structure

```text
agronexa-ai/
├── server.ts                          # Express + Vite server and diagnosis API
├── index.html                         # HTML entry point and OpenGraph metadata
├── metadata.json                      # App metadata and browser permissions
├── package.json                       # Scripts and dependencies
├── vite.config.ts                     # Vite + React + Tailwind configuration
├── .env.example                       # Environment variable template
├── public/                             # Static assets
└── src/
    ├── App.tsx                         # Main SPA router and layout shell
    ├── main.tsx                        # React root bootstrap
    ├── index.css                       # Tailwind CSS v4 entry
    ├── types/
    │   └── index.ts                    # Shared application interfaces
    ├── context/
    │   ├── AuthContext.tsx             # Farmer/expert session state
    │   ├── LanguageContext.tsx          # Language and translation context
    │   └── ToastContext.tsx             # Notification toast system
    ├── services/
    │   ├── diagnosisService.ts          # Crop diagnosis API client
    │   ├── geocodingService.ts          # Open-Meteo geocoding client
    │   ├── weatherService.ts            # Weather, GPS, Delta T, and risk models
    │   ├── sprayEvaluationService.ts    # PAU/CIB&RC spray evaluation engine
    │   ├── sprayService.ts              # Spray service exports
    │   ├── aiService.ts                 # Multilingual assistant service
    │   ├── ragService.ts                # ICAR/PAU knowledge references
    │   ├── cropService.ts               # Cultivated crop records
    │   ├── farmService.ts               # Farm plot records
    │   ├── expertService.ts             # Expert escalation tickets
    │   └── historyService.ts            # Advisory history tracking
    └── components/
        ├── dashboard/                   # Farmer dashboard
        ├── weather/                     # Weather view and forecasts
        ├── spray/                       # Spray advisory
        ├── diagnosis/                   # AI crop image diagnosis
        ├── assistant/                   # Agricultural assistant and voice
        ├── crops/                       # Crop management
        ├── farm/                        # Farm management
        ├── expert/                      # Expert consultation
        ├── history/                     # Advisory history
        ├── landing/                     # Product landing page
        ├── profile/                     # User profile and settings
        ├── admin/                       # Admin/knowledge overview
        ├── auth/                        # Login and role views
        ├── layout/                      # Navigation and top bar
        └── ui/                          # Reusable UI components
```

---

## 🚀 Getting Started

### Prerequisites

Before running the project, make sure you have:

- **Node.js 20 or later**
- **npm**
- A **Gemini API key** for AI crop image diagnosis

### 1. Clone the Repository

```bash
git clone https://github.com/ASHISHKUMAR235711/agronexa-ai.git
cd agronexa-ai
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Copy `.env.example` to `.env` and add your Gemini API key.

```bash
cp .env.example .env
```

Configure the values:

```env
GEMINI_API_KEY="YOUR_GEMINI_API_KEY"
APP_URL="http://localhost:3000"
```

Keep your API key private. Do not commit the `.env` file or expose the key in frontend code.

### 4. Start the Development Server

```bash
npm run dev
```

Open the application at:

```text
http://localhost:3000
```

### 5. Check and Build for Production

```bash
npm run lint
npm run build
```

---

## 🌱 Agricultural Safety & Responsible AI

AgroNexa AI is an AI-assisted agricultural decision-support platform for educational and advisory purposes. It is not a replacement for qualified agricultural experts or official product instructions.

- Do not treat AI diagnosis as a definitive laboratory diagnosis.
- Verify chemical use against the relevant **CIB&RC registered product label**.
- Follow the applicable **PAU / ICAR Package of Practices**.
- Check product-specific waiting periods, including the Pre-Harvest Interval (PHI).
- Consult the nearest **Krishi Vigyan Kendra (KVK)** agricultural officer when needed.
- Do not infer pesticide dosages from generic AI responses.
- If verified crop/product thresholds are unavailable, the spray evaluator should return **“Insufficient data.”**

---

## 📌 Project Information

| Field | Details |
|---|---|
| Project Name | AgroNexa AI |
| Inspiration | Smart India Hackathon agricultural problem statement |
| Problem Statement ID | SIH25076 |
| Domain | Agriculture and Artificial Intelligence |
| Application Type | Full-stack, multimodal agricultural decision-support platform |
| Status | In Development |

---

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Make your changes.
4. Run the available checks.
5. Submit a pull request.

```bash
git checkout -b feature/your-feature-name
git add .
git commit -m "Add: describe your feature"
git push origin feature/your-feature-name
```

---

<div align="center">

### 🌱 Smarter Farming. Healthier Crops. Better Decisions.

**AgroNexa AI — Smarter Growing Futures.**

<img src="https://capsule-render.vercel.app/api?type=waving&color=16A34A&height=120&section=footer" width="100%" />

</div>
