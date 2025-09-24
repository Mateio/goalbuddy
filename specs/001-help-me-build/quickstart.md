# Quickstart: Physical Activity Tracking Mobile Application

This quickstart guide validates the core user scenarios from the feature specification through practical testing steps.

## Prerequisites

- React Native development environment set up
- iOS simulator (iOS 13+) or Android emulator (API 24+)
- Mock wearable device data for testing
- Sample GPS coordinates for route simulation

## User Scenario 1: Start New Exercise Session

**Test Steps:**
1. Launch the app on device/simulator
2. Navigate to the main tracking screen
3. Select "Running" as activity type
4. Tap "Start Session" button
5. Verify GPS tracking indicator appears
6. Check that session timer begins counting
7. Confirm wearable device connection status shows (if paired)

**Expected Results:**
- Session starts immediately with status "active"
- GPS tracking begins recording location points every 1-2 seconds
- Real-time statistics display: elapsed time, distance, current pace
- Battery optimization kicks in for background tracking

**API Test:**
```bash
curl -X POST http://localhost:3000/api/sessions \
  -H "Content-Type: application/json" \
  -d '{
    "activityType": "running",
    "plannedDuration": 1800
  }'
```

**Expected Response:** 201 Created with session object containing `id`, `status: "active"`, and `startTime`

## User Scenario 2: Create Session Segment with Timer

**Test Steps:**
1. During active session, tap "Add Segment"
2. Select "Timed Segment" 
3. Set duration to 10 minutes
4. Tap "Start Segment"
5. Observe countdown timer display
6. Wait for segment completion (or simulate time advance)
7. Verify automatic transition to next segment

**Expected Results:**
- Segment timer shows countdown from 10:00 to 0:00
- Visual indicator shows current segment progress
- Audio notification when segment completes
- Statistics are tracked separately for each segment

**API Test:**
```bash
curl -X POST http://localhost:3000/api/sessions/{sessionId}/segments \
  -H "Content-Type: application/json" \
  -d '{
    "segmentType": "timed",
    "targetDuration": 600
  }'
```

**Expected Response:** 201 Created with segment object containing `segmentIndex: 0` and `targetDuration: 600`

## User Scenario 3: View Progress Dashboard

**Test Steps:**
1. Complete at least 3 different exercise sessions over simulated time period
2. Create a fitness goal (e.g., "Run 10km this week")
3. Navigate to Progress/Dashboard screen
4. Verify visual graphs display session history
5. Check goal progress percentage calculation
6. Test different time period filters (week, month)

**Expected Results:**
- Line chart showing distance/time trends over time
- Progress bar indicating goal completion percentage  
- List of recent sessions with summary statistics
- Filtering works correctly for different time periods

**API Test:**
```bash
curl -X GET http://localhost:3000/api/goals/{goalId}/progress?period=week
```

**Expected Response:** 200 OK with progress data including `currentValue`, `progressPercentage`, and `progressHistory` array

## User Scenario 4: Schedule Training Session with Reminders

**Test Steps:**
1. Navigate to Schedule screen
2. Tap "Add Training Session"
3. Set title: "Morning Run"
4. Select date: tomorrow, time: 7:00 AM
5. Add two reminders: 1 hour before, 15 minutes before
6. Save the scheduled session
7. Advance system time to trigger reminder (or mock notification)
8. Verify notification appears with correct message

**Expected Results:**
- Training session appears in calendar/schedule view
- System notifications are scheduled correctly
- Reminder notifications appear at specified times
- Tapping notification opens app to start session

**API Test:**
```bash
curl -X POST http://localhost:3000/api/schedules \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Morning Run",
    "activityType": "running",
    "scheduledDateTime": "2025-09-25T07:00:00Z",
    "reminders": [
      {"offsetMinutes": 60, "message": "Morning run in 1 hour!"},
      {"offsetMinutes": 15, "message": "Morning run in 15 minutes!"}
    ]
  }'
```

**Expected Response:** 201 Created with schedule object and populated `reminders` array

## User Scenario 5: Audio Reward During Session

**Test Steps:**
1. Navigate to Rewards settings
2. Add an audiobook/playlist as reward
3. Associate reward with "Running" activity type
4. Enable "Session Lock" setting
5. Try to access audio content outside of session (should be blocked)
6. Start a running session
7. Verify audio content becomes accessible during session
8. Confirm content stops being accessible after session ends

**Expected Results:**
- Audio content is blocked when no active running session
- Content becomes available immediately when running session starts
- Audio controls integrate with system media player
- Content access revoked when session ends/pauses

## User Scenario 6: View Session on Map

**Test Steps:**
1. Complete an exercise session with GPS tracking
2. Navigate to session history
3. Select a completed session
4. Tap "View on Map" 
5. Verify GPS route is displayed as a path overlay
6. Check that session statistics appear in heads-up display
7. Test map zoom/pan functionality
8. Verify segment markers are shown if session had segments

**Expected Results:**
- Complete GPS route displayed as colored path on map
- Start/end markers clearly visible
- Statistics overlay shows: distance, time, pace, elevation (if available)
- Segment boundaries marked with different colors/icons
- Map performance is smooth during zoom/pan operations

## Integration Testing Scenarios

### GPS Signal Loss Recovery
1. Start session with good GPS signal
2. Move to area with poor GPS coverage (or simulate signal loss)
3. Return to area with good GPS coverage
4. Verify session continues tracking and data is preserved
5. Check that gaps in GPS data are handled gracefully

### Wearable Device Disconnection
1. Start session with connected Apple Watch/Fitbit
2. Simulate device disconnection mid-session  
3. Verify session continues with phone-only tracking
4. Reconnect wearable device
5. Confirm data sync resumes correctly

### Background App Behavior
1. Start exercise session
2. Switch to another app or lock phone screen
3. Leave in background for 10+ minutes
4. Return to app
5. Verify tracking continued in background
6. Check battery usage is reasonable

### Low Battery Handling
1. Start session with low device battery (<20%)
2. Verify app enters power-saving mode automatically
3. Check that critical tracking continues
4. Test graceful degradation of features (lower GPS frequency, reduced UI updates)

## Performance Validation

### Response Time Testing
- App launch: < 3 seconds to main screen
- Session start: < 1 second from tap to active tracking
- GPS updates: 1-5 second intervals based on activity type  
- UI updates: 60fps during active session
- Map rendering: < 2 seconds for session route display

### Memory Usage Testing
- Baseline app: < 50MB RAM usage
- Active session: < 100MB RAM usage
- Long session (2+ hours): < 200MB RAM usage
- Memory growth: < 5MB per hour of active tracking

### Battery Usage Testing
- GPS tracking: < 10% battery per hour
- Background operation: < 5% battery per hour
- Full workout session (1 hour): < 15% total battery drain

## Success Criteria

All user scenarios must complete successfully with:
- ✅ No app crashes or unhandled errors
- ✅ Data persistence across app restarts
- ✅ Smooth UI performance (>50fps average)
- ✅ Accurate GPS tracking (±5 meter accuracy)
- ✅ Reliable notification delivery
- ✅ Proper wearable device integration
- ✅ Battery usage within acceptable limits
- ✅ All API contracts returning expected responses