# 💧 HydroTracker — Seguimiento Diario de Hidratación

Aplicación web interactiva para el **control y seguimiento de consumo diario de agua**, configuración de metas personalizadas, historial de consumo e integración de clima en tiempo real, desarrollada con **React, TypeScript, React Bootstrap y Axios**.

---

## 🏗️ Arquitectura de Módulos

```mermaid
flowchart TD
    A[Login.tsx] --> B[Dashboard.tsx]
    B --> C[GoalSetter.tsx<br/>Meta Diaria]
    B --> D[WaterInput.tsx & WaterTracker.tsx<br/>Registro de Consumo]
    B --> E[ProgressBar.tsx<br/>Avance Visual]
    B --> F[ConsumptionHistory.tsx<br/>Historial]
    B --> G[Weather.tsx<br/>Clima vía API]
```

## ✨ Funcionalidades Principales
- **Autenticación y Panel Principal (`Login` / `Dashboard`):** Acceso de usuario y vista centralizada de hidratación diaria.
- **Metas y Barra de Progreso (`GoalSetter` / `ProgressBar`):** Definición de objetivos diarios con indicador visual de cumplimiento.
- **Registro e Historial (`WaterInput` / `WaterTracker` / `ConsumptionHistory`):** Control detallado de tomas diarias y consulta histórica.
- **Módulo de Clima (`Weather`):** Consulta de condiciones climáticas mediante **Axios** para ajustar la hidratación recomendada.

## 🛠️ Stack Técnico
`React` · `TypeScript` · `Vite` · `React Bootstrap` · `React Router` · `Axios` · `React Icons`

## ⚙️ Ejecución Local

```bash
git clone https://github.com/Ander-2oo5/HydroTracker.git
cd HydroTracker
npm install
npm run dev
```

## 👤 Autor
**Andersson Jaren Flores Ruiz** — Egresado de Ingeniería de Sistemas | Full Stack Developer & Data Analyst  
🌐 [andersonfloresruiz.vercel.app](https://andersonfloresruiz.vercel.app) · 🐙 [github.com/Ander-2oo5](https://github.com/Ander-2oo5)
