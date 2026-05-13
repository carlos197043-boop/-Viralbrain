# 🧠 ViralBrain — Analizador de Viralidad con IA

Analiza si tu video será viral usando inteligencia artificial (Claude de Anthropic).

## 🚀 Deploy en Vercel (paso a paso)

### 1. Sube el proyecto a GitHub
```bash
git init
git add .
git commit -m "ViralBrain inicial"
git remote add origin https://github.com/TU_USUARIO/viralbrain.git
git push -u origin main
```

### 2. Conecta con Vercel
1. Ve a [vercel.com](https://vercel.com) → **Add New Project**
2. Importa tu repositorio de GitHub
3. Vercel detecta Vite automáticamente ✅

### 3. Configura tu API Key
En Vercel → tu proyecto → **Settings → Environment Variables**:
```
Name:  VITE_ANTHROPIC_API_KEY
Value: sk-ant-...tu-key-aquí...
```
> Consigue tu key en: https://console.anthropic.com/

### 4. Deploy
Clic en **Deploy** — listo en ~1 minuto 🎉

---

## 💻 Correr en local

```bash
npm install
cp .env.example .env
# Edita .env y pon tu API key
npm run dev
```

Abre http://localhost:5173

---

## ✨ Funcionalidades

- 🎬 **Modo Creador**: analiza videos de contenido (TikTok, Reels, Shorts, X)
- 🛍️ **Modo Producto**: analiza videos de ventas con embudo de conversión
- 🧠 Simulación de respuesta cortical (720 cerebros modelados)
- ⚡ Puntuación viral, hook score, tasa de retención
- 💡 Recomendaciones accionables: iluminación, apertura, ritmo, CTA
- 🪝 Aperturas sugeridas para los primeros 3 segundos
- #️⃣ Hashtags sugeridos por plataforma
