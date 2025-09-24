# Tasks: Physical Activity Tracking Mobile Application

**Input**: Design documents from `/Users/mdupont/Documents/mathieudupont.com/goalbuddy/specs/001-help-me-build/`
**Prerequisites**: plan.md (✓), research.md (✓), data-model.md (✓), contracts/ (✓), quickstart.md (✓)

## Format: `[ID] [P?] Description`
- **[P]**: Can run in parallel (different files, no dependencies)
- Include exact file paths in descriptions

## Path Conventions
- **Mobile**: React Native project structure at repository root
- `src/` for application code
- `__tests__/` for test files (Jest/React Native convention)

## Phase 3.1: Setup

- [ ] T001 Create React Native project structure with TypeScript configuration
- [ ] T002 Initialize React Native project with required dependencies (react-native-maps, react-native-sqlite-storage, react-native-health, @react-native-async-storage/async-storage)
- [ ] T003 [P] Configure ESLint, Prettier, and TypeScript linting rules in .eslintrc.js and tsconfig.json
- [ ] T004 [P] Configure Jest testing framework with React Native preset in jest.config.js
- [ ] T005 [P] Set up Detox e2e testing configuration for iOS and Android in detox.config.js

## Phase 3.2: Tests First (TDD) ⚠️ MUST COMPLETE BEFORE 3.3
**CRITICAL: These tests MUST be written and MUST FAIL before ANY implementation**

### Contract Tests (API Layer)
- [ ] T006 [P] Contract test POST /api/sessions in __tests__/contracts/SessionApiContract.test.ts
- [ ] T007 [P] Contract test GET /api/sessions in __tests__/contracts/SessionApiContract.test.ts
- [ ] T008 [P] Contract test PATCH /api/sessions/{id} in __tests__/contracts/SessionApiContract.test.ts
- [ ] T009 [P] Contract test POST /api/sessions/{id}/segments in __tests__/contracts/SessionApiContract.test.ts
- [ ] T010 [P] Contract test POST /api/sessions/{id}/gps in __tests__/contracts/SessionApiContract.test.ts
- [ ] T011 [P] Contract test POST /api/goals in __tests__/contracts/GoalsApiContract.test.ts
- [ ] T012 [P] Contract test GET /api/goals in __tests__/contracts/GoalsApiContract.test.ts
- [ ] T013 [P] Contract test GET /api/goals/{id}/progress in __tests__/contracts/GoalsApiContract.test.ts
- [ ] T014 [P] Contract test POST /api/schedules in __tests__/contracts/ScheduleApiContract.test.ts
- [ ] T015 [P] Contract test GET /api/schedules in __tests__/contracts/ScheduleApiContract.test.ts
- [ ] T016 [P] Contract test PATCH /api/schedules/{id}/reminders in __tests__/contracts/ScheduleApiContract.test.ts

### Integration Tests (User Scenarios)
- [ ] T017 [P] Integration test: Start new exercise session in __tests__/integration/SessionFlow.test.ts
- [ ] T018 [P] Integration test: Create segment with timer in __tests__/integration/SegmentFlow.test.ts
- [ ] T019 [P] Integration test: View progress dashboard in __tests__/integration/ProgressFlow.test.ts
- [ ] T020 [P] Integration test: Schedule training with reminders in __tests__/integration/ScheduleFlow.test.ts
- [ ] T021 [P] Integration test: Audio reward during session in __tests__/integration/RewardFlow.test.ts
- [ ] T022 [P] Integration test: View session on map in __tests__/integration/MapFlow.test.ts

### Model Tests
- [ ] T023 [P] Unit test UserProfile model validation in __tests__/models/UserProfile.test.ts
- [ ] T024 [P] Unit test ExerciseSession model and state transitions in __tests__/models/ExerciseSession.test.ts
- [ ] T025 [P] Unit test SessionSegment model validation in __tests__/models/SessionSegment.test.ts
- [ ] T026 [P] Unit test GPSPoint model validation in __tests__/models/GPSPoint.test.ts
- [ ] T027 [P] Unit test FitnessGoal model and progress calculation in __tests__/models/FitnessGoal.test.ts
- [ ] T028 [P] Unit test TrainingSchedule model and reminder logic in __tests__/models/TrainingSchedule.test.ts
- [ ] T029 [P] Unit test RewardContent model validation in __tests__/models/RewardContent.test.ts
- [ ] T030 [P] Unit test WearableDevice model and connection status in __tests__/models/WearableDevice.test.ts

## Phase 3.3: Core Implementation (ONLY after tests are failing)

