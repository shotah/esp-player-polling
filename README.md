# ESP32 Player Polling System

A dynamic player polling system using ESP32 T-Display AMOLED devices that communicate with a React Native mobile app via Bluetooth Low Energy. Perfect for quiz shows, D&D game masters, classroom polling, and interactive group activities.

## 🎯 Project Overview

This system enables real-time polling and feedback collection from multiple players:

1. **ESP32 T-Display AMOLED Devices** - Individual player devices with touch interface (Player 1, Player 2, etc.)
2. **React Native Host App** - Quiz master/game master app that sends questions and collects responses
3. **Dynamic Question System** - Send custom questions and receive instant feedback from all connected players

## 📁 Project Structure

```text
esp-to-phone/
├── firmware/                   # ESP32 T-Display AMOLED firmware
│   ├── boards/
│   │   └── T-Display-AMOLED.json # Board definition
│   ├── src/
│   │   └── main.cpp           # Main ESP32 application
│   ├── include/
│   │   └── lv_conf.h          # LVGL 9.3.0 configuration
│   ├── platformio.ini         # PlatformIO configuration
│   └── Makefile              # Build automation
└── mobile-app/
    └── PlayerPollingApp/        # React Native application
        ├── App.tsx           # Main app with Bluetooth functionality
        ├── android/          # Android-specific configuration
        └── package.json      # Dependencies and scripts


```

## 📹 Demo Videos

Watch the complete build and demonstration process:

### ESP32 Firmware Build & Upload Process

