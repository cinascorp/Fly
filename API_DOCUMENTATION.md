# SPOF Counter-Drone Operations System - API Documentation

## Overview

The SPOF Counter-Drone Operations System provides a comprehensive REST API for managing counter-drone operations, including detection, jamming, capture, and redirection capabilities. This API is designed for military-grade security and real-time operations.

**Base URL**: `https://api.spof-counterdrone.mil/v2`
**Authentication**: Bearer Token + Multi-Factor Authentication
**Rate Limiting**: 1000 requests per minute per API key
**Response Format**: JSON
**API Version**: 2.0.0

## Authentication

### Authentication Headers

```http
Authorization: Bearer <access_token>
X-API-Key: <api_key>
X-Request-ID: <unique_request_id>
X-Timestamp: <unix_timestamp>
```

### Multi-Factor Authentication

For sensitive operations, additional authentication factors are required:

```http
X-MFA-Token: <mfa_token>
X-Smart-Card: <smart_card_data>
X-Biometric: <biometric_hash>
```

## Endpoints

### 1. System Status

#### Get System Health
```http
GET /system/health
```

**Response:**
```json
{
  "status": "OPERATIONAL",
  "timestamp": "2024-12-19T10:00:00Z",
  "components": {
    "detection": {
      "status": "ACTIVE",
      "uptime": "99.8%",
      "lastMaintenance": "2024-12-18T08:00:00Z"
    },
    "jamming": {
      "status": "READY",
      "powerOutput": "850W",
      "range": "5.2km"
    },
    "capture": {
      "status": "ACTIVE",
      "successRate": "87%",
      "activeOperations": 3
    },
    "ai": {
      "status": "ACTIVE",
      "model": "THREAT_ASSESSMENT_V2",
      "accuracy": "98.5%"
    }
  }
}
```

#### Get System Configuration
```http
GET /system/config
```

**Response:**
```json
{
  "version": "2.0.0",
  "classification": "MILITARY_GRADE",
  "features": {
    "detection": true,
    "jamming": true,
    "capture": true,
    "redirection": true,
    "ai": true
  },
  "limits": {
    "maxConcurrentOperations": 50,
    "maxJammingRange": "10km",
    "maxDetectionRange": "50km"
  }
}
```

### 2. Drone Detection

#### Get Active Threats
```http
GET /detection/threats
```

**Query Parameters:**
- `status`: Filter by threat status (active, neutralized, captured)
- `threatLevel`: Filter by threat level (low, medium, high, critical)
- `type`: Filter by drone type (suicide, surveillance, commercial)
- `radius`: Search radius in kilometers (default: 50km)
- `limit`: Maximum number of results (default: 100)

**Response:**
```json
{
  "threats": [
    {
      "id": "DRONE-001",
      "type": "SUICIDE_MICRO_DRONE",
      "threatLevel": "HIGH",
      "status": "APPROACHING",
      "location": {
        "latitude": 24.7136,
        "longitude": 46.6753,
        "altitude": 150,
        "unit": "meters"
      },
      "speed": 45,
      "heading": 180,
      "confidence": 0.95,
      "detectedAt": "2024-12-19T10:00:00Z",
      "estimatedArrival": "2024-12-19T10:15:00Z"
    }
  ],
  "total": 1,
  "timestamp": "2024-12-19T10:00:00Z"
}
```

#### Get Threat Details
```http
GET /detection/threats/{threatId}
```

**Response:**
```json
{
  "id": "DRONE-001",
  "type": "SUICIDE_MICRO_DRONE",
  "threatLevel": "HIGH",
  "status": "APPROACHING",
  "location": {
    "latitude": 24.7136,
    "longitude": 46.6753,
    "altitude": 150,
    "unit": "meters"
  },
  "speed": 45,
  "heading": 180,
  "confidence": 0.95,
  "detectedAt": "2024-12-19T10:00:00Z",
  "estimatedArrival": "2024-12-19T10:15:00Z",
  "signature": {
    "rf": "2.4GHz_control_signal",
    "acoustic": "propeller_noise_pattern",
    "optical": "visual_identification",
    "radar": "cross_section_0.1m2"
  },
  "behavior": {
    "pattern": "DIRECT_APPROACH",
    "altitudeVariation": "low",
    "speedVariation": "low",
    "threatAssessment": "HIGH_PROBABILITY_SUICIDE_MISSION"
  },
  "history": [
    {
      "timestamp": "2024-12-19T09:45:00Z",
      "location": {
        "latitude": 24.6236,
        "longitude": 46.5853,
        "altitude": 200
      },
      "speed": 50,
      "heading": 180
    }
  ]
}
```

