# Data Model: Physical Activity Tracking Mobile Application

## Core Entities

### User Profile
```typescript
interface UserProfile {
  id: string;                    // UUID primary key
  createdAt: Date;
  updatedAt: Date;
  preferences: {
    units: 'metric' | 'imperial';
    audioVolume: number;         // 0-100
    voiceAnnouncements: boolean;
    hapticFeedback: boolean;
    defaultActivityType: string;
  };
  devicePairings: WearableDevice[];
}
```

**Validation Rules**:
- ID must be valid UUID
- AudioVolume range: 0-100
- At least one devicePairing recommended but not required

### Exercise Session
```typescript
interface ExerciseSession {
  id: string;                    // UUID primary key
  userId: string;                // Foreign key to UserProfile
  activityType: 'running' | 'cycling' | 'hiking' | 'walking' | 'custom';
  startTime: Date;
  endTime?: Date;                // Null for active sessions
  status: 'active' | 'paused' | 'completed' | 'cancelled';
  isValid: boolean;              // User confirmation flag
  
  // GPS and tracking data
  gpsTrack: GPSPoint[];
  totalDistance: number;         // meters
  totalDuration: number;         // seconds
  averagePace: number;           // seconds per km
  
  // Health metrics
  averageHeartRate?: number;     // BPM
  maxHeartRate?: number;         // BPM
  caloriesBurned?: number;
  steps?: number;
  
  // Segments
  segments: SessionSegment[];
  
  // Rewards
  rewardContent?: RewardContent;
  
  createdAt: Date;
  updatedAt: Date;
}
```

**Validation Rules**:
- startTime <= endTime (if endTime exists)
- status transitions: active ↔ paused → completed/cancelled
- isValid can only be set to true by user confirmation
- totalDistance calculated from GPS points
- segments must be chronologically ordered

**State Transitions**:
- Created → Active (user starts session)
- Active ↔ Paused (user controls)
- Active/Paused → Completed (user confirms)
- Any → Cancelled (user cancels)

### Session Segment
```typescript
interface SessionSegment {
  id: string;                    // UUID primary key
  sessionId: string;             // Foreign key to ExerciseSession
  segmentIndex: number;          // Order within session (0-based)
  
  segmentType: 'timed' | 'distance' | 'open';
  targetDuration?: number;       // seconds (for timed segments)
  targetDistance?: number;       // meters (for distance segments)
  
  startTime: Date;
  endTime?: Date;
  isComplete: boolean;
  
  // Tracking data for this segment
  distance: number;              // meters
  duration: number;              // seconds
  averagePace: number;           // seconds per km
  gpsPoints: GPSPoint[];
  
  // Health metrics for this segment
  averageHeartRate?: number;
  maxHeartRate?: number;
  
  createdAt: Date;
}
```

**Validation Rules**:
- segmentIndex must be unique within session
- targetDuration OR targetDistance required based on segmentType
- startTime must be >= parent session startTime
- endTime must be <= parent session endTime (if exists)

### GPS Point
```typescript
interface GPSPoint {
  id: string;
  sessionId: string;             // Foreign key to ExerciseSession
  segmentId?: string;            // Foreign key to SessionSegment (optional)
  
  latitude: number;              // -90 to 90
  longitude: number;             // -180 to 180
  altitude?: number;             // meters
  accuracy: number;              // meters (GPS accuracy)
  speed?: number;                // m/s
  bearing?: number;              // degrees (0-360)
  
  timestamp: Date;
  recordedAt: Date;              // When app recorded the point
}
```

**Validation Rules**:
- Latitude: -90 ≤ lat ≤ 90
- Longitude: -180 ≤ lng ≤ 180  
- Accuracy > 0
- Speed ≥ 0 (if provided)
- Bearing: 0 ≤ bearing < 360 (if provided)

### Fitness Goal
```typescript
interface FitnessGoal {
  id: string;                    // UUID primary key
  userId: string;                // Foreign key to UserProfile
  
  title: string;                 // "Run 5K in under 25 minutes"
  description?: string;
  goalType: 'distance' | 'time' | 'frequency' | 'pace' | 'custom';
  
  // Target metrics
  targetValue: number;           // Based on goalType
  targetUnit: string;            // 'km', 'minutes', 'sessions/week', 'min/km'
  timeframe: 'daily' | 'weekly' | 'monthly' | 'yearly' | 'absolute';
  
  // Progress tracking
  currentValue: number;
  progressPercentage: number;    // 0-100, calculated field
  
  startDate: Date;
  targetDate?: Date;             // For absolute goals
  isActive: boolean;
  isAchieved: boolean;
  
  // Related sessions for progress calculation
  relatedActivityTypes: string[];
  
  createdAt: Date;
  updatedAt: Date;
}
```