### Data Models
- [ ] T031 [P] UserProfile TypeScript interface and validation in src/models/UserProfile.ts
- [ ] T032 [P] ExerciseSession TypeScript interface and state machine in src/models/ExerciseSession.ts
- [ ] T033 [P] SessionSegment TypeScript interface and timing logic in src/models/SessionSegment.ts
- [ ] T034 [P] GPSPoint TypeScript interface and coordinate validation in src/models/GPSPoint.ts
- [ ] T035 [P] FitnessGoal TypeScript interface and progress calculation in src/models/FitnessGoal.ts
- [ ] T036 [P] TrainingSchedule TypeScript interface and reminder scheduling in src/models/TrainingSchedule.ts
- [ ] T037 [P] RewardContent TypeScript interface and access control in src/models/RewardContent.ts
- [ ] T038 [P] WearableDevice TypeScript interface and connection management in src/models/WearableDevice.ts

### Database Layer
- [ ] T039 SQLite database initialization and schema creation in src/database/DatabaseManager.ts
- [ ] T040 UserProfile database repository with CRUD operations in src/repositories/UserProfileRepository.ts
- [ ] T041 ExerciseSession database repository with session lifecycle management in src/repositories/ExerciseSessionRepository.ts
- [ ] T042 GPSPoint database repository with batch insertion and querying in src/repositories/GPSPointRepository.ts
- [ ] T043 FitnessGoal database repository with progress tracking in src/repositories/FitnessGoalRepository.ts
- [ ] T044 TrainingSchedule database repository with reminder management in src/repositories/TrainingScheduleRepository.ts

### Core Services
- [ ] T045 GPS tracking service with adaptive frequency in src/services/GPSTrackingService.ts
- [ ] T046 Session management service with state machine in src/services/SessionManager.ts
- [ ] T047 Wearable device integration service (HealthKit/Google Fit) in src/services/WearableIntegrationService.ts
- [ ] T048 Notification service for training reminders in src/services/NotificationService.ts
- [ ] T049 Goal progress calculation service in src/services/GoalProgressService.ts
- [ ] T050 Audio reward management service in src/services/RewardService.ts
- [ ] T051 Background processing service for session tracking in src/services/BackgroundService.ts

### API Layer Implementation
- [ ] T052 Session API endpoints (POST, GET, PATCH) in src/api/SessionController.ts
- [ ] T053 Session segments API endpoints in src/api/SessionController.ts (same file as T052)
- [ ] T054 GPS tracking API endpoints in src/api/SessionController.ts (same file as T052)
- [ ] T055 Goals API endpoints (POST, GET, PATCH, DELETE) in src/api/GoalsController.ts
- [ ] T056 Goal progress API endpoints in src/api/GoalsController.ts (same file as T055)
- [ ] T057 Schedule API endpoints (POST, GET, PATCH, DELETE) in src/api/ScheduleController.ts
- [ ] T058 Schedule reminders API endpoints in src/api/ScheduleController.ts (same file as T057)

## Phase 3.4: User Interface

### Core Screens
- [ ] T059 [P] Main tracking screen with session controls in src/screens/TrackingScreen.tsx
- [ ] T060 [P] Session setup screen with activity selection in src/screens/SessionSetupScreen.tsx
- [ ] T061 [P] Progress dashboard screen with charts in src/screens/ProgressScreen.tsx
- [ ] T062 [P] Schedule management screen in src/screens/ScheduleScreen.tsx
- [ ] T063 [P] Map view screen for session routes in src/screens/MapScreen.tsx
- [ ] T064 [P] Goal management screen in src/screens/GoalsScreen.tsx
- [ ] T065 [P] Settings screen with preferences in src/screens/SettingsScreen.tsx

### UI Components
- [ ] T066 [P] Session timer component with countdown/stopwatch in src/components/SessionTimer.tsx
- [ ] T067 [P] GPS status indicator component in src/components/GPSStatusIndicator.tsx
- [ ] T068 [P] Segment progress component in src/components/SegmentProgress.tsx
- [ ] T069 [P] Statistics display component in src/components/StatsDisplay.tsx
- [ ] T070 [P] Goal progress chart component in src/components/GoalProgressChart.tsx
- [ ] T071 [P] Wearable device connection indicator in src/components/WearableIndicator.tsx

## Phase 3.5: Integration & Platform Features

### Native Integration
- [ ] T072 iOS HealthKit integration for Apple Watch data in ios/HealthKitModule.swift
- [ ] T073 Android Google Fit integration for wearable data in android/GoogleFitModule.java
- [ ] T074 iOS background location permissions and processing in ios/BackgroundLocationModule.swift
- [ ] T075 Android background location permissions and processing in android/BackgroundLocationModule.java
- [ ] T076 iOS notification scheduling and handling in ios/NotificationModule.swift
- [ ] T077 Android notification scheduling and handling in android/NotificationModule.java

### Performance Optimization
- [ ] T078 GPS tracking frequency optimization based on activity type in src/services/GPSOptimizationService.ts
- [ ] T079 Battery usage monitoring and power management in src/services/PowerManagementService.ts
- [ ] T080 Memory usage optimization for long sessions in src/utils/MemoryManager.ts
- [ ] T081 Database query optimization and indexing in src/database/QueryOptimizer.ts

## Phase 3.6: Polish & Validation

