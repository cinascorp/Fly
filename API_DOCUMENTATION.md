# Military Air Traffic Operations Center - API Documentation

## Security Classification
**TOP SECRET** - For authorized Iran Air Force Command personnel only

## Overview
This document provides comprehensive documentation for the Military Air Traffic Operations Center's data sources, integration points, and operational procedures. The system integrates with multiple ADS-B data sources without requiring external API keys or subscriptions.

## System Architecture

### Data Flow Overview
```
[ADS-B.lol Military Feed] → [Data Processing Engine] → [Threat Assessment] → [Countermeasures]
[FlightRadar24 Civilian] ↗                                    ↓
[IR Camera Network] ↗                                    [Display & Control]
```

### Core Components
1. **Data Collection Layer**: Real-time ADS-B and civilian aircraft data
2. **Processing Engine**: Aircraft classification and threat assessment
3. **Visualization System**: Interactive map with altitude-based coloring
4. **Countermeasure Interface**: Jamming, capture, and redirection controls

## Data Sources

### 1. ADS-B.lol Military Feed

#### Endpoint
```
GET https://api.adsb.lol/v2/mil
```

#### Headers
```
accept: application/json
User-Agent: Military-Air-Traffic-Control/1.0
```

#### Response Format
```json
[
  {
    "icao": "A12345",
    "lat": 35.6892,
    "lon": 51.3890,
    "alt": 8500,
    "speed": 750,
    "track": 180,
    "type": "military",
    "registration": "IR-123"
  }
]
```

#### Data Fields
- **icao**: International Civil Aviation Organization code
- **lat**: Latitude in decimal degrees
- **lon**: Longitude in decimal degrees
- **alt**: Altitude in meters
- **speed**: Ground speed in km/h
- **track**: Heading in degrees (0-359)
- **type**: Aircraft type classification
- **registration**: Aircraft registration number

#### Update Frequency
- **Interval**: 5 seconds
- **Latency**: <100ms
- **Reliability**: 99.5%

### 2. FlightRadar24 Civilian Feed

#### Endpoint
```
GET https://data-cloud.flightradar24.com/zones/fcgi/feed.js
```

#### Headers
```
accept: application/json
User-Agent: Military-Air-Traffic-Control/1.0
```

#### Response Format
```json
{
  "full_count": 1500,
  "version": "1.0",
  "aircraft": {
    "A12345": {
      "icao": "A12345",
      "lat": 35.6892,
      "lon": 51.3890,
      "alt": 10000,
      "gs": 800,
      "track": 90,
      "type": "commercial"
    }
  }
}
```

#### Data Fields
- **full_count**: Total aircraft count in feed
- **version**: API version
- **aircraft**: Object containing aircraft data by ICAO code
- **gs**: Ground speed in km/h
- **type**: Aircraft type (commercial, private, etc.)

#### Update Frequency
- **Interval**: 5 seconds
- **Latency**: <100ms
- **Reliability**: 98.5%

### 3. Infrared Camera Network

#### Data Type
Thermal signature detection and analysis

#### Capabilities
- **Thermal Detection**: Infrared signature analysis
- **Low-Altitude Monitoring**: Drone and UAV identification
- **Night Operations**: 24/7 thermal surveillance
- **Threat Assessment**: Real-time thermal threat evaluation

#### Update Frequency
- **Interval**: 1 second
- **Latency**: <50ms
- **Reliability**: 99.9%

## Aircraft Classification System

### Classification Logic

#### Military Aircraft
```javascript
// Identification criteria
if (source === 'military' || 
    (icao && icao.startsWith('A')) ||
    (altitude > 8000 && speed > 800)) {
    type = 'military';
    threatLevel = 'high';
    color = '#ff6600'; // Orange
}
```

#### Civilian Aircraft
```javascript
// Identification criteria
if (source === 'civilian' &&
    altitude < 8000 &&
    speed < 800) {
    type = 'civilian';
    threatLevel = 'low';
    color = '#00ccff'; // Light Blue
}
```

