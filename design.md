# Design Document: AI-Powered Post-Flight Intelligence Platform for Agricultural Drones

## Overview

The AI-Powered Post-Flight Intelligence Platform is an offline-first, open-source system that transforms agricultural drone telemetry into actionable intelligence. The platform uses embedded AI models to analyze flight behavior, verify mission completion, evaluate spray efficiency, and generate decision-ready reports—all without requiring internet connectivity.

### Design Philosophy

1. **Offline-First**: All processing, storage, and AI inference happens locally
2. **Modular Architecture**: Independent analyzers that can be extended or replaced
3. **Privacy by Design**: No data leaves the user's system
4. **Resource Efficient**: Optimized for modest hardware common in agricultural settings
5. **User-Centric**: Complex analysis presented through simple, actionable insights

### Technology Stack

- **Backend**: Python 3.9+ (cross-platform, rich ecosystem for data processing and ML)
- **Database**: SQLite (embedded, zero-configuration, reliable)
- **AI/ML**: scikit-learn, NumPy, SciPy (lightweight, no GPU required)
- **Geospatial**: GeoPandas, Shapely (mission verification and coverage analysis)
- **Web Framework**: Flask (lightweight local web server for dashboard)
- **Frontend**: HTML5, CSS3, JavaScript with Chart.js (no build step, works offline)
- **Log Parsing**: pymavlink, custom parsers for DJI and ArduPilot formats
- **Report Generation**: ReportLab (PDF generation), Matplotlib (visualizations)

## Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     User Interface Layer                     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   Dashboard  │  │ Report Viewer│  │  Settings    │      │
│  │   (Web UI)   │  │              │  │              │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                    Application Layer                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   Report     │  │  Dashboard   │  │   Export     │      │
│  │  Generator   │  │   Service    │  │   Service    │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                     Analysis Layer                           │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   Flight     │  │   Mission    │  │    Spray     │      │
│  │  Analyzer    │  │  Verifier    │  │  Evaluator   │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
│  ┌──────────────┐  ┌──────────────┐                        │
│  │ Performance  │  │   Anomaly    │                        │
│  │   Scorer     │  │   Detector   │                        │
│  └──────────────┘  └──────────────┘                        │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                      Data Layer                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │     Log      │  │   Mission    │  │   Analysis   │      │
│  │   Ingestion  │  │    Store     │  │    Store     │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
│  ┌──────────────┐  ┌──────────────┐                        │
│  │   Parser     │  │   Database   │                        │
│  │   Registry   │  │   (SQLite)   │                        │
│  └──────────────┘  └──────────────┘                        │
└─────────────────────────────────────────────────────────────┘
```

### Component Interaction Flow

```
1. Log Detection → 2. Parsing → 3. Storage → 4. Analysis → 5. Reporting → 6. Visualization

File System Watch → Parser Registry → Mission Store → Analyzer Pipeline → Report Generator → Dashboard
```

## Components and Interfaces

### 1. Log Ingestion System

**Purpose**: Automatically detect, validate, and import drone telemetry logs.

**Components**:
- **FileWatcher**: Monitors configured directories for new log files
- **LogValidator**: Validates file format and integrity
- **ParserRegistry**: Maps file formats to appropriate parsers
- **LogImporter**: Orchestrates the ingestion process

**Interfaces**:

```python
class LogImporter:
    def watch_directory(self, path: str) -> None:
        """Start monitoring directory for new log files"""
        
    def import_log(self, file_path: str) -> ImportResult:
        """Import a single log file"""
        
    def get_import_status(self, import_id: str) -> ImportStatus:
        """Check status of an import operation"""

class Parser(ABC):
    @abstractmethod
    def can_parse(self, file_path: str) -> bool:
        """Determine if this parser can handle the file"""
        
    @abstractmethod
    def parse(self, file_path: str) -> TelemetryData:
        """Parse log file into normalized telemetry data"""
        
    @abstractmethod
    def get_format_name(self) -> str:
        """Return the format name (e.g., 'MAVLink', 'DJI')"""
```

**Key Algorithms**:
- File format detection using magic bytes and header inspection
- Streaming parser for large log files (process in chunks)
- Checksum validation for data integrity

### 2. Flight Analyzer

**Purpose**: Analyze flight behavior and detect anomalies using AI/ML techniques.

**Components**:
- **StabilityAnalyzer**: Detects unstable flight patterns
- **AltitudeMonitor**: Identifies altitude deviations
- **SpeedMonitor**: Detects speed anomalies
- **BatteryAnalyzer**: Monitors battery health and critical events
- **AnomalyDetector**: ML-based anomaly detection

**Interfaces**:

```python
class FlightAnalyzer:
    def analyze_flight(self, telemetry: TelemetryData) -> FlightAnalysis:
        """Perform comprehensive flight analysis"""
        
    def detect_anomalies(self, telemetry: TelemetryData) -> List[Anomaly]:
        """Detect flight anomalies"""
        
    def calculate_stability_score(self, telemetry: TelemetryData) -> float:
        """Calculate flight stability score (0-100)"""

