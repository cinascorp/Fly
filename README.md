# ✈️ 3D Flight Tracker - Tehran

A professional, real-time 3D flight tracking application built with Google Maps 3D Beta, Three.js, and WebGL2. This application provides an immersive 3D visualization of air traffic around Tehran, Iran, with support for real-time flight data and animated 3D airplane models.

## 🚀 Features

### 🌍 **3D Map Integration**
- **Google Maps 3D Beta**: Photorealistic 3D terrain and buildings
- **Tehran Centered**: Automatically centered on Tehran (35.6892°N, 51.3890°E)
- **Hybrid Mode**: Combines satellite imagery with 3D terrain
- **Interactive Controls**: Pan, zoom, tilt, and rotate the 3D view

### ✈️ **Flight Tracking**
- **Real-time Data**: Fetches live flight data from multiple sources
- **Multiple Sources**: FlightRadar24, OpenSky Network, ADS-B Exchange
- **Fallback Simulation**: Intelligent simulation when real data is unavailable
- **Flight Classification**: Automatically categorizes aircraft (Commercial, Military, Drone)

### 🎨 **3D Visualization**
- **WebGL2 Rendering**: High-performance 3D graphics
- **Animated Models**: Floating and rotating airplane animations
- **Shadow Mapping**: Realistic lighting and shadows
- **Performance Optimized**: 60 FPS rendering with LOD support

### 📱 **Professional UI**
- **Mobile Optimized**: Responsive design for all devices
- **Glass Morphism**: Modern backdrop blur effects
- **Real-time Statistics**: Live flight counts and metrics
- **Interactive Panels**: Collapsible flight list and statistics

### 🔧 **Advanced Features**
- **Configuration Driven**: JSON-based settings
- **Auto-recovery**: Graceful fallback to simulation mode
- **Performance Monitoring**: Real-time status indicators
- **Cross-platform**: Works on desktop, mobile, and web

## 🛠️ Technology Stack

- **Frontend**: HTML5, CSS3, JavaScript ES6+
- **3D Graphics**: Three.js r128, WebGL2
- **Maps**: Google Maps JavaScript API v3 Beta (3D)
- **Flight Data**: FlightRadar24, OpenSky, ADS-B APIs
- **Styling**: CSS Grid, Flexbox, Backdrop Filters
- **Performance**: RequestAnimationFrame, WebGL2 optimizations

## 📁 Project Structure

```
├── flight-on-3d-map.html    # Main application file
├── config.json              # Configuration settings
├── README.md                # This documentation
├── API_DOCUMENTATION.md     # API integration details
├── DEPLOYMENT_GUIDE.md      # Deployment instructions
└── assets/                  # Static assets (if any)
```

## 🚀 Quick Start

### 1. **Prerequisites**
- Modern web browser with WebGL2 support
- Google Maps API key (already included)
- Internet connection for flight data

### 2. **Installation**
```bash
# Clone or download the project
git clone <repository-url>
cd 3d-flight-tracker

# Open the main file
open flight-on-3d-map.html
```

### 3. **Usage**
- **Flight List**: Click the ✈️ button to view active flights
- **Statistics**: Click the 📊 button for flight metrics
- **3D Toggle**: Use the 🎯 button to enable/disable 3D mode
- **Reset View**: Click 🏠 to return to Tehran center
- **Flight Selection**: Click on any flight in the list to center the map

## ⚙️ Configuration

The application uses `config.json` for customizable settings:

```json
{
  "map": {
    "center": {
      "lat": 35.6892,
      "lng": 51.3890,
      "name": "Tehran, Iran"
    },
    "default_range": 50000,
    "default_tilt": 60
  },
  "flight_tracking": {
    "update_interval": 10000,
    "simulation": {
      "enabled": true,
      "min_flights": 5,
      "max_flights": 15
    }
  }
}
```

## 🔌 API Integration

### **Flight Data Sources**
1. **FlightRadar24**: `https://data-cloud.flightradar24.com/zones/fcgi/js`
2. **OpenSky Network**: `https://opensky-network.org/api/states/all`
3. **ADS-B Exchange**: `https://adsbexchange.com/api/aircraft/`

### **Data Format Support**
- **FlightRadar24**: JSON with aircraft array
- **OpenSky**: State vector format
- **ADS-B**: Real-time aircraft data