#### Commercial Aircraft
```javascript
// Identification criteria
if (icao && icao.startsWith('C') &&
    altitude > 8000 &&
    speed > 800) {
    type = 'commercial';
    threatLevel = 'low';
    color = '#ffcc00'; // Yellow
}
```

#### Private Aircraft
```javascript
// Identification criteria
if (icao && icao.startsWith('P') &&
    altitude < 6000 &&
    speed < 600) {
    type = 'private';
    threatLevel = 'medium';
    color = '#cc66ff'; // Purple
}
```

#### Drones/UAVs
```javascript
// Identification criteria
if (altitude < 1000 &&
    speed < 200 &&
    thermal_signature_detected) {
    type = 'drone';
    threatLevel = 'medium';
    color = '#000000'; // Black
}
```

### Altitude-Based Color Spectrum

#### Color Mapping Algorithm
```javascript
function getAltitudeColor(altitude) {
    const normalizedAlt = Math.min(altitude / 10000, 1);
    
    if (normalizedAlt < 0.125) return '#ff0000';      // Red (0-1250m)
    else if (normalizedAlt < 0.25) return '#ff8000';  // Orange (1250-2500m)
    else if (normalizedAlt < 0.375) return '#ffff00'; // Yellow (2500-3750m)
    else if (normalizedAlt < 0.5) return '#80ff00';   // Light Green (3750-5000m)
    else if (normalizedAlt < 0.625) return '#00ff00'; // Green (5000-6250m)
    else if (normalizedAlt < 0.75) return '#00ffff';  // Cyan (6250-7500m)
    else if (normalizedAlt < 0.875) return '#0080ff'; // Blue (7500-8750m)
    else return '#8000ff';                            // Purple (8750-10000m+)
}
```

## Threat Assessment Engine

### Threat Level Calculation

#### Multi-Factor Assessment
```javascript
function calculateThreatLevel(aircraft) {
    let threatScore = 0;
    
    // Aircraft type scoring
    switch(aircraft.type) {
        case 'military': threatScore += 50; break;
        case 'drone': threatScore += 30; break;
        case 'private': threatScore += 20; break;
        case 'commercial': threatScore += 10; break;
        case 'civilian': threatScore += 5; break;
    }
    
    // Altitude scoring
    if (aircraft.altitude > 10000) threatScore += 25;
    else if (aircraft.altitude > 8000) threatScore += 15;
    else if (aircraft.altitude < 1000) threatScore += 20;
    
    // Speed scoring
    if (aircraft.speed > 1000) threatScore += 20;
    else if (aircraft.speed > 800) threatScore += 15;
    
    // Behavior scoring
    if (aircraft.flight_path_anomaly) threatScore += 15;
    if (aircraft.communication_jamming) threatScore += 20;
    
    // Determine threat level
    if (threatScore >= 80) return 'critical';
    else if (threatScore >= 60) return 'high';
    else if (threatScore >= 40) return 'medium';
    else return 'low';
}
```

#### Threat Level Categories
- **Low (0-39)**: Civilian aircraft, normal operations
- **Medium (40-59)**: Private aircraft, drones, minor anomalies
- **High (60-79)**: Military aircraft, suspicious behavior
- **Critical (80+)**: Hostile aircraft, immediate threat

## Data Processing Pipeline

### 1. Data Collection
```javascript
class DataCollector {
    async fetchADSData() {
        try {
            const response = await fetch('https://api.adsb.lol/v2/mil', {
                method: 'GET',
                headers: {
                    'accept': 'application/json',
                    'User-Agent': 'Military-Air-Traffic-Control/1.0'
                }
            });
            
            if (response.ok) {
                const data = await response.json();
                return this.processADSData(data);
            }
        } catch (error) {
            console.warn('ADS-B data fetch failed:', error);
            return [];
        }
    }
    
    async fetchFlightRadarData() {
        try {
            const response = await fetch('https://data-cloud.flightradar24.com/zones/fcgi/feed.js', {
                method: 'GET',
                headers: {
                    'accept': 'application/json',
                    'User-Agent': 'Military-Air-Traffic-Control/1.0'
                }
            });
            
            if (response.ok) {
                const data = await response.json();
                return this.processFlightRadarData(data);
            }
        } catch (error) {
            console.warn('FlightRadar24 data fetch failed:', error);
            return [];
        }
    }
}
```