#### Start Detection Operation
```http
POST /detection/start
```

**Request Body:**
```json
{
  "operationType": "CONTINUOUS_MONITORING",
  "parameters": {
    "coverage": {
      "center": {
        "latitude": 24.7136,
        "longitude": 46.6753
      },
      "radius": 25,
      "unit": "kilometers"
    },
    "sensors": ["RADAR", "OPTICAL", "ACOUSTIC"],
    "aiEnabled": true,
    "alertThreshold": 0.8
  },
  "priority": "HIGH"
}
```

**Response:**
```json
{
  "operationId": "DET-2024-001",
  "status": "STARTED",
  "estimatedCompletion": "2024-12-19T18:00:00Z",
  "coverage": {
    "area": "1963.5",
    "unit": "square_kilometers"
  }
}
```

### 3. Signal Jamming

#### Activate Jamming
```http
POST /jamming/activate
```

**Request Body:**
```json
{
  "targets": ["DRONE-001", "DRONE-002"],
  "jammingType": "FULL_SPECTRUM",
  "parameters": {
    "frequencies": ["2.4GHz", "5.8GHz", "GPS_L1", "GPS_L2"],
    "power": 1000,
    "unit": "watts",
    "mode": "CONTINUOUS"
  },
  "duration": 300,
  "unit": "seconds"
}
```

**Response:**
```json
{
  "operationId": "JAM-2024-001",
  "status": "ACTIVE",
  "targets": ["DRONE-001", "DRONE-002"],
  "jammingStatus": {
    "rf": "ACTIVE",
    "gps": "ACTIVE",
    "wifi": "ACTIVE",
    "bluetooth": "ACTIVE"
  },
  "powerOutput": "1000W",
  "range": "5.2km",
  "estimatedEffectiveness": "95%"
}
```

#### Get Jamming Status
```http
GET /jamming/status
```

**Response:**
```json
{
  "active": true,
  "operations": [
    {
      "id": "JAM-2024-001",
      "targets": ["DRONE-001", "DRONE-002"],
      "status": "ACTIVE",
      "startedAt": "2024-12-19T10:00:00Z",
      "remainingTime": 240,
      "effectiveness": "95%"
    }
  ],
  "systemStatus": {
    "powerOutput": "1000W",
    "temperature": "45°C",
    "cooling": "NOMINAL"
  }
}
```

#### Stop Jamming
```http
POST /jamming/stop
```

**Request Body:**
```json
{
  "operationId": "JAM-2024-001",
  "reason": "THREAT_NEUTRALIZED"
}
```

### 4. Drone Capture

#### Initiate Capture
```http
POST /capture/initiate
```

**Request Body:**
```json
{
  "targetId": "DRONE-001",
  "captureMethod": "SIGNAL_HIJACKING",
  "parameters": {
    "approach": "GRADUAL",
    "timeout": 120,
    "fallback": "EMERGENCY_LANDING"
  },
  "priority": "CRITICAL"
}
```

**Response:**
```json
{
  "operationId": "CAP-2024-001",
  "targetId": "DRONE-001",
  "status": "INITIATED",
  "estimatedTime": 45,
  "unit": "seconds",
  "successProbability": "87%",
  "currentPhase": "SIGNAL_ANALYSIS"
}
```

#### Get Capture Status
```http
GET /capture/status/{operationId}
```

**Response:**
```json
{
  "operationId": "CAP-2024-001",
  "targetId": "DRONE-001",
  "status": "IN_PROGRESS",
  "progress": 65,
  "unit": "percent",
  "currentPhase": "SIGNAL_HIJACKING",
  "nextPhase": "NAVIGATION_OVERRIDE",
  "estimatedTimeRemaining": 16,
  "unit": "seconds",
  "successProbability": "87%",
  "riskLevel": "MEDIUM"
}
```

#### Abort Capture
```http
POST /capture/abort
```

**Request Body:**
```json
{
  "operationId": "CAP-2024-001",
  "reason": "THREAT_ESCALATION"
}
```

### 5. Safe Redirection

#### Redirect to Safe Zone
```http
POST /redirection/redirect
```

**Request Body:**
```json
{
  "droneIds": ["DRONE-001", "DRONE-002"],
  "targetZone": "ZONE_ALPHA",
  "parameters": {
    "altitude": {
      "min": 100,
      "max": 500,
      "unit": "meters"
    },
    "speed": 50,
    "unit": "km/h",
    "safetyMargin": 1000,
    "unit": "meters"
  }
}
```