class Anomaly:
    type: AnomalyType  # ALTITUDE, SPEED, BATTERY, STABILITY
    severity: Severity  # LOW, MEDIUM, HIGH, CRITICAL
    timestamp: datetime
    location: GPSCoordinate
    description: str
    metrics: Dict[str, float]
```

**AI/ML Approach**:

1. **Stability Detection**: 
   - Calculate rolling statistics (mean, std dev) for acceleration and angular velocity
   - Use Isolation Forest algorithm to detect outlier patterns
   - Threshold-based detection for excessive oscillation (>2 std dev from mean)

2. **Altitude Anomaly Detection**:
   - Compare actual altitude against planned altitude (if available)
   - Detect sudden altitude changes (>2m in <1 second)
   - Flag sustained deviations (>2m for >10 seconds)

3. **Speed Anomaly Detection**:
   - Define safe speed envelopes based on mission type
   - Detect excessive speed (>15 m/s for spray missions)
   - Identify rapid acceleration/deceleration events

4. **Battery Analysis**:
   - Track voltage drop rate
   - Detect critical voltage events (<3.3V per cell)
   - Predict remaining flight time using linear regression

### 3. Mission Verifier

**Purpose**: Compare planned mission against actual flight path and identify coverage gaps.

**Components**:
- **PathComparator**: Compares planned vs actual trajectories
- **CoverageAnalyzer**: Calculates area coverage
- **GapDetector**: Identifies uncovered areas
- **DeviationCalculator**: Measures path deviations

**Interfaces**:

```python
class MissionVerifier:
    def verify_mission(self, 
                      telemetry: TelemetryData, 
                      mission_plan: MissionPlan) -> MissionVerification:
        """Verify mission completion against plan"""
        
    def calculate_coverage(self, 
                          telemetry: TelemetryData, 
                          mission_plan: MissionPlan) -> CoverageReport:
        """Calculate area coverage percentage"""
        
    def find_gaps(self, 
                 telemetry: TelemetryData, 
                 mission_plan: MissionPlan) -> List[CoverageGap]:
        """Identify coverage gaps"""

class CoverageGap:
    location: Polygon  # GeoJSON polygon
    area_sqm: float
    center: GPSCoordinate
    severity: Severity
```

**Key Algorithms**:

1. **Path Comparison**:
   - Use Hausdorff distance to measure path deviation
   - Calculate Fréchet distance for trajectory similarity
   - Identify segments with >5m deviation

2. **Coverage Calculation**:
   - Buffer actual flight path by spray width (typically 4-6m)
   - Create polygon union of all buffered segments
   - Calculate intersection with planned area using Shapely
   - Coverage % = (Covered Area / Planned Area) × 100

3. **Gap Detection**:
   - Subtract covered polygon from planned polygon
   - Identify resulting polygons as gaps
   - Filter gaps smaller than minimum threshold (e.g., 10 sqm)

### 4. Spray Evaluator

**Purpose**: Evaluate spray efficiency and identify waste or missed applications.

**Components**:
- **SprayTimeCalculator**: Calculates active spray time
- **EfficiencyAnalyzer**: Measures spray efficiency
- **WasteDetector**: Identifies spray waste events
- **DriftAssessor**: Assesses spray drift risk

**Interfaces**:

```python
class SprayEvaluator:
    def evaluate_spray(self, 
                      telemetry: TelemetryData, 
                      mission_plan: MissionPlan) -> SprayEvaluation:
        """Evaluate spray efficiency"""
        
    def calculate_efficiency(self, telemetry: TelemetryData) -> float:
        """Calculate spray efficiency percentage"""
        
    def detect_waste(self, 
                    telemetry: TelemetryData, 
                    mission_plan: MissionPlan) -> List[WasteEvent]:
        """Detect spray waste events"""

class WasteEvent:
    type: WasteType  # OUTSIDE_ZONE, MISSED_ZONE, DRIFT
    timestamp: datetime
    location: GPSCoordinate
    estimated_volume_ml: float
    description: str