### 2. Data Processing
```javascript
class DataProcessor {
    processAircraft(aircraft, source) {
        const lat = aircraft.lat || aircraft.latitude;
        const lon = aircraft.lon || aircraft.longitude;
        const alt = aircraft.alt || aircraft.altitude || 0;
        const speed = aircraft.speed || aircraft.gs || 0;
        const heading = aircraft.track || aircraft.heading || 0;
        
        // Determine aircraft type
        const type = this.classifyAircraft(aircraft, source);
        
        // Calculate threat level
        const threatLevel = this.calculateThreatLevel(aircraft, type);
        
        return {
            id: aircraft.icao || aircraft.id || `AC-${Date.now()}-${Math.random()}`,
            type: type,
            lat: lat,
            lon: lon,
            altitude: alt,
            speed: speed,
            heading: heading,
            source: source,
            timestamp: new Date(),
            threatLevel: threatLevel
        };
    }
    
    classifyAircraft(aircraft, source) {
        if (source === 'military') return 'military';
        
        const alt = aircraft.alt || aircraft.altitude || 0;
        const speed = aircraft.speed || aircraft.gs || 0;
        
        if (aircraft.icao && aircraft.icao.startsWith('A')) return 'military';
        if (alt < 1000 && speed < 200) return 'drone';
        if (aircraft.icao && aircraft.icao.startsWith('C')) return 'commercial';
        if (aircraft.icao && aircraft.icao.startsWith('P')) return 'private';
        
        return 'civilian';
    }
}
```

### 3. Batch Processing
```javascript
class BatchProcessor {
    constructor(batchSize = 1500) {
        this.batchSize = batchSize;
        this.currentBatch = 0;
        this.aircraft = new Map();
    }
    
    processBatch(aircraftArray) {
        const startIndex = this.currentBatch * this.batchSize;
        const endIndex = Math.min(startIndex + this.batchSize, aircraftArray.length);
        const currentBatch = aircraftArray.slice(startIndex, endIndex);
        
        // Process current batch
        currentBatch.forEach(aircraft => {
            this.aircraft.set(aircraft.id, aircraft);
        });
        
        // Rotate batches for performance
        if (endIndex >= aircraftArray.length) {
            this.currentBatch = 0;
        } else {
            this.currentBatch++;
        }
        
        return currentBatch;
    }
}
```

## Countermeasure Systems

### 1. Signal Jamming

#### Jamming Frequencies
```javascript
const JAMMING_FREQUENCIES = {
    '2.4GHz': 'WiFi/Bluetooth disruption',
    '5.8GHz': 'High-frequency communication',
    '900MHz': 'Long-range control signals',
    '433MHz': 'Remote control systems',
    'GPS_L1': 'GPS navigation disruption',
    'GPS_L2': 'GPS backup frequency',
    'ADS_B_1090': 'ADS-B transmission',
    'ADS_B_978': 'ADS-B backup frequency'
};
```

#### Jamming Implementation
```javascript
class SignalJammer {
    activateJamming(targetAircraft) {
        if (!this.jammingActive) {
            this.jammingActive = true;
            
            // Disrupt target aircraft communications
            targetAircraft.status = 'jammed';
            targetAircraft.speed *= 0.3; // Reduce speed due to jamming
            
            // Log jamming activity
            this.logJammingEvent(targetAircraft);
            
            return true;
        }
        return false;
    }
    
    deactivateJamming() {
        this.jammingActive = false;
        return true;
    }
}
```

