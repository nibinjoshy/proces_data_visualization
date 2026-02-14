# 🧪 Chemical Plant Monitor

A web-based process visualization and monitoring tool for chemical engineers.
Build interactive Process Flow Diagrams (PFDs) and analyze time-series stream data — all directly in your browser.

---

## 🚀 Live Demo

> Deploy easily using **GitHub Pages** — no installation required.

---

## 📌 About the Project

Chemical Plant Monitor combines:

* 🏗 **Interactive PFD Builder**
* 📈 **Time-Series Data Visualization System**

Users can design process flowsheets using drag-and-drop equipment icons and upload real operating data (CSV format) to visualize stream behavior in real time.

The entire application runs client-side in the browser.

---

## ✨ Features

### 🔹 Process Flow Diagram (PFD) Builder

* Drag-and-drop equipment from equipment library
* Connect units using streams
* Visual stream arrows
* Save PFD for future use

### 🔹 Time-Series Data Monitoring

* Upload CSV files per stream
* Plot multiple variables simultaneously
* Compare multiple streams
* Real-time statistics display
* Data normalization
* Fullscreen visualization mode

### 🔹 Export & Sharing

* Export charts
* Export PFD diagrams
* Browser-based (ideal for GitHub Pages hosting)

---

## 📊 Supported Variables (Current Version)

The application is currently in the **development stage** and supports:

* Temperature
* Pressure
* Flow Rate
* Concentration

⚠️ These 4 variables are currently hard-coded.
✅ Any number of streams is supported.

---

## 🛠 How to Use

### 1️⃣ Build Your PFD

1. Open the application.
2. Drag equipment (reactors, pumps, separators, etc.) onto the canvas.
3. Connect units using stream elements.
4. Click **Save** to store your PFD.

---

### 2️⃣ Upload Stream Data

1. Click on a stream arrow.
2. Upload a CSV file containing time-series data.
3. Click **Plot** to visualize.

CSV must contain time-based data for:

* Temperature
* Pressure
* Flow Rate
* Concentration

---

## 📂 Example CSV Format

```csv
Time,Temperature,Pressure,FlowRate,Concentration
0,350,5.2,10,0.85
1,355,5.1,10.5,0.83
2,360,5.3,11,0.80
```

---

## 🎯 Use Cases

* Process monitoring
* Chemical engineering education
* Academic demonstrations
* Plant optimization studies
* Research visualization
* Technical presentations

---

## 🌐 Deployment

This project is fully browser-based and can be deployed via:

* GitHub Pages
* Netlify
* Vercel
* Any static hosting platform

No backend required.

---

## 🔧 Current Limitations

* Only 4 predefined variables supported
* Development-stage architecture
* No database integration yet

---

## 📌 Roadmap (Planned Improvements)

* Dynamic variable selection
* Backend data storage
* Real-time sensor integration
* Stream comparison analytics
* Alarm system for parameter limits
* Export to PDF

---

## 👨‍🔬 Target Users

* Chemical Engineers
* Process Engineers
* Engineering Students
* Researchers
* Process Optimization Teams

---

## 📜 License

Specify your license here (MIT recommended for open-source projects).

---

## 🤝 Contributions

Contributions, feature requests, and suggestions are welcome.
Feel free to fork the repository and submit pull requests.

---

If you'd like, I can also:

* Optimize this for **maximum GitHub visibility (SEO keywords)**
* Add **badges (build, license, deploy, version)**
* Write a short **technical architecture section**
* Create a professional project description for your CV / LinkedIn**