```

**Key Algorithms**:

1. **Efficiency Calculation**:
   - Spray Efficiency = (Effective Spray Time / Total Mission Time) × 100
   - Effective Spray Time = time when spray is active AND inside planned zone
   - Identify spray-on events outside treatment zone
   - Identify spray-off events inside treatment zone

2. **Waste Detection**:
   - Cross-reference spray status with GPS location
   - Flag spray activity outside planned polygons
   - Estimate wasted volume using flow rate and duration

3. **Drift Assessment**:
   - If wind data available, calculate drift potential
   - Use Gaussian plume model for drift estimation
   - Flag high-risk segments (wind >15 km/h)

### 5. Performance Scorer

**Purpose**: Calculate overall mission performance score.

**Components**:
- **ScoreCalculator**: Computes weighted performance score
- **MetricAggregator**: Aggregates individual metrics
- **TrendAnalyzer**: Tracks performance trends over time

**Interfaces**:

```python
class PerformanceScorer:
    def calculate_score(self, 
                       flight_analysis: FlightAnalysis,
                       mission_verification: MissionVerification,
                       spray_evaluation: SprayEvaluation) -> PerformanceScore:
        """Calculate overall performance score"""
        
    def get_score_breakdown(self, score: PerformanceScore) -> ScoreBreakdown:
        """Get detailed breakdown of score components"""
        
    def analyze_trends(self, drone_id: str, days: int) -> TrendAnalysis:
        """Analyze performance trends over time"""

class PerformanceScore:
    overall_score: float  # 0-100
    safety_score: float  # 0-100 (40% weight)
    completion_score: float  # 0-100 (30% weight)
    efficiency_score: float  # 0-100 (20% weight)
    stability_score: float  # 0-100 (10% weight)
    timestamp: datetime
    mission_id: str
```

**Scoring Formula**:

```
Overall Score = (Safety × 0.40) + (Completion × 0.30) + (Efficiency × 0.20) + (Stability × 0.10)

Where:
- Safety = 100 - (Critical Anomalies × 30 + High Anomalies × 15 + Medium Anomalies × 5)
- Completion = Coverage Percentage
- Efficiency = Spray Efficiency Percentage
- Stability = 100 - (Instability Events × 10)

Clamped to [0, 100] range
```

### 6. Report Generator

**Purpose**: Generate human-readable reports with actionable recommendations.

**Components**:
- **ReportBuilder**: Constructs report structure
- **RecommendationEngine**: Generates actionable recommendations
- **VisualizationGenerator**: Creates charts and maps
- **PDFExporter**: Exports reports to PDF
- **JSONExporter**: Exports structured data

**Interfaces**:

```python
class ReportGenerator:
    def generate_report(self, 
                       mission_id: str, 
                       format: ReportFormat) -> Report:
        """Generate mission report"""
        
    def generate_recommendations(self, 
                                analysis_results: AnalysisResults) -> List[Recommendation]:
        """Generate actionable recommendations"""
        
    def export_report(self, report: Report, output_path: str) -> None:
        """Export report to file"""

class Recommendation:
    priority: Priority  # HIGH, MEDIUM, LOW
    category: Category  # SAFETY, EFFICIENCY, MAINTENANCE
    title: str
    description: str
    action_items: List[str]
```

**Report Structure**:

1. **Executive Summary**: Key metrics and overall score
2. **Mission Overview**: Date, drone, pilot, field, duration
3. **Flight Analysis**: Anomalies, stability assessment
4. **Mission Verification**: Coverage map, gaps, deviations
5. **Spray Efficiency**: Efficiency metrics, waste events
6. **Performance Score**: Breakdown and trends
7. **Recommendations**: Prioritized action items
8. **Appendix**: Detailed telemetry charts

**Recommendation Engine Logic**:

```python
def generate_recommendations(analysis: AnalysisResults) -> List[Recommendation]:
    recommendations = []
    
    # Safety recommendations
    if analysis.critical_anomalies > 0:
        recommendations.append(Recommendation(
            priority=HIGH,
            category=SAFETY,
            title="Critical flight anomalies detected",
            description="Multiple critical anomalies indicate potential safety issues",
            action_items=[
                "Inspect drone for mechanical issues",
                "Review pilot technique",
                "Consider recalibration"
            ]
        ))
    
    # Efficiency recommendations
    if analysis.spray_efficiency < 70:
        recommendations.append(Recommendation(
            priority=MEDIUM,
            category=EFFICIENCY,
            title="Low spray efficiency detected",
            description=f"Spray efficiency of {analysis.spray_efficiency}% is below optimal",
            action_items=[
                "Review spray timing relative to flight path",
                "Check spray system calibration",
                "Optimize flight speed for spray application"
            ]
        ))
    
    # Coverage recommendations
    if analysis.coverage_percentage < 95:
        gaps = analysis.coverage_gaps
        recommendations.append(Recommendation(
            priority=HIGH,
            category=EFFICIENCY,
            title=f"{len(gaps)} coverage gaps detected",
            description=f"Mission covered {analysis.coverage_percentage}% of planned area",
            action_items=[
                f"Re-fly mission to cover {sum(g.area_sqm for g in gaps)} sqm",
                "Review mission plan for adequate overlap",
                "Check GPS accuracy and signal quality"
            ]
        ))
    
    return sorted(recommendations, key=lambda r: r.priority)