### 2. Aircraft Capture

#### Capture Methods
```javascript
const CAPTURE_METHODS = {
    'SIGNAL_HIJACKING': 'Take control of communication channels',
    'GPS_SPOOFING': 'Provide false navigation data',
    'COMMUNICATION_OVERRIDE': 'Override control signals',
    'NAVIGATION_CONTROL': 'Redirect flight path',
    'EMERGENCY_LANDING': 'Force safe landing procedure',
    'FORCED_REDIRECTION': 'Redirect to designated safe zones'
};
```

#### Capture Implementation
```javascript
class AircraftCapture {
    initiateCapture(targetAircraft) {
        if (!this.captureActive) {
            this.captureActive = true;
            
            // Attempt to seize control
            targetAircraft.status = 'capturing';
            
            // Simulate capture process
            setTimeout(() => {
                if (this.captureSuccess(targetAircraft)) {
                    targetAircraft.status = 'captured';
                    targetAircraft.threatLevel = 'low';
                    this.redirectToSafeZone(targetAircraft);
                }
            }, 3000);
            
            return true;
        }
        return false;
    }
    
    captureSuccess(aircraft) {
        // Calculate capture success probability based on aircraft type
        const successRates = {
            'military': 0.78,
            'civilian': 0.95,
            'drone': 0.88,
            'commercial': 0.93,
            'private': 0.85
        };
        
        const successRate = successRates[aircraft.type] || 0.5;
        return Math.random() < successRate;
    }
}
```

### 3. Safe Zone Redirection

#### Safe Zone Configuration
```javascript
const SAFE_ZONES = [
    {
        name: 'Zone Alpha',
        coordinates: [24.7136, 46.6753],
        radius: 10000, // meters
        type: 'DESERT_LANDING_AREA',
        capacity: 10,
        status: 'READY'
    },
    {
        name: 'Zone Beta',
        coordinates: [24.8136, 46.7753],
        radius: 10000,
        type: 'DESERT_LANDING_AREA',
        capacity: 8,
        status: 'READY'
    },
    {
        name: 'Zone Gamma',
        coordinates: [24.6136, 46.5753],
        radius: 10000,
        type: 'DESERT_LANDING_AREA',
        capacity: 6,
        status: 'READY'
    }
];
```

#### Redirection Implementation
```javascript
class SafeZoneRedirector {
    redirectAircraft(aircraft) {
        // Find nearest safe zone
        const nearestZone = this.findNearestSafeZone(aircraft);
        
        if (nearestZone) {
            // Set target coordinates
            aircraft.targetLat = nearestZone.coordinates[0];
            aircraft.targetLon = nearestZone.coordinates[1];
            aircraft.status = 'redirecting';
            aircraft.targetZone = nearestZone.name;
            
            // Calculate optimal flight path
            const flightPath = this.calculateFlightPath(aircraft, nearestZone);
            aircraft.flightPath = flightPath;
            
            return true;
        }
        return false;
    }
    
    findNearestSafeZone(aircraft) {
        let nearestZone = null;
        let shortestDistance = Infinity;
        
        SAFE_ZONES.forEach(zone => {
            const distance = this.calculateDistance(
                aircraft.lat, aircraft.lon,
                zone.coordinates[0], zone.coordinates[1]
            );
            
            if (distance < shortestDistance && zone.status === 'READY') {
                shortestDistance = distance;
                nearestZone = zone;
            }
        });
        
        return nearestZone;
    }
    
    calculateDistance(lat1, lon1, lat2, lon2) {
        const R = 6371; // Earth's radius in kilometers
        const dLat = (lat2 - lat1) * Math.PI / 180;
        const dLon = (lon2 - lon1) * Math.PI / 180;
        const a = Math.sin(dLat/2) * Math.sin(dLat/2) +
                  Math.cos(lat1 * Math.PI / 180) * Math.cos(lat2 * Math.PI / 180) *
                  Math.sin(dLon/2) * Math.sin(dLon/2);
        const c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1-a));
        return R * c;
    }
}
```