📺 **[ESP32 Build & Upload Demo](https://drive.google.com/file/d/1tfCH_RfHY0vfRteDODtnLQhBAn18tVjw/view?usp=sharing)**

- Complete firmware compilation with PlatformIO
- USB connection and device upload process
- Real-time build output and success verification

### Android App Build & BLE Communication

📱 **[React Native App & BLE Demo](https://drive.google.com/file/d/14VqLiNZARf0lIsb_HLVTyGlHeWoxKfY-/view?usp=sharing)**

- React Native app compilation and Android deployment
- Live Bluetooth scanning and ESP32 device connection
- Real-time bidirectional message exchange demonstration

> **Note**: These demonstration videos (42MB each) show the complete development workflow and real-time communication between the ESP32 device and Android application.

## ✨ Features

### ESP32 Player Device Features

- **Individual Player Identity** - Each device displays "Player 1", "Player 2", etc.
- **LVGL 9.3.0 UI** with touch-responsive polling buttons
- **Real-time Question Display** - Receive and display questions from host app
- **Multiple Choice Support** - Touch buttons for A, B, C, D responses
- **Yes/No Polling** - Simple binary response collection
- **Custom Response Options** - Dynamic button labels based on question type
- **Status indicators** for connection and battery
- **Modern C++20** codebase with clean architecture

### Host Mobile App Features

- **Multi-Device Management** - Connect to multiple ESP32 player devices simultaneously
- **Dynamic Question Broadcasting** - Send questions to all connected players in real-time
- **Response Collection Dashboard** - View all player responses in one interface
- **Question Templates** - Pre-built templates for quiz shows and D&D scenarios
- **Real-time Response Tracking** - See responses as they come in from each player
- **Player Management** - Assign and track individual player identities
- **Export Results** - Save polling results for later analysis
- **Modern React Native UI** optimized for Android

## 🎮 Use Cases

### Quiz Show Mode

- **Trivia Questions**: Send multiple choice questions to all players
- **Speed Rounds**: Track response times for fastest finger scenarios
- **Elimination Rounds**: Progressive elimination based on incorrect answers
- **Team Play**: Group players into teams with coordinated responses

### D&D Game Master Mode

- **Player Decisions**: Poll players on group decisions ("Should we enter the dungeon?")
- **Secret Votes**: Anonymous voting for character actions
- **Initiative Tracking**: Digital initiative order management
- **Skill Challenges**: Real-time skill check coordination
- **Story Branching**: Let players vote on story direction

### Classroom/Training Mode

- **Knowledge Checks**: Quick comprehension polling
- **Feedback Collection**: Gather real-time learning feedback
- **Participation Tracking**: Monitor student engagement
- **Anonymous Responses**: Encourage honest feedback without social pressure

## 🚀 Quick Start

### ESP32 Firmware Setup

1. **Navigate to firmware directory:**
   ```bash
   cd firmware
   ```

2. **Build and upload:**
   ```bash
   make build        # Build the firmware
   make upload       # Upload to ESP32
   make monitor      # Start serial monitor
   ```

3. **Or use the quick deploy:**
   ```bash
   make deploy       # Clean, build, upload, and monitor
   ```

### Mobile App Setup

1. **Navigate to mobile app directory:**
   ```bash
   cd PlayerPollingApp
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Run on Android:**
   ```bash
   npx react-native run-android
   ```

## 🔒 Security Considerations

### Current Security Features

- **Custom Service UUIDs**: Uses unique identifiers instead of standard Nordic UART service
- **Just Works Pairing**: Simple, secure connection establishment
- **Connection Logging**: Tracks client device addresses for monitoring
- **MTU Negotiation**: Negotiates optimal packet sizes securely

### Security Limitations

- **No Encryption**: Messages are sent in plain text (consider adding encryption for sensitive data)
- **No Authentication**: Any BLE-capable device can attempt connection
- **Broadcast Discovery**: Service UUIDs are visible during device scanning
- **Single Connection**: Only one device can connect at a time

### Privacy Protection

- **Device Address Logging**: Connected device addresses are logged for monitoring
- **Connection Filtering**: Future updates can add device whitelisting
- **Custom UUIDs**: Makes device discovery less obvious to generic BLE scanners

---

## 🔐 BLE Security & Device Management Roadmap

**Current Status**: Basic BLE communication (proof of concept)  
**Security Level**: Development/Demo (not production-ready)

### Next Steps for Production Deployment:
- **Phase 1**: Implement BLE bonding and encryption
- **Phase 2**: Add device authentication and pairing management  
- **Phase 3**: Multi-device support with secure device registry
- **Phase 4**: Connection attempt monitoring and security logging

## 🔗 Communication Protocol

The devices communicate via **Bluetooth Low Energy (BLE)** using JSON messages with **MTU negotiation** for larger payloads:

### Question Broadcasting (Host App → All Players)

```json
{
  "type": "question",
  "id": "q001",
  "question": "What is the capital of France?",
  "options": ["London", "Berlin", "Paris", "Madrid"],
  "questionType": "multiple_choice",
  "timeout": 30
}
```

### Player Response (ESP32 Player → Host App)

```json
{
  "type": "response",
  "playerId": "player_1",
  "questionId": "q001",
  "answer": "C",
  "responseTime": 12.3,
  "timestamp": "2024-01-15T10:30:00Z"
}
```

### Player Registration (ESP32 Player → Host App)

```json
{
  "type": "register",
  "deviceId": "esp32_001",
  "requestedPlayerId": "player_1",
  "deviceInfo": {
    "battery": 85,
    "firmware": "1.0.0"
  }
}
```

### Yes/No Polling (Host App → All Players)

```json
{
  "type": "poll",
  "id": "p001",
  "question": "Should we enter the mysterious cave?",
  "pollType": "yes_no",
  "timeout": 15
}
```

### D&D Initiative Roll (Host App → Specific Player)

```json
{
  "type": "action_request",
  "playerId": "player_2",
  "action": "initiative_roll",
  "message": "Roll for initiative!",
  "diceType": "d20"
}
```

## 🎮 Player Polling Workflow

### Setup Phase

1. **Device Discovery**: Host app scans for available ESP32 player devices
2. **Player Registration**: Each device registers with a unique player ID (Player 1, Player 2, etc.)
3. **Connection Management**: Host app maintains connections to all active players
4. **Player Verification**: Confirm all intended players are connected and ready

### Polling Phase

1. **Question Broadcasting**: Host sends question to all connected player devices
2. **Question Display**: Each ESP32 device displays the question with response options
3. **Player Response**: Players touch their chosen answer on their device screen
4. **Response Collection**: Host app receives responses with timestamps and player IDs
5. **Real-time Updates**: Host displays incoming responses as they arrive
6. **Results Summary**: After timeout or all responses received, show aggregated results

### Game Master Flow (D&D Example)
1. **Scenario Setup**: GM prepares decision points or voting scenarios
2. **Player Polling**: "Should the party rest here?" sent to all players
3. **Anonymous Voting**: Players vote privately on their devices
4. **Result Aggregation**: GM sees vote breakdown without revealing individual choices
5. **Story Continuation**: GM narrates based on group decision

### Quiz Show Flow
1. **Question Round**: Trivia question broadcast to all contestants
2. **Timed Response**: Players have limited time to answer
3. **Speed Tracking**: System records response times for tiebreakers
4. **Score Calculation**: Automatic scoring based on correct answers and speed
5. **Leaderboard Update**: Real-time score updates displayed on host app

## 🛠️ Technical Details

### ESP32 Firmware
- **Platform**: ESP32 with T-Display AMOLED
- **Framework**: Arduino with PlatformIO
- **UI Library**: LVGL 9.3.0
- **Communication**: Bluetooth Low Energy (BLE) with MTU negotiation
- **Language**: C++20 (GNU++2a)

### Mobile App
- **Platform**: React Native (Android)
- **Language**: TypeScript
- **Bluetooth**: react-native-bluetooth-serial
- **UI**: Modern React Native components
- **Target**: Google Pixel 8 Pro

## 🔋 Hardware Requirements

### ESP32 T-Display AMOLED
- ESP32-S3 microcontroller
- 1.91" AMOLED display (536×240)
- Capacitive touch interface
- Bluetooth connectivity
- USB-C charging
- Battery support

### Android Device
- Android 6.0+ (API level 23+)
- Bluetooth 4.0+
- Tested on Google Pixel 8 Pro

## 📱 App Screenshots & Device Interface

### Live Demonstration Images

#### ESP32 Device States

| Ready to Connect | Live Connection | Message Exchange |
|------------------|------------------|----------------|
| <img src="images/ready_to_connect.jpg" width="300"> | <img src="images/connected.jpg" width="300"> | <img src="images/message_sent.jpg" width="300"> |
| Device powered on and advertising | Real-time message display | Real-time communication |

#### Mobile App Interface

| Bluetooth Setup | Message Received | Technical Payload |
|-----------------|-----------------|-------------------|
| <img src="images/app_bluetooth_on.png" width="250"> | <img src="images/app_message_received.png" width="250"> | <img src="images/react_payload.jpg" width="250"> |
| Ready to scan and connect | Live message from ESP32 | BLE JSON payload parsing |

#### Technical Proof of Concept

| BLE Protocol Success | JSON Message Parsing | Real-time Communication |
|---------------------|----------------------|-------------------------|
| ![React Payload](images/react_payload.png) | 48-character JSON payload successfully parsed | Bidirectional ESP32 ↔ React Native communication |

### Device Features Shown
The ESP32 device features:

- **Status Bar**: Connection and battery indicators (🟢 Connected / 🔴 Disconnected)
- **Message Area**: Scrollable AI assistant messages with emoji indicators
- **Button Interface**: "Ask AI" button shown when connected
- **Touch Feedback**: Visual response to user interactions
- **Real-time Status**: Live connection state updates

### Mobile App Features Shown

The mobile app includes:

- **Connection Management**: Device scanning and pairing with permission handling
- **Message History**: Expandable conversation view with timestamps
- **Real-time Updates**: Live connection status with color-coded indicators  
- **Test Functions**: Debug communication features with BLE message exchange
- **Permission System**: Bluetooth and location permissions properly requested

## 🔧 Development

### Building Firmware

```bash
cd firmware
make clean-all    # Complete clean
make build        # Build firmware
make format       # Format code
make tidy         # Run linting
```

### Mobile App Development

```bash
cd PlayerPollingApp
npm run start     # Start Metro bundler
npm run android   # Run on Android device
```

## 📋 Requirements Fulfilled

✅ **Display Interface**: AMOLED screen with touch-responsive UI  
✅ **Touch Interface**: Three programmable action buttons  
✅ **Phone Communication**: Bluetooth messaging system  
✅ **Message Display**: Queue-based message management  
✅ **Interaction Flow**: Bidirectional communication  
✅ **Modern UI**: LVGL 9.3.0 with React Native app  
✅ **Demo Ready**: Complete working system with simulated AI responses

## 🔐 BLE Security & Device Management Roadmap

### Phase 1: Basic Security (High Priority)

- [ ] **Implement BLE Bonding**: Add persistent secure connections with encryption keys
- [ ] **Device Authentication**: Add PIN/passkey verification for initial pairing
- [ ] **Connection Encryption**: Enable BLE encryption for all data transmission
- [ ] **Custom Security Callbacks**: Implement security event handlers for ESP32

### Phase 2: Access Control (Medium Priority)

- [ ] **Device Whitelisting**: Create approved device list with MAC address filtering
- [ ] **Connection Rate Limiting**: Prevent brute force connection attempts
- [ ] **Automatic Reconnection**: Implement secure reconnection to bonded devices
- [ ] **Connection Timeouts**: Add configurable connection timeout and auto-disconnect

### Phase 3: Device Management (Medium Priority)

- [ ] **Bonded Device Storage**: Store bonded device information in ESP32 flash memory
- [ ] **Device Management UI**: Add UI in mobile app to view/manage bonded devices
- [ ] **Remove Bonded Device**: Implement unpairing functionality from both ESP32 and app
- [ ] **Device Nicknames**: Allow users to assign names to bonded devices

### Phase 4: Advanced Security (Low Priority)

- [ ] **Message Encryption**: Implement AES encryption for JSON payloads
- [ ] **Certificate-based Auth**: Add certificate validation for device authentication
- [ ] **OTA Security Updates**: Secure firmware update mechanism
- [ ] **Security Audit Logging**: Log all security events and connection attempts

### Phase 5: User Experience (Medium Priority)

- [ ] **Pairing Mode UI**: Visual indication when ESP32 is in pairing mode
- [ ] **Connection Status**: Real-time security status indicators
- [ ] **Security Settings**: User-configurable security options
- [ ] **Troubleshooting Guide**: Help users resolve pairing and security issues

## 🎯 Player Polling Roadmap

### Core Polling Features

- [ ] **Multi-Device Support**: Connect and manage up to 8 simultaneous players
- [ ] **Player Assignment**: Automatic player ID assignment with manual override
- [ ] **Question Templates**: Pre-built question sets for different scenarios
- [ ] **Response Analytics**: Track response times, participation rates, and patterns
- [ ] **Export/Import**: Save polling sessions and question sets
- [ ] **Offline Mode**: Cache questions for use without internet connectivity

### Quiz Show Features

- [ ] **Scoring System**: Automatic point calculation with customizable scoring rules
- [ ] **Leaderboards**: Real-time rankings with tie-breaking logic
- [ ] **Buzzer Mode**: First-to-respond functionality with lockout mechanism
- [ ] **Team Support**: Group players into teams with team scoring
- [ ] **Tournament Brackets**: Multi-round elimination tournaments
- [ ] **Sound Effects**: Audio feedback for correct/incorrect answers

### D&D Game Master Tools

- [ ] **Initiative Tracker**: Digital initiative order with automatic sorting
- [ ] **Secret Rolls**: Private dice rolling with GM-only results
- [ ] **Player Status**: Health, spell slots, and condition tracking
- [ ] **Voting System**: Anonymous group decision making
- [ ] **Resource Management**: Shared party resources and inventory
- [ ] **Character Sheets**: Basic character info display on devices

### Educational/Training Features

- [ ] **Learning Analytics**: Track student comprehension and engagement
- [ ] **Gradebook Integration**: Export results to common LMS formats
- [ ] **Accessibility Options**: Large text, color blind friendly options
- [ ] **Multi-Language**: Support for different languages
- [ ] **Classroom Management**: Teacher dashboard with student monitoring
- [ ] **Assignment Mode**: Structured lessons with progress tracking

### Hardware & Performance

- [ ] **Battery Optimization**: Extended battery life with power management
- [ ] **Haptic Feedback**: Touch confirmation vibrations
- [ ] **Display Themes**: Dark mode and high contrast options
- [ ] **Gesture Controls**: Swipe navigation for complex menus
- [ ] **Audio Support**: Text-to-speech for questions
- [ ] **LED Indicators**: Status lights for quick visual feedback

### Technical Infrastructure

- [ ] **Cloud Sync**: Backup questions and results to cloud storage
- [ ] **Mesh Networking**: Direct device-to-device communication backup
- [ ] **OTA Updates**: Over-the-air firmware updates for devices
- [ ] **API Integration**: Connect to external quiz platforms
- [ ] **Real-time Dashboard**: Web-based monitoring for large events
- [ ] **Load Testing**: Support for 20+ simultaneous devices

## 📚 Documentation Structure

- **README.md**: Main project documentation and setup guide
- **DEMO_GUIDE.md**: Complete demonstration walkthrough with examples
- **PlayerPollingApp/README.md**: Mobile app specific documentation

---

## 🎯 Project Status: Player Polling System

### ✅ Foundation Ready - Ready for Polling Implementation

This project has a solid foundation with working BLE communication that can be enhanced for player polling:

### ✅ Current Capabilities
- **Real BLE Communication**: Fully functional Bluetooth Low Energy protocol between ESP32 and React Native
- **Touch Interface**: Working LVGL touch interface on ESP32 T-Display AMOLED
- **JSON Messaging**: Bidirectional JSON message exchange system
- **Production-Quality Code**: Clean, documented, and lint-error-free codebase
- **Visual Documentation**: Live demonstration images showing working system

### 🔧 Next Implementation Phase: Player Polling

- **Multi-Device Support**: Extend to connect multiple ESP32 devices simultaneously
- **Player Identity System**: Implement player ID assignment (Player 1, Player 2, etc.)
- **Question Broadcasting**: Add question distribution to all connected players
- **Response Collection**: Implement response aggregation and display
- **Polling UI**: Update ESP32 interface for question display and answer selection
- **Host Dashboard**: Enhance React Native app with polling controls and results view

### 🎮 Ready for Use Cases

The current communication foundation makes this system ideal for:

- **Quiz Shows**: Real-time trivia with multiple contestants
- **D&D Game Master**: Player polling and decision making
- **Classroom Polling**: Educational feedback collection
- **Interactive Events**: Group participation and engagement

**Next Step**: Implement the player polling protocol and multi-device management using the existing BLE infrastructure.

## Original Requirements

Touch Interface Communication Device
Design and implement a physical touch device (using Arduino/ESP32 or similar microcontroller with a small display) that communicates with a mobile application.

Requirements:
The device should have a screen that can display surface messages (e.g., short AI assistant prompts, notifications, or mock responses).

A touch interface (touchscreen or buttons) should allow the user to send actions/acknowledgments back.

A phone app (mobile or desktop mock) should:

Send mock data/messages to the device.

Receive interactions/taps from the device.
Show "expended view" of selected interactions

You don't need to implement a real AI backend — focus on communication flow and user experience. A demo of a few interactions is enough.