**Response:**
```json
{
  "operationId": "RED-2024-001",
  "drones": ["DRONE-001", "DRONE-002"],
  "targetZone": "ZONE_ALPHA",
  "status": "REDIRECTING",
  "estimatedArrival": "2024-12-19T10:25:00Z",
  "route": {
    "distance": "8.5",
    "unit": "kilometers",
    "waypoints": 5,
    "safetyCheckpoints": 3
  }
}
```

#### Get Safe Zones
```http
GET /redirection/safe-zones
```

**Response:**
```json
{
  "safeZones": [
    {
      "id": "ZONE_ALPHA",
      "name": "Desert Zone Alpha",
      "coordinates": {
        "latitude": 24.7136,
        "longitude": 46.6753
      },
      "status": "READY",
      "capacity": 5,
      "currentOccupancy": 2,
      "preparationTime": 0,
      "unit": "minutes"
    }
  ]
}
```

### 6. Emergency Operations

#### Activate Emergency Protocol
```http
POST /emergency/activate
```

**Request Body:**
```json
{
  "protocol": "FULL_SYSTEM_ACTIVATION",
  "reason": "MULTIPLE_CRITICAL_THREATS",
  "parameters": {
    "evacuationRadius": 2.0,
    "unit": "kilometers",
    "priority": "IMMEDIATE"
  }
}
```

**Response:**
```json
{
  "protocol": "FULL_SYSTEM_ACTIVATION",
  "status": "ACTIVE",
  "timestamp": "2024-12-19T10:00:00Z",
  "actions": [
    "ALL_JAMMING_SYSTEMS_ACTIVATED",
    "CAPTURE_PROTOCOLS_ENGAGED",
    "EVACUATION_ORDERED",
    "COMMAND_CENTER_ALERTED"
  ],
  "estimatedResponseTime": "5",
  "unit": "seconds"
}
```

### 7. Mission Management

#### Create Mission
```http
POST /missions
```

**Request Body:**
```json
{
  "name": "Counter-Drone Operation Alpha",
  "type": "DRONE_INTERCEPT",
  "priority": "HIGH",
  "targets": ["DRONE-001", "DRONE-002"],
  "objectives": [
    "DETECT_HOSTILE_DRONES",
    "JAM_COMMUNICATIONS",
    "CAPTURE_AND_REDIRECT"
  ],
  "parameters": {
    "detectionRange": 25,
    "jammingPower": 1000,
    "captureTimeout": 120
  },
  "estimatedDuration": 1800,
  "unit": "seconds"
}
```

#### Get Mission Status
```http
GET /missions/{missionId}
```

**Response:**
```json
{
  "id": "MIS-2024-001",
  "name": "Counter-Drone Operation Alpha",
  "type": "DRONE_INTERCEPT",
  "status": "IN_PROGRESS",
  "progress": 75,
  "unit": "percent",
  "startedAt": "2024-12-19T09:30:00Z",
  "estimatedCompletion": "2024-12-19T10:00:00Z",
  "objectives": [
    {
      "description": "DETECT_HOSTILE_DRONES",
      "status": "COMPLETED",
      "completedAt": "2024-12-19T09:35:00Z"
    },
    {
      "description": "JAM_COMMUNICATIONS",
      "status": "IN_PROGRESS",
      "progress": 80
    },
    {
      "description": "CAPTURE_AND_REDIRECT",
      "status": "PENDING"
    }
  ]
}
```

### 8. Analytics and Reporting

#### Get System Metrics
```http
GET /analytics/metrics
```

**Query Parameters:**
- `timeframe`: Time period for metrics (1h, 24h, 7d, 30d)
- `metrics`: Specific metrics to retrieve (comma-separated)

**Response:**
```json
{
  "timeframe": "24h",
  "timestamp": "2024-12-19T10:00:00Z",
  "metrics": {
    "detection": {
      "accuracy": "98.5%",
      "threatsDetected": 12,
      "falsePositives": 1,
      "averageResponseTime": "2.3",
      "unit": "seconds"
    },
    "jamming": {
      "effectiveness": "95.2%",
      "dronesAffected": 8,
      "powerConsumption": "850W",
      "uptime": "99.8%"
    },
    "capture": {
      "successRate": "87.0%",
      "attempts": 10,
      "successful": 9,
      "averageTime": "42",
      "unit": "seconds"
    }
  }
}
```

#### Generate Report
```http
POST /analytics/reports
```

**Request Body:**
```json
{
  "reportType": "OPERATIONS_SUMMARY",
  "timeframe": {
    "start": "2024-12-19T00:00:00Z",
    "end": "2024-12-19T23:59:59Z"
  },
  "format": "PDF",
  "sections": [
    "THREAT_ANALYSIS",
    "SYSTEM_PERFORMANCE",
    "OPERATION_SUMMARY",
    "RECOMMENDATIONS"
  ]
}
```