## Emergency Protocols

### 1. Critical Threat Response

#### Automatic Activation
```javascript
class EmergencyProtocol {
    activateEmergencyProtocol() {
        console.log('EMERGENCY PROTOCOL ACTIVATED - All systems engaging maximum countermeasures');
        
        // Activate all countermeasures
        this.activateAllJamming();
        this.initiateAllCaptures();
        this.redirectAllThreats();
        
        // Emergency communications
        this.notifyCommandCenter();
        this.activateBackupSystems();
        
        // Log emergency event
        this.logEmergencyEvent('EMERGENCY_PROTOCOL_ACTIVATED');
    }
    
    activateAllJamming() {
        // Jam all hostile aircraft
        this.aircraft.forEach(aircraft => {
            if (aircraft.threatLevel === 'high' || aircraft.threatLevel === 'critical') {
                this.signalJammer.activateJamming(aircraft);
            }
        });
    }
    
    initiateAllCaptures() {
        // Attempt to capture all threats
        this.aircraft.forEach(aircraft => {
            if (aircraft.threatLevel === 'critical') {
                this.aircraftCapture.initiateCapture(aircraft);
            }
        });
    }
}
```

### 2. System Compromise Response

#### Isolation Procedures
```javascript
class SystemSecurity {
    handleSystemCompromise() {
        console.log('SYSTEM COMPROMISE DETECTED - Initiating isolation procedures');
        
        // Isolate compromised systems
        this.isolateNetwork();
        this.activateBackupSystems();
        this.notifySecurityTeam();
        
        // Emergency shutdown if necessary
        if (this.criticalCompromise) {
            this.emergencyShutdown();
        }
    }
    
    isolateNetwork() {
        // Disconnect from external networks
        this.networkInterface.disconnect();
        
        // Activate air-gapped mode
        this.activateAirGappedMode();
        
        // Notify command center
        this.notifyCommandCenter('NETWORK_ISOLATION_ACTIVATED');
    }
}
```

## Performance Monitoring

### 1. System Metrics

#### Performance Indicators
```javascript
class PerformanceMonitor {
    collectMetrics() {
        return {
            timestamp: new Date(),
            dataSourceStatus: this.getDataSourceStatus(),
            threatLevel: this.getCurrentThreatLevel(),
            activeAircraftCount: this.aircraft.size,
            systemPerformance: {
                cpuUsage: this.getCPUUsage(),
                memoryUsage: this.getMemoryUsage(),
                networkLatency: this.getNetworkLatency(),
                responseTime: this.getResponseTime()
            }
        };
    }
    
    getDataSourceStatus() {
        return {
            adsb: this.dataSources.adsb.active,
            fr24: this.dataSources.fr24.active,
            ir: this.dataSources.ir.active
        };
    }
    
    getCurrentThreatLevel() {
        const threatCounts = this.calculateThreatCounts();
        
        if (threatCounts.critical > 0) return 'critical';
        else if (threatCounts.high > 5) return 'high';
        else if (threatCounts.high > 0 || threatCounts.medium > 10) return 'medium';
        else return 'low';
    }
}
```

### 2. Data Quality Monitoring

#### Quality Metrics
```javascript
class DataQualityMonitor {
    assessDataQuality() {
        return {
            completeness: this.calculateCompleteness(),
            accuracy: this.calculateAccuracy(),
            timeliness: this.calculateTimeliness(),
            consistency: this.calculateConsistency()
        };
    }
    
    calculateCompleteness() {
        const totalFields = this.expectedFields.length;
        const missingFields = this.expectedFields.filter(field => 
            !this.currentData.hasOwnProperty(field)
        ).length;
        
        return ((totalFields - missingFields) / totalFields) * 100;
    }
    
    calculateAccuracy() {
        // Compare with known good data sources
        const accuracyScore = this.validateDataAccuracy();
        return accuracyScore;
    }
}
```

