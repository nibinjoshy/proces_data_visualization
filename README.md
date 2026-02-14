# process_data_visualization

# Chemical Plant Monitor

A professional web-based application for creating Process Flow Diagrams (PFD) and monitoring chemical plant data in real-time.

## 🚀 Live Demo

Visit: **https://[your-username].github.io/[repository-name]/**

Click on `index.html` to launch the application.

## ✨ Features

### PFD Builder

- **Drag-and-drop equipment library**: Feed, Product, Reactor, Separator, Tank, Heater, Cooler, Heat Exchanger, Pump, Valve, Mixer
- **Stream connections**: Connect equipment with labeled process streams
- **Interactive canvas**: Pan, zoom, and organize your process flow diagram
- **Save & Load**: Single-file save/load with embedded data in PNG format

### Data Monitoring

- **CSV data upload**: Upload time-series data for each stream
- **Live plotting**: Sequential data plotting with pause/resume controls
- **Multi-metric visualization**: Temperature, Pressure, Flow Rate, Concentration
- **Statistical analysis**: Real-time statistics calculation (avg, std, min, max)

### Multi-Stream Comparison

- **Overlay multiple streams**: Compare up to 10 streams simultaneously
- **Data normalization**: Optional data normalization for comparison
- **Interactive charts**: Zoom, pan, and export charts as PNG
- **Stream statistics**: View statistics for all selected streams

### Advanced Features

- **Fullscreen mode**: Immersive fullscreen experience with automatic persistence
- **Responsive design**: Professional dark theme with modern UI
- **Real-time updates**: 100ms update rate for smooth data visualization
- **Export capabilities**: Save PFD diagrams and charts as PNG images

## 📦 Sample Files Included

This repository includes sample files to help you get started:

- **`sample_stream_data.csv`** - Sample time-series data for testing (1000 data points)
- **`sample_reactor_data.csv`** - Sample reactor stream data with realistic values
- **`sample_pfd.png`** - Example Process Flow Diagram with embedded configuration

## 🎯 Quick Start

### Option 1: GitHub Pages (Recommended)

1. Fork or clone this repository
2. Go to repository Settings → Pages
3. Select "Deploy from a branch" → main branch → / (root)
4. Visit `https://[your-username].github.io/[repository-name]/`

### Option 2: Local Usage

1. Download `index.html`
2. Open directly in your web browser
3. No installation or server required!

## 📊 Using Sample Data

### Loading Sample CSV Data

1. Open the application
2. Create a PFD or use equipment from the palette
3. Click on a stream line to select it
4. Click the "📊 Upload CSV" button
5. Select `sample_stream_data.csv` or `sample_reactor_data.csv`
6. Click "Plot" to start visualizing the data

### CSV File Format

Your CSV files should follow this format:

```csv
index,temperature,pressure,flowrate,concentration
0,298.5,101.3,150.2,0.85
1,299.1,101.5,151.0,0.86
2,298.8,101.2,149.8,0.84
...
```

- **index**: Sequential data point number
- **temperature**: Temperature in °C or K
- **pressure**: Pressure in bar or kPa
- **flowrate**: Flow rate in m³/h or L/min
- **concentration**: Concentration (0-1 or 0-100)

### Loading Sample PFD

1. Click "📁 Load PFD" button
2. Select `sample_pfd.png`
3. The PFD will be loaded with all equipment and connections
4. Upload CSV data to streams to start monitoring

## 🎮 Controls & Shortcuts

### Fullscreen

- **Button**: Click "Fullscreen" in top-right header
- **Keyboard**: Press `F` key
- **Exit**: Press `ESC` key
- **Auto-persist**: Stays in fullscreen even when uploading files

### PFD Canvas

- **Pan**: Click and drag on canvas
- **Add Equipment**: Drag from equipment palette
- **Connect Streams**: Click equipment to create connections
- **Delete**: Select and press Delete key

### Charts

- **Zoom**: Scroll wheel or zoom controls
- **Pan**: Click and drag
- **Reset**: Double-click or reset button
- **Download**: Camera icon to save as PNG

## 🔧 Technical Details

### Built With

- **HTML5 Canvas** for PFD rendering
- **Chart.js** for real-time data visualization
- **Plotly.js** for multi-stream comparison
- **Pure JavaScript** - no frameworks required

### Browser Support

- Chrome/Edge (Recommended)
- Firefox
- Safari
- Opera

### Performance

- 100ms update rate for smooth real-time visualization
- Optimized rendering for large datasets (1000+ points)
- Efficient memory management for multiple streams

## 📱 Features in Detail

### Persistent Fullscreen Mode

The application maintains fullscreen mode even when file dialogs are opened:

- Browser temporarily exits fullscreen for file dialog (security requirement)
- App automatically re-enters fullscreen after file selection
- Provides uninterrupted monitoring and presentation experience
- Press ESC to permanently exit fullscreen

### Multi-Stream Analysis

Compare multiple process streams simultaneously:

1. Click "🔀 Multi-View" in the header
2. Select streams from the dropdown
3. Choose metric to visualize (Temperature, Pressure, Flow Rate, Concentration)
4. Toggle normalization for easier comparison
5. View statistics for each stream
6. Export comparison charts

### PFD Builder

Create professional process flow diagrams:

- 12+ equipment types with realistic symbols
- Color-coded streams (Feed: green, Product: blue, intermediate: cyan)
- Stream labels with automatic positioning
- Save/load with embedded JSON data in PNG format
- Pan and zoom for large diagrams

## 🛠️ Customization

You can customize the application by modifying `index.html`:

- **Colors**: Edit CSS variables for theme colors
- **Update Rate**: Change data plotting interval
- **Equipment Library**: Add custom equipment types
- **Metrics**: Add additional measurement parameters

## 📄 License

This project is provided as-is for educational and professional use.

## 🤝 Contributing

Contributions are welcome! Feel free to:

- Report bugs
- Suggest new features
- Submit pull requests
- Share your use cases

## 📞 Support

For issues or questions:
- Open an issue on GitHub
- Check existing issues for solutions
- Review the documentation above

## 🎓 Use Cases

Perfect for:

- Chemical engineering education
- Process design and optimization
- Plant monitoring and control
- Data analysis and visualization
- Presentations and demonstrations
- Research and development

---

**Made with ❤️ for Chemical Engineers**

*Real-time Process Monitoring & Visualization*
