# MindPulse AI - Multimodal Depression Screening System

An advanced, research-grade web application for AI-powered non-invasive depression screening. The system synthesizes **Facial Behaviour Analysis** (30-frame CLNF temporal sequences) and **Speech Pattern Analysis** (HuBERT acoustic embeddings) via participant-level **Multimodal Fusion**.

Built as an IEEE research prototype trained against the **DAIC-WOZ (Distress Analysis Interview Corpus)** benchmark dataset.

---

## 🚀 Key Features & Research Alignments

- **Video-First Input Pipeline**: Accepts interview video uploads (`.mp4`, `.avi`, `.mov` up to 50MB) for visual and acoustic feature extraction.
- **Dual Analysis Modes**:
  - **Multimodal Video Analysis** *(Recommended)*: Combines temporal facial dynamics and HuBERT speech pattern representations.
  - **Facial-Only Video Analysis**: Processes 30-frame temporal facial CLNF sequence vectors without audio.
- **Binary Status & Probability Outputs**: Predicts binary classification (`Higher Risk` vs `Lower Risk`), individual facial/speech model probabilities, and a weighted combined score ($P_{\text{fusion}} = 0.60 P_{\text{facial}} + 0.40 P_{\text{audio}}$).
- **Privacy-Preserving History**: Local session history persists metrics **without storing facial/video thumbnails** or media blobs.
- **Exportable PDF Clinical Summary**: Instant formatted screening report generator.
- **Research Architecture & Benchmark Specs (`/about`)**: Includes full DAIC-WOZ validation and test evaluation metrics (Final Test Accuracy 80.43%, F1 64.00%).

---

## 🛠️ Technology Stack

- **Framework**: Next.js 16 (App Router) & React 19
- **Language**: TypeScript 5 (Strict Mode)
- **Styling**: Tailwind CSS 4 & Calming Emerald Design System
- **Animations & Icons**: Framer Motion & Lucide Icons
- **Visualization**: Recharts

---

## ⚙️ Local Installation & Deployment

### 1. Prerequisites
Ensure Node.js (v18.0.0 or higher) is installed on your system.

### 2. Quick Start (Development Mode)
```bash
# Navigate to project directory
cd C:\Users\angel\.gemini\antigravity\scratch\depression-detection-app

# Install dependencies
npm install

# Start local server
npm run dev
```
Open **[http://localhost:3000](http://localhost:3000)** in your browser.

### 3. Production Build & Execution
```bash
# Build optimized production bundle
npm run build

# Start production server
npm start
```

---

## 🔌 Backend REST API Integration Guide

To connect the application to your trained Python backend model server (OpenFace + HuBERT + PyTorch model), change `USE_MOCK_API` to `false` in `src/config/api.config.ts`:

```typescript
export const API_CONFIG = {
  USE_MOCK_API: false,
  BASE_URL: 'https://your-backend-api.com/v1',
  ENDPOINTS: {
    ANALYZE_MULTIMODAL_VIDEO: '/api/v1/analysis/video',
    ANALYZE_FACIAL_VIDEO: '/api/v1/analysis/facial-video',
    GET_ANALYSIS: (id: string) => `/api/v1/analysis/${id}`,
    GET_REPORT: (id: string) => `/api/v1/analysis/${id}/report`,
  },
  ...
};
```

---

## 📄 License & Disclaimer

This project is intended for research and educational purposes only. It does not provide a medical diagnosis and should not replace clinical evaluation by a qualified healthcare professional.