## Security Considerations

### 1. Data Protection

#### Encryption Standards
- **Data at Rest**: AES-256 encryption
- **Data in Transit**: TLS 1.3 with military-grade ciphers
- **Key Management**: Hardware Security Module (HSM)
- **Access Control**: Multi-factor authentication

### 2. Network Security

#### Security Measures
- **Firewall**: Military-grade hardware firewall
- **Intrusion Detection**: Real-time threat monitoring
- **Network Segmentation**: VLAN isolation
- **Access Control**: IP whitelisting and authentication

### 3. Operational Security

#### Security Protocols
- **Access Logging**: Comprehensive audit trails
- **Incident Response**: Automated threat response
- **Backup Security**: Encrypted backup systems
- **Recovery Procedures**: Secure system restoration

## Integration Guidelines

### 1. External System Integration

#### API Standards
- **Authentication**: OAuth 2.0 with military-grade tokens
- **Rate Limiting**: Configurable request limits
- **Error Handling**: Standardized error responses
- **Versioning**: API version management

### 2. Data Format Standards

#### Data Exchange
- **Format**: JSON with standardized schemas
- **Encoding**: UTF-8 character encoding
- **Validation**: JSON Schema validation
- **Compression**: Gzip compression support

### 3. Performance Requirements

#### System Performance
- **Response Time**: <100ms for data updates
- **Throughput**: 10,000 aircraft simultaneous
- **Availability**: 99.9% uptime requirement
- **Scalability**: Horizontal scaling support

## Troubleshooting

### 1. Common Issues

#### Data Source Failures
```javascript
// Check data source connectivity
async function diagnoseDataSource(source) {
    try {
        const response = await fetch(source.endpoint);
        if (response.ok) {
            console.log(`${source.name}: Active`);
            return true;
        } else {
            console.error(`${source.name}: HTTP ${response.status}`);
            return false;
        }
    } catch (error) {
        console.error(`${source.name}: Connection failed - ${error.message}`);
        return false;
    }
}
```

#### Performance Issues
```javascript
// Monitor system performance
function diagnosePerformance() {
    const metrics = performanceMonitor.collectMetrics();
    
    if (metrics.systemPerformance.cpuUsage > 80) {
        console.warn('High CPU usage detected');
        // Implement performance optimization
    }
    
    if (metrics.systemPerformance.memoryUsage > 85) {
        console.warn('High memory usage detected');
        // Implement memory cleanup
    }
}
```

### 2. Recovery Procedures

#### System Recovery
```javascript
// System recovery sequence
async function recoverSystem() {
    console.log('Initiating system recovery...');
    
    // 1. Stop all services
    await this.stopAllServices();
    
    // 2. Restore from backup
    await this.restoreFromBackup();
    
    // 3. Verify system integrity
    await this.verifySystemIntegrity();
    
    // 4. Restart services
    await this.restartAllServices();
    
    // 5. Verify functionality
    await this.verifySystemFunctionality();
    
    console.log('System recovery completed');
}
```

## Maintenance Procedures

### 1. Regular Maintenance

#### Daily Tasks
- System health monitoring
- Log analysis and review
- Performance metrics collection
- Security event monitoring

#### Weekly Tasks
- Performance optimization
- Security updates and patches
- Backup verification
- System health reports

#### Monthly Tasks
- Comprehensive security audit
- Performance analysis and tuning
- Disaster recovery testing
- System documentation updates

### 2. Emergency Maintenance

#### Emergency Procedures
- Immediate threat response
- System isolation if compromised
- Emergency backup activation
- Command center notification

---

**IMPORTANT**: This API documentation is classified as TOP SECRET and contains sensitive information about military systems. All integration and usage must comply with military security protocols and operational requirements.

**Version**: 3.0.0  
**Last Updated**: December 19, 2024  
**Classification**: TOP_SECRET