```

### 7. Dashboard Service

**Purpose**: Provide web-based user interface for viewing insights and reports.

**Components**:
- **FlaskApp**: Local web server
- **APIEndpoints**: REST API for data access
- **AuthenticationService**: User authentication
- **SessionManager**: Session management

**Interfaces**:

```python
class DashboardService:
    def start_server(self, host: str, port: int) -> None:
        """Start local web server"""
        
    def stop_server(self) -> None:
        """Stop web server"""
        
    def get_missions(self, filters: MissionFilters) -> List[MissionSummary]:
        """Get list of missions with filters"""
        
    def get_mission_details(self, mission_id: str) -> MissionDetails:
        """Get detailed mission analysis"""
        
    def get_fleet_statistics(self, filters: FleetFilters) -> FleetStatistics:
        """Get fleet-wide statistics"""
```

**API Endpoints**:

```
GET  /api/missions                    # List missions
GET  /api/missions/{id}               # Mission details
GET  /api/missions/{id}/report        # Mission report
GET  /api/fleet/statistics            # Fleet statistics
GET  /api/drones                      # List drones
GET  /api/drones/{id}/performance     # Drone performance trends
POST /api/missions/import             # Manual import
GET  /api/settings                    # Get settings
PUT  /api/settings                    # Update settings
```

**Frontend Architecture**:

- Single-page application (SPA) using vanilla JavaScript
- Chart.js for performance charts and trends
- Leaflet.js for interactive maps
- Responsive design for tablet use in field
- Offline-capable (service worker for caching)

## Data Models

### TelemetryData

```python
@dataclass
class TelemetryData:
    mission_id: str
    drone_id: str
    log_format: str
    start_time: datetime
    end_time: datetime
    duration_seconds: float
    
    # Time-series data (aligned by timestamp)
    timestamps: List[datetime]
    latitudes: List[float]
    longitudes: List[float]
    altitudes: List[float]  # meters above ground
    speeds: List[float]  # m/s
    headings: List[float]  # degrees
    battery_voltages: List[float]  # volts
    battery_currents: List[float]  # amps
    spray_status: List[bool]  # True = spraying
    
    # Optional data
    accelerations: Optional[List[Vector3]]
    angular_velocities: Optional[List[Vector3]]
    wind_speeds: Optional[List[float]]
    wind_directions: Optional[List[float]]
    
    # Metadata
    pilot_name: Optional[str]
    field_name: Optional[str]
    mission_type: Optional[str]
```

### MissionPlan

```python
@dataclass
class MissionPlan:
    plan_id: str
    name: str
    created_at: datetime
    
    # Planned route
    waypoints: List[Waypoint]
    planned_altitude: float
    planned_speed: float
    
    # Treatment area
    treatment_zones: List[Polygon]  # GeoJSON polygons
    total_area_sqm: float
    
    # Spray parameters
    spray_width_m: float
    flow_rate_ml_per_sec: float
    target_application_rate: float  # L/hectare
    
    # Metadata
    crop_type: Optional[str]
    chemical_type: Optional[str]
```

### FlightAnalysis

```python
@dataclass
class FlightAnalysis:
    mission_id: str
    analyzed_at: datetime
    
    # Anomalies
    anomalies: List[Anomaly]
    critical_count: int
    high_count: int
    medium_count: int
    low_count: int
    
    # Stability metrics
    stability_score: float
    avg_acceleration: float
    max_acceleration: float
    oscillation_events: int
    
    # Altitude metrics
    altitude_deviations: List[AltitudeDeviation]
    avg_altitude_error: float
    max_altitude_error: float
    
    # Speed metrics
    speed_violations: List[SpeedViolation]
    avg_speed: float
    max_speed: float
    
    # Battery metrics
    battery_health: BatteryHealth
    critical_battery_events: int
