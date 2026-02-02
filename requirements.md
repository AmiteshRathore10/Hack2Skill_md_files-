# Requirements Document

## Introduction

SafarNama is an AI-powered public transport solution designed specifically for tier-2, tier-3, and rural India. The system addresses the critical challenge of unreliable public transport information in areas with limited digital infrastructure by providing real-time bus tracking, AI-based arrival time predictions, and accessible communication through WhatsApp and SMS channels.

The solution tackles the real-world problem of uncertainty and inefficiency in public transport usage, where passengers often experience long waiting times due to lack of reliable schedule information, leading to reduced adoption of public transport and increased reliance on private vehicles.

## Glossary

- **SafarNama_System**: The complete AI-powered public transport information system
- **ETA_Predictor**: AI component that calculates estimated arrival times using historical and real-time data
- **WhatsApp_Interface**: Communication channel for smartphone users
- **SMS_Interface**: Communication channel for feature phone users
- **Bus_Tracker**: Component that monitors real-time bus locations through driver mobile devices
- **Driver_Mobile_App**: Mobile application used by bus drivers to share location and manage shift assignments
- **Driver_Authentication**: System component that verifies driver identity and bus assignments
- **Route_Manager**: Component that manages route and stop information
- **Notification_Service**: Component that sends proactive delay alerts
- **Transport_Authority**: Government or municipal body overseeing public transport
- **Bus_Operator**: Company or entity operating bus services and managing driver assignments
- **Daily_Commuter**: Regular users of public transport services
- **Rural_Passenger**: Users in rural areas primarily using feature phones

## Requirements

### Requirement 1: Driver Mobile-Based Bus Location Tracking

**User Story:** As a daily commuter, I want to know the current location of my bus through driver mobile GPS tracking, so that I can plan my departure time and reduce waiting at bus stops.

#### Acceptance Criteria

1. WHEN a driver starts their shift and assigns themselves to a bus, THE Bus_Tracker SHALL begin monitoring the bus location through the driver's mobile device every 30 seconds
2. WHEN location data is received from a driver's mobile device, THE SafarNama_System SHALL validate the GPS coordinates for accuracy within 50 meters
3. WHEN a bus location is updated through driver mobile GPS, THE SafarNama_System SHALL store the location data with timestamp and driver context for historical analysis
4. IF the driver's mobile GPS signal is lost, THEN THE Bus_Tracker SHALL use the last known location and mark it as estimated
5. THE SafarNama_System SHALL maintain location history for all active driver-bus assignments for at least 24 hours

### Requirement 13: Driver Mobile App and Authentication

**User Story:** As a bus driver, I want to use my mobile phone to share my bus location with passengers, so that I can help improve public transport services without requiring additional hardware.

#### Acceptance Criteria

1. WHEN a driver logs into the mobile app with their registered phone number, THE SafarNama_System SHALL send an OTP for verification
2. WHEN a driver submits a valid OTP and bus assignment, THE SafarNama_System SHALL validate the driver-bus assignment for the current date
3. THE Driver_Mobile_App SHALL automatically share GPS location every 30 seconds during active shift hours
4. WHEN network connectivity is poor, THE Driver_Mobile_App SHALL cache location data locally and sync when connectivity is restored
5. THE Driver_Mobile_App SHALL optimize battery usage through intelligent location sampling and background processing

### Requirement 2: AI-Based ETA Prediction

**User Story:** As a transport user, I want accurate arrival time predictions, so that I can make informed decisions about my travel plans.

#### Acceptance Criteria

1. WHEN a user requests ETA information, THE ETA_Predictor SHALL analyze historical route data, current traffic patterns, and real-time bus location to generate predictions
2. THE ETA_Predictor SHALL provide arrival time estimates with accuracy within 5 minutes for 80% of predictions
3. WHEN traffic conditions change significantly, THE ETA_Predictor SHALL recalculate arrival times and update predictions
4. THE ETA_Predictor SHALL learn from actual arrival times to improve future predictions through machine learning algorithms
5. WHEN insufficient historical data exists for a route, THE ETA_Predictor SHALL use baseline estimates based on scheduled times and distance calculations

### Requirement 3: WhatsApp-Based User Interaction

**User Story:** As a smartphone user, I want to interact with the system through WhatsApp, so that I can access bus information using a familiar and widely-used platform.

#### Acceptance Criteria

1. WHEN a user sends a message to the SafarNama WhatsApp number, THE WhatsApp_Interface SHALL respond within 10 seconds
2. WHEN a user requests bus information by route name or stop name, THE WhatsApp_Interface SHALL provide current bus locations and ETA information
3. THE WhatsApp_Interface SHALL support natural language queries in Hindi and English
4. WHEN a user subscribes to a route, THE WhatsApp_Interface SHALL send proactive notifications for delays exceeding 10 minutes
5. THE WhatsApp_Interface SHALL provide interactive buttons for common queries like "Next Bus", "Route Info", and "Subscribe to Updates"

### Requirement 4: SMS-Based Query and Response System

**User Story:** As a rural passenger with a feature phone, I want to access bus information through SMS, so that I can get transport updates without requiring internet connectivity.

#### Acceptance Criteria

1. WHEN a user sends an SMS with route code to the SafarNama number, THE SMS_Interface SHALL respond with next bus ETA within 30 seconds
2. THE SMS_Interface SHALL support predefined command formats like "BUS [ROUTE_CODE] [STOP_NAME]"
3. WHEN SMS character limits are exceeded, THE SMS_Interface SHALL send multiple messages with continuation indicators
4. THE SMS_Interface SHALL provide help information when users send "HELP" or invalid commands
5. WHEN a user requests route information, THE SMS_Interface SHALL provide stop names and basic schedule information

