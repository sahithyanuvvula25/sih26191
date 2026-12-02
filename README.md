# SIH26191 – AI-Powered Disaster Risk & Relocation Planning Platform

An AI and GIS-based disaster management solution focused on identifying hazard-prone regions, assessing safe relocation locations, and supporting informed decisions for vulnerable habitations.

## Problem Statement

**SIH26191:** Intelligent Identification of Hazard-Based Red Zones, Carrying Capacity Assessment, and Immediate Relocation Needs for Vulnerable Habitations.

Disaster-prone regions require effective risk identification and relocation planning to protect vulnerable communities. This project explores how Artificial Intelligence and Geographic Information Systems can support disaster risk assessment and relocation decision-making.

## Project Objectives

- Identify hazard-prone geographical regions.
- Support disaster risk assessment through spatial data.
- Evaluate potential safe relocation locations.
- Assess the suitability and carrying capacity of relocation areas.
- Support prioritization of vulnerable habitations.
- Provide a centralized interface for disaster-related information and decision support.

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React 19, TypeScript |
| Development | Vite |
| Styling | Tailwind CSS |
| AI Integration | Google Gemini API |
| GIS & Mapping | Leaflet |
| Data Visualization | Recharts |
| Animations | Motion |
| Icons | Lucide React |

## Project Structure

```text
sih26191/
├── src/
├── .env.example
├── .gitignore
├── README.md
├── bun.lock
├── index.html
├── metadata.json
├── package-lock.json
├── package.json
├── tsconfig.json
└── vite.config.ts
```

## Getting Started

### Prerequisites

- Node.js
- npm
- Google Gemini API key (if required by the application)

### 1. Clone the Repository

```bash
git clone https://github.com/sahithyanuvvula25/sih26191.git
```

### 2. Navigate to the Project

```bash
cd sih26191
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env.local` file and configure the required environment variables.

```env
GEMINI_API_KEY=your_gemini_api_key
```

Never commit actual API keys or credentials to GitHub.

### 5. Run the Development Server

```bash
npm run dev
```

Open the local URL displayed in your terminal.

### 6. Build the Application

```bash
npm run build
```

## Expected Impact

- Improved geographical risk awareness.
- Better-informed relocation planning.
- More structured assessment of safe locations.
- Technology-assisted disaster management.
- Support for protecting vulnerable communities.

## Project Context

Developed as part of the Smart India Hackathon (SIH) project under problem statement SIH26191.

## Contributors

Developed collaboratively by the SIH26191 project team.

## License

This project is currently intended for hackathon and educational development purposes.

---

*Using AI and geospatial technologies to support safer communities and smarter disaster management.*