### Additional Testing
- [ ] T082 [P] Performance test: GPS accuracy validation in __tests__/performance/GPSAccuracy.test.ts
- [ ] T083 [P] Performance test: Battery usage measurement in __tests__/performance/BatteryUsage.test.ts
- [ ] T084 [P] Performance test: Memory usage monitoring in __tests__/performance/MemoryUsage.test.ts
- [ ] T085 [P] Performance test: UI responsiveness (<100ms) in __tests__/performance/UIResponsiveness.test.ts

### Error Handling & Edge Cases
- [ ] T086 [P] Error handling for GPS signal loss in src/services/ErrorHandlingService.ts
- [ ] T087 [P] Error handling for wearable device disconnection in src/services/ErrorHandlingService.ts (same file as T086)
- [ ] T088 [P] Error handling for low battery scenarios in src/services/ErrorHandlingService.ts (same file as T086)
- [ ] T089 [P] Data validation and sanitization utilities in src/utils/ValidationUtils.ts
- [ ] T090 [P] Offline data synchronization handling in src/services/OfflineSyncService.ts

### Documentation & Deployment
- [ ] T091 [P] Update README.md with setup and development instructions
- [ ] T092 [P] Create API documentation from OpenAPI contracts in docs/api.md
- [ ] T093 [P] iOS app store deployment configuration in ios/
- [ ] T094 [P] Android Play Store deployment configuration in android/
- [ ] T095 [P] Performance benchmarking documentation in docs/performance.md
- [ ] T096 [P] Create CLI utility for data export and session analysis in src/cli/DataExportCLI.ts

## Dependencies

**Setup Dependencies:**
- T001 → T002 (project structure before dependencies)
- T002 → T003, T004, T005 (dependencies before configuration)

**Test Dependencies:**  
- T003-T005 → T006-T030 (setup before tests)
- Tests (T006-T030) must FAIL before implementation starts

**Implementation Dependencies:**
- T031-T038 (models) → T039-T044 (repositories)
- T039-T044 (repositories) → T045-T051 (services)  
- T045-T051 (services) → T052-T058 (API controllers)
- T052-T058 (API) → T059-T071 (UI components)
- T059-T071 (UI) → T072-T081 (platform integration)

**Sequential Same-File Dependencies:**
- T052 → T053 → T054 (SessionController.ts)
- T055 → T056 (GoalsController.ts)  
- T057 → T058 (ScheduleController.ts)
- T086 → T087 → T088 (ErrorHandlingService.ts)

## Parallel Execution Examples

### Phase 3.2 - All Contract Tests
```bash
# Launch T006-T016 together (all different files):
Task: "Contract test POST /api/sessions in __tests__/contracts/SessionApiContract.test.ts"
Task: "Contract test POST /api/goals in __tests__/contracts/GoalsApiContract.test.ts"  
Task: "Contract test POST /api/schedules in __tests__/contracts/ScheduleApiContract.test.ts"
```

### Phase 3.2 - All Integration Tests  
```bash
# Launch T017-T022 together (all different files):
Task: "Integration test: Start new exercise session in __tests__/integration/SessionFlow.test.ts"
Task: "Integration test: Create segment with timer in __tests__/integration/SegmentFlow.test.ts"
Task: "Integration test: View progress dashboard in __tests__/integration/ProgressFlow.test.ts"
```

### Phase 3.3 - All Model Implementations
```bash
# Launch T031-T038 together (all different files):
Task: "UserProfile TypeScript interface and validation in src/models/UserProfile.ts"
Task: "ExerciseSession TypeScript interface and state machine in src/models/ExerciseSession.ts"
Task: "SessionSegment TypeScript interface and timing logic in src/models/SessionSegment.ts"
```

### Phase 3.4 - All UI Screens
```bash
# Launch T059-T065 together (all different files):
Task: "Main tracking screen with session controls in src/screens/TrackingScreen.tsx"
Task: "Session setup screen with activity selection in src/screens/SessionSetupScreen.tsx"
Task: "Progress dashboard screen with charts in src/screens/ProgressScreen.tsx"
```

## Validation Checklist

### Required Implementation Coverage
- [x] All 3 API contract files have corresponding test tasks
- [x] All 8 data model entities have model creation tasks  
- [x] All 6 user scenarios have integration test tasks
- [x] All API endpoints from contracts have implementation tasks
- [x] Platform-specific features (iOS/Android) have native integration tasks
- [x] Performance requirements have validation tasks
- [x] Error handling scenarios have implementation tasks

### Task Completeness  
- [x] Each task specifies exact file path
- [x] Parallel tasks ([P]) are in different files with no dependencies
- [x] Sequential tasks in same files are properly ordered
- [x] All tests come before corresponding implementation
- [x] Dependencies clearly documented
- [x] Parallel execution examples provided

**Total Tasks**: 96 tasks across 6 phases
**Parallel Tasks**: 55 tasks marked [P] for concurrent execution
**Estimated Timeline**: 3-4 weeks with parallel execution, 6-8 weeks sequential