### **Fallback System**
When real APIs are unavailable, the system automatically switches to intelligent simulation mode, generating realistic flight patterns around Tehran.

## 🎯 3D Models

### **Aircraft Types**
- **Commercial**: Large passenger aircraft models
- **Military**: Fighter and transport aircraft
- **Drone**: Small unmanned aerial vehicles

### **Model Sources**
- **Khronos Group**: Open-source GLB models
- **Three.js GLTF Loader**: Optimized loading
- **Fallback Models**: Ensures 3D visualization always works

## 📱 Mobile Optimization

### **Responsive Design**
- **Breakpoint**: 768px mobile threshold
- **Touch Controls**: Optimized for mobile interaction
- **Performance**: WebGL2 acceleration on mobile devices
- **Battery**: Efficient rendering for mobile use

### **Mobile Features**
- Swipe gestures for map navigation
- Touch-friendly control buttons
- Optimized panel layouts for small screens
- Mobile-specific performance optimizations

## 🚀 Performance Features

### **WebGL2 Optimizations**
- **Hardware Acceleration**: GPU-accelerated rendering
- **Shadow Mapping**: High-quality shadows with PCF filtering
- **LOD System**: Level-of-detail for distant objects
- **Batch Rendering**: Efficient draw calls

### **Memory Management**
- **Model Pooling**: Reuses 3D models efficiently
- **Garbage Collection**: Minimal memory allocation
- **Texture Optimization**: Compressed textures and atlases
- **Frame Rate Control**: 60 FPS target with adaptive quality

## 🔒 Security & Privacy

### **Data Handling**
- **No Local Storage**: Flight data not persisted locally
- **API Rate Limiting**: Respects API usage limits
- **CORS Handling**: Proper cross-origin request management
- **Error Handling**: Graceful degradation on failures

### **API Keys**
- **Google Maps**: Included in HTML (public key)
- **Flight APIs**: No authentication required (public endpoints)
- **HTTPS**: Secure connections for all API calls

## 🚀 Deployment

### **Web Deployment**
```bash
# Upload to any web server
# Ensure HTTPS for production
# Configure CORS if needed
```

### **Mobile App Builder**
This application is designed to work with website-to-APK builders:
- **WebView Integration**: Native Android WebView support
- **WebGL2**: Hardware acceleration on mobile
- **Offline Fallback**: Simulation mode works offline
- **Performance**: Optimized for mobile devices

### **PWA Support**
- **Service Worker Ready**: Can be converted to PWA
- **Offline Capability**: Basic functionality without internet
- **Install Prompt**: Add to home screen support

## 🐛 Troubleshooting

### **Common Issues**

1. **3D Models Not Loading**
   - Check internet connection
   - Verify WebGL2 support
   - Check browser console for errors

2. **Flight Data Not Updating**
   - Verify API endpoints are accessible
   - Check CORS settings
   - Fallback to simulation mode

3. **Performance Issues**
   - Reduce map zoom level
   - Disable 3D mode temporarily
   - Check device WebGL capabilities

### **Debug Mode**
Open browser console for detailed logging:
- Flight data fetching
- 3D model loading
- Performance metrics
- Error reporting

## 🔮 Future Enhancements

### **Planned Features**
- **Weather Integration**: Real-time weather data overlay
- **Flight Paths**: Historical and predicted flight trajectories
- **Audio Alerts**: Sound notifications for specific events
- **Advanced Filtering**: Filter flights by type, altitude, speed
- **Export Functionality**: Save flight data and screenshots

### **API Expansions**
- **More Data Sources**: Additional flight tracking APIs
- **Satellite Data**: Space-based flight monitoring
- **Traffic Analysis**: AI-powered flight pattern analysis
- **Emergency Alerts**: Real-time airspace warnings

## 📄 License

This project is open source and available under the MIT License.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit pull requests or open issues for:
- Bug reports
- Feature requests
- Performance improvements
- Documentation updates

## 📞 Support

For support or questions:
- Open an issue on GitHub
- Check the troubleshooting section
- Review the API documentation
- Test with different browsers/devices

---

**Built with ❤️ for the aviation community**

*Experience the future of flight tracking with 3D visualization and real-time data!* 


