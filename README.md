# AeroPulse — Urban Air Quality Assistant

A zero-API-key, single-file air quality intelligence dashboard built for India (CPCB NAQI & CAQM GRAP 2026) and global cities (US EPA & EU EAQI).

## Features
- Live global city search & geolocation (Open-Meteo Geocoding API)
- Custom City Favorites persisted in localStorage with live AQI badges
- Exact India CPCB NAQI interpolation, US EPA AQI, and EU EAQI switcher
- 12 Indian State-Wise Pollution Alerts + CAQM GRAP (Revised 2026) Monitor
- Personalized Health Assistant (General, Sensitive/Asthma, Athlete, Children/Elderly) + Best Outdoor Window
- 72-Hour Chart.js Forecast (AQI, PM2.5, PM10, NO2) & click-anywhere Leaflet.js AQI Map
- Executive PDF (jsPDF + AutoTable) & structured CSV report downloads
- Built-in Air Assistant chat widget

## Deploy on GitHub Pages
Push `index.html`, `README.md`, and `.github/workflows/deploy.yml` to `main` and enable **GitHub Pages (GitHub Actions)** in repository settings.