**Validation Rules**:
- targetValue > 0
- currentValue ≥ 0
- progressPercentage calculated as (currentValue / targetValue) * 100
- targetDate > startDate (if provided)
- relatedActivityTypes must contain valid activity types

### Training Schedule
```typescript
interface TrainingSchedule {
  id: string;                    // UUID primary key
  userId: string;                // Foreign key to UserProfile
  
  title: string;                 // "Morning Run"
  activityType: string;
  scheduledDateTime: Date;
  
  // Planned session parameters
  plannedDuration?: number;      // seconds
  plannedDistance?: number;      // meters
  notes?: string;
  
  // Reminder configuration
  reminders: ScheduleReminder[];
  
  // Execution tracking
  status: 'scheduled' | 'started' | 'completed' | 'missed' | 'cancelled';
  actualSessionId?: string;      // Foreign key to ExerciseSession (if completed)
  
  createdAt: Date;
  updatedAt: Date;
}
```

**State Transitions**:
- Scheduled → Started (user begins session)
- Started → Completed (session finished)
- Scheduled → Missed (time passed without starting)
- Any → Cancelled (user cancels)

### Schedule Reminder
```typescript
interface ScheduleReminder {
  id: string;
  scheduleId: string;            // Foreign key to TrainingSchedule
  
  reminderTime: Date;            // Calculated from schedule time + offset
  offsetMinutes: number;         // How many minutes before (negative = after)
  message: string;
  
  status: 'pending' | 'sent' | 'cancelled';
  sentAt?: Date;
  
  createdAt: Date;
}
```

**Validation Rules**:
- reminderTime = scheduleDateTime - (offsetMinutes * 60000)
- offsetMinutes can be negative (reminder after scheduled time)

### Reward Content
```typescript
interface RewardContent {
  id: string;
  userId: string;                // Foreign key to UserProfile
  
  title: string;                 // "Sci-Fi Audiobook Collection"
  contentType: 'audiobook' | 'podcast' | 'playlist' | 'music';
  
  // Access control
  associatedActivityTypes: string[];
  isSessionLocked: boolean;      // Can only access during sessions
  
  // Content metadata
  duration?: number;             // seconds (for audio content)
  episodeCount?: number;         // For podcasts/series
  filePath?: string;             // Local storage path
  streamingUrl?: string;         // External content URL
  
  // Usage tracking
  totalPlayTime: number;         // seconds
  lastAccessedAt?: Date;
  
  isActive: boolean;
  createdAt: Date;
  updatedAt: Date;
}
```

**Validation Rules**:
- At least one associatedActivityType required
- filePath OR streamingUrl required (but not both)
- totalPlayTime ≥ 0

### Wearable Device
```typescript
interface WearableDevice {
  id: string;
  userId: string;                // Foreign key to UserProfile
  
  deviceType: 'apple_watch' | 'fitbit' | 'garmin' | 'generic_ble';
  deviceName: string;            // "Apple Watch Series 8"
  deviceId: string;              // Platform-specific device identifier
  
  // Connection status
  isConnected: boolean;
  lastConnectedAt?: Date;
  connectionMethod: 'healthkit' | 'google_fit' | 'bluetooth_le' | 'companion_app';
  
  // Supported data types
  supportedMetrics: string[];    // ['heart_rate', 'steps', 'calories', 'distance']
  
  // Sync status
  lastSyncAt?: Date;
  syncStatus: 'synced' | 'pending' | 'error';
  
  isActive: boolean;
  createdAt: Date;
  updatedAt: Date;
}
```

**Validation Rules**:
- deviceId must be unique per user
- supportedMetrics must contain valid metric names
- isConnected = false if lastConnectedAt is > 1 hour ago

## Relationships

1. **User Profile** → **Exercise Sessions** (1:N)
2. **Exercise Session** → **Session Segments** (1:N)  
3. **Exercise Session** → **GPS Points** (1:N)
4. **Session Segment** → **GPS Points** (1:N)
5. **User Profile** → **Fitness Goals** (1:N)
6. **User Profile** → **Training Schedules** (1:N)
7. **Training Schedule** → **Schedule Reminders** (1:N)
8. **Training Schedule** → **Exercise Session** (1:1, optional)
9. **User Profile** → **Reward Content** (1:N)
10. **Exercise Session** → **Reward Content** (N:1, optional)
11. **User Profile** → **Wearable Devices** (1:N)

## Database Indices

**Performance-critical indices**:
- ExerciseSession: (userId, startTime)
- GPSPoint: (sessionId, timestamp)  
- GPSPoint: (segmentId, timestamp)
- TrainingSchedule: (userId, scheduledDateTime)
- ScheduleReminder: (reminderTime, status)
- FitnessGoal: (userId, isActive)