## Error Handling

### Error Response Format

```json
{
  "error": {
    "code": "INVALID_REQUEST",
    "message": "Invalid request parameters",
    "details": {
      "field": "targetId",
      "issue": "Target drone not found"
    },
    "timestamp": "2024-12-19T10:00:00Z",
    "requestId": "req_123456789"
  }
}
```

### Common Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| `INVALID_REQUEST` | 400 | Invalid request parameters |
| `UNAUTHORIZED` | 401 | Authentication required |
| `FORBIDDEN` | 403 | Insufficient permissions |
| `NOT_FOUND` | 404 | Resource not found |
| `RATE_LIMITED` | 429 | Too many requests |
| `INTERNAL_ERROR` | 500 | Internal server error |
| `SERVICE_UNAVAILABLE` | 503 | Service temporarily unavailable |

## Rate Limiting

### Rate Limit Headers

```http
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 999
X-RateLimit-Reset: 1640000000
```

### Rate Limit Rules

- **Standard Operations**: 1000 requests per minute
- **High-Priority Operations**: 2000 requests per minute
- **Emergency Operations**: No rate limiting
- **Bulk Operations**: 100 requests per minute

## WebSocket API

### Real-Time Updates

Connect to WebSocket endpoint for real-time updates:

```javascript
const ws = new WebSocket('wss://api.spof-counterdrone.mil/v2/ws');

ws.onmessage = function(event) {
  const data = JSON.parse(event.data);
  
  switch(data.type) {
    case 'THREAT_DETECTED':
      console.log('New threat detected:', data.threat);
      break;
    case 'JAMMING_STATUS':
      console.log('Jamming status updated:', data.status);
      break;
    case 'CAPTURE_PROGRESS':
      console.log('Capture progress:', data.progress);
      break;
  }
};
```

### WebSocket Events

| Event | Description | Data Structure |
|-------|-------------|----------------|
| `THREAT_DETECTED` | New drone threat detected | Threat object |
| `THREAT_UPDATED` | Threat status or position updated | Threat object |
| `JAMMING_ACTIVATED` | Jamming system activated | Jamming status |
| `JAMMING_DEACTIVATED` | Jamming system deactivated | Jamming status |
| `CAPTURE_STARTED` | Drone capture operation started | Capture operation |
| `CAPTURE_PROGRESS` | Capture operation progress update | Progress object |
| `CAPTURE_COMPLETED` | Drone capture operation completed | Capture result |
| `REDIRECTION_STARTED` | Drone redirection started | Redirection operation |
| `EMERGENCY_ACTIVATED` | Emergency protocol activated | Emergency status |

## Security Considerations

### API Security Features

- **TLS 1.3 Encryption**: All communications encrypted in transit
- **API Key Rotation**: Keys automatically rotated every 30 days
- **Request Signing**: All requests cryptographically signed
- **IP Whitelisting**: API access restricted to authorized IP ranges
- **Audit Logging**: All API calls logged for security monitoring

### Best Practices

1. **Store API keys securely** - Never expose in client-side code
2. **Use HTTPS** - Always use secure connections
3. **Implement retry logic** - Handle temporary failures gracefully
4. **Monitor rate limits** - Respect API rate limiting
5. **Validate responses** - Always validate API responses
6. **Log operations** - Maintain audit trail of all operations

## SDKs and Libraries

### Official SDKs

- **JavaScript/Node.js**: `@spof/counterdrone-sdk`
- **Python**: `spof-counterdrone-python`
- **Java**: `spof-counterdrone-java`
- **C#**: `SPOF.CounterDrone.NET`

### Community Libraries

- **Go**: `github.com/community/spof-counterdrone-go`
- **Rust**: `crates.io/crates/spof-counterdrone`
- **PHP**: `composer require community/spof-counterdrone`

## Support and Documentation

### Resources

- **API Reference**: `https://docs.spof-counterdrone.mil/api`
- **SDK Documentation**: `https://docs.spof-counterdrone.mil/sdk`
- **Code Examples**: `https://github.com/spof/counterdrone-examples`
- **Support Portal**: `https://support.spof-counterdrone.mil`

### Contact Information

- **Technical Support**: `tech-support@spof-counterdrone.mil`
- **API Support**: `api-support@spof-counterdrone.mil`
- **Security Issues**: `security@spof-counterdrone.mil`
- **Emergency Support**: `+1-XXX-XXX-XXXX` (24/7)

---

**Note**: This API is designed for military and defense operations. All usage must comply with applicable laws and regulations. Access is restricted to authorized personnel only.