```

### MissionVerification

```python
@dataclass
class MissionVerification:
    mission_id: str
    verified_at: datetime
    
    # Coverage metrics
    planned_area_sqm: float
    covered_area_sqm: float
    coverage_percentage: float
    
    # Gaps
    coverage_gaps: List[CoverageGap]
    total_gap_area_sqm: float
    
    # Path metrics
    avg_path_deviation_m: float
    max_path_deviation_m: float
    deviation_segments: List[DeviationSegment]
    
    # Completion status
    is_complete: bool  # True if coverage >= 95%
    completion_status: CompletionStatus
```

### SprayEvaluation

```python
@dataclass
class SprayEvaluation:
    mission_id: str
    evaluated_at: datetime
    
    # Efficiency metrics
    total_spray_time_sec: float
    effective_spray_time_sec: float
    spray_efficiency_pct: float
    
    # Waste metrics
    waste_events: List[WasteEvent]
    estimated_waste_ml: float
    waste_percentage: float
    
    # Application metrics
    actual_application_rate: float  # L/hectare
    target_application_rate: float
    application_uniformity: float  # 0-1
    
    # Drift assessment
    drift_risk_segments: List[DriftRiskSegment]
    high_drift_risk_pct: float
```

### Database Schema

```sql
-- Missions table
CREATE TABLE missions (
    mission_id TEXT PRIMARY KEY,
    drone_id TEXT NOT NULL,
    pilot_name TEXT,
    field_name TEXT,
    mission_type TEXT,
    start_time TIMESTAMP NOT NULL,
    end_time TIMESTAMP NOT NULL,
    duration_seconds REAL,
    log_format TEXT,
    log_file_path TEXT,
    imported_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_drone_id (drone_id),
    INDEX idx_start_time (start_time)
);

-- Telemetry table (time-series data)
CREATE TABLE telemetry (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    mission_id TEXT NOT NULL,
    timestamp TIMESTAMP NOT NULL,
    latitude REAL NOT NULL,
    longitude REAL NOT NULL,
    altitude REAL NOT NULL,
    speed REAL NOT NULL,
    heading REAL,
    battery_voltage REAL,
    battery_current REAL,
    spray_status BOOLEAN,
    FOREIGN KEY (mission_id) REFERENCES missions(mission_id),
    INDEX idx_mission_timestamp (mission_id, timestamp)
);

-- Mission plans table
CREATE TABLE mission_plans (
    plan_id TEXT PRIMARY KEY,
    name TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    waypoints_json TEXT NOT NULL,  -- JSON array
    treatment_zones_geojson TEXT NOT NULL,  -- GeoJSON
    planned_altitude REAL,
    planned_speed REAL,
    spray_width_m REAL,
    flow_rate_ml_per_sec REAL
);

-- Analysis results table
CREATE TABLE analysis_results (
    analysis_id TEXT PRIMARY KEY,
    mission_id TEXT NOT NULL,
    analyzed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    flight_analysis_json TEXT,  -- JSON serialized FlightAnalysis
    mission_verification_json TEXT,  -- JSON serialized MissionVerification
    spray_evaluation_json TEXT,  -- JSON serialized SprayEvaluation
    performance_score REAL,
    FOREIGN KEY (mission_id) REFERENCES missions(mission_id),
    INDEX idx_mission_id (mission_id)
);

-- Anomalies table
CREATE TABLE anomalies (
    anomaly_id TEXT PRIMARY KEY,
    mission_id TEXT NOT NULL,
    anomaly_type TEXT NOT NULL,
    severity TEXT NOT NULL,
    timestamp TIMESTAMP NOT NULL,
    latitude REAL,
    longitude REAL,
    description TEXT,
    metrics_json TEXT,  -- JSON object
    FOREIGN KEY (mission_id) REFERENCES missions(mission_id),
    INDEX idx_mission_severity (mission_id, severity)
);

-- Performance scores table
CREATE TABLE performance_scores (
    score_id TEXT PRIMARY KEY,
    mission_id TEXT NOT NULL,
    calculated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    overall_score REAL NOT NULL,
    safety_score REAL NOT NULL,
    completion_score REAL NOT NULL,
    efficiency_score REAL NOT NULL,
    stability_score REAL NOT NULL,
    FOREIGN KEY (mission_id) REFERENCES missions(mission_id),
    INDEX idx_mission_id (mission_id)
);

-- Reports table
CREATE TABLE reports (
    report_id TEXT PRIMARY KEY,
    mission_id TEXT NOT NULL,
    generated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    format TEXT NOT NULL,  -- 'PDF' or 'JSON'
    file_path TEXT NOT NULL,
    FOREIGN KEY (mission_id) REFERENCES missions(mission_id)
);
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