### Requirement 5: Route and Stop-Based Search

**User Story:** As a transport user, I want to search for buses by route or stop name, so that I can find relevant transport options for my journey.

#### Acceptance Criteria

1. WHEN a user searches by route name, THE Route_Manager SHALL return all buses currently operating on that route with their locations and ETAs
2. WHEN a user searches by stop name, THE Route_Manager SHALL return all routes serving that stop with next bus arrival times
3. THE Route_Manager SHALL support partial name matching for both routes and stops
4. WHEN multiple matches are found, THE Route_Manager SHALL present results ordered by proximity or relevance
5. THE Route_Manager SHALL maintain updated route and stop databases synchronized with transport authorities

### Requirement 6: Proactive Delay Notifications

**User Story:** As a subscribed user, I want to receive automatic notifications about significant delays, so that I can adjust my travel plans accordingly.

#### Acceptance Criteria

1. WHEN a bus delay exceeds 10 minutes from predicted arrival time, THE Notification_Service SHALL send alerts to subscribed users
2. WHEN weather or traffic conditions cause system-wide delays, THE Notification_Service SHALL broadcast general advisories
3. THE Notification_Service SHALL allow users to customize notification thresholds between 5 and 30 minutes
4. WHEN a delayed bus resumes normal schedule, THE Notification_Service SHALL send update notifications to affected users
5. THE Notification_Service SHALL respect user preferences for notification timing and frequency

### Requirement 7: Low-Bandwidth and Connectivity Support

**User Story:** As a user in an area with poor internet connectivity, I want the system to work reliably with limited bandwidth, so that I can access transport information despite network constraints.

#### Acceptance Criteria

1. THE SafarNama_System SHALL function with internet connections as slow as 2G (64 kbps)
2. WHEN network connectivity is intermittent, THE SafarNama_System SHALL cache essential data locally for offline access
3. THE SafarNama_System SHALL compress data transmissions to minimize bandwidth usage
4. WHEN full data cannot be transmitted, THE SafarNama_System SHALL prioritize critical information like next bus ETA
5. THE SafarNama_System SHALL provide graceful degradation of features based on available connectivity

### Requirement 8: Data Privacy and User Protection

**User Story:** As a system user, I want my personal information and usage patterns to be protected, so that my privacy is maintained while using the service.

#### Acceptance Criteria

1. THE SafarNama_System SHALL anonymize all user location and usage data before storage
2. WHEN collecting user phone numbers for notifications, THE SafarNama_System SHALL obtain explicit consent
3. THE SafarNama_System SHALL not share individual user data with third parties without explicit permission
4. WHEN users request data deletion, THE SafarNama_System SHALL remove all associated personal information within 30 days
5. THE SafarNama_System SHALL encrypt all data transmissions using industry-standard protocols

### Requirement 9: Scalability Across Cities

**User Story:** As a transport authority, I want the system to be easily deployable across multiple cities, so that we can expand public transport digitization efficiently.

#### Acceptance Criteria

1. WHEN deploying to a new city, THE SafarNama_System SHALL support configuration of local routes, stops, and operators within 48 hours
2. THE SafarNama_System SHALL handle concurrent users from multiple cities without performance degradation
3. WHEN adding new cities, THE SafarNama_System SHALL maintain data isolation between different municipal areas
4. THE SafarNama_System SHALL support city-specific customizations like local languages and route naming conventions
5. THE SafarNama_System SHALL provide centralized monitoring and management capabilities for multi-city deployments

### Requirement 10: Integration with Transport Authorities

**User Story:** As a transport authority, I want to integrate our existing systems with SafarNama, so that we can provide enhanced services without disrupting current operations.

#### Acceptance Criteria

1. THE SafarNama_System SHALL provide APIs for transport authorities to upload route schedules and updates
2. WHEN schedule changes occur, THE SafarNama_System SHALL update route information within 1 hour of notification
3. THE SafarNama_System SHALL generate usage reports and analytics for transport authorities on a weekly basis
4. THE SafarNama_System SHALL support integration with existing fleet management systems through standard protocols
5. WHEN authorities request data access, THE SafarNama_System SHALL provide aggregated, anonymized usage statistics

### Requirement 11: High Availability and Reliability

**User Story:** As a daily commuter, I want the system to be available whenever I need transport information, so that I can rely on it for my daily travel planning.

#### Acceptance Criteria

1. THE SafarNama_System SHALL maintain 99.5% uptime during operational hours (5 AM to 11 PM)
2. WHEN system components fail, THE SafarNama_System SHALL automatically failover to backup systems within 2 minutes
3. THE SafarNama_System SHALL perform automated health checks every 5 minutes and alert administrators of issues
4. WHEN maintenance is required, THE SafarNama_System SHALL provide 24-hour advance notice to users
5. THE SafarNama_System SHALL maintain response times under 5 seconds for 95% of user queries

### Requirement 12: Multi-Language Support

**User Story:** As a user who prefers regional languages, I want to interact with the system in my preferred language, so that I can easily understand and use the transport information.

#### Acceptance Criteria

1. THE SafarNama_System SHALL support Hindi and English for all user interactions
2. WHEN users specify language preference, THE SafarNama_System SHALL remember and use that language for future interactions
3. THE SafarNama_System SHALL provide accurate translations for route names, stop names, and system messages
4. WHERE regional language support is available, THE SafarNama_System SHALL offer local language options based on city configuration
5. THE SafarNama_System SHALL handle mixed-language queries and respond in the user's preferred language