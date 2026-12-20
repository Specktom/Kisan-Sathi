# 🌱 KrishiSathi

A free farming helper for Nepal that turns the weather forecast into simple advice: when to water, how likely disease is, when heat or drought is coming, and when to sow. It runs entirely in the browser with no server needed, in English and Nepali.

**🔗 Live demo:** https://YOUR-USERNAME.github.io/krishisathi/

## ✨ Features

- 💧 **Water or wait:** Uses the 7-day rain forecast, the crop and the soil type to say whether to irrigate and how much.
- 🍃 **Disease risk forecast:** Rates the risk of a likely disease for each crop day by day, from temperature, humidity and rain, before symptoms show.
- 🔥 **Heat and drought alerts:** Warns about heat stress and dry spells, and adjusts the irrigation advice.
- 🌾 **Planting date advice:** Says whether to sow now, wait, or when the best window starts.
- 📷 **Leaf photo check (demo):** Gives a disease guess and a confidence score from the leaf's colors.
- 🗣️ **Nepali and voice:** English/नेपाली switch, speak a town name, and listen to the plan read aloud (depends on the browser and device).
- 🎛️ **Interactive:** Tap any day for details, drag a "what if rain changes" slider, and copy the plan as text.

## 🚀 How to run it

1. Download `index.html`.
2. Double-click it to open it in Chrome or Edge.

Or use the live demo link above. No installation needed.

## 📊 Data

- **Weather:** [Open-Meteo](https://open-meteo.com/), a free forecast API (rain, temperature, humidity, evaporation).
- **Crop water needs, disease temperature ranges and heat limits:** rough assumptions written into the code, not official agriculture data.

## 🛠️ Built with

HTML, CSS and JavaScript only. No frameworks or backend.

## ⚠️ Limitations

- The leaf photo check is a color-based demo, not a trained model.
- Disease risk, alerts and planting advice are simple rules with assumed thresholds.
- Open-Meteo gives model forecasts, which can be off in mountain areas.
- Advice is guidance only. Confirm with a local agriculture technician.

## 🔮 Next steps

- A trained disease model (MobileNetV2 on PlantVillage) that runs on the phone.
- Thresholds checked with agriculture experts.
- SMS alerts and more regional languages.

## 👥 Team

Team Hawa
