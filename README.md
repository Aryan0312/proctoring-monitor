# 🎓 ProctorWatch - Exam Integrity Monitor

<div align="center">

![ProctorWatch](https://img.shields.io/badge/ProctorWatch-Exam%20Monitoring-brightgreen?style=for-the-badge)
![HTML](https://img.shields.io/badge/Built%20with-HTML%2FCSS%2FJS-orange?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

**A comprehensive frontend-based proctoring system to monitor and track suspicious behavior during online assessments.**

[🌐 Live Demo](https://proctoring-monitor.vercel.app/) • [📖 Features](#-features) • [🚀 Get Started](#-quick-start--deployment) • [⚙️ How It Works](#-how-it-works)

</div>

---

## 📋 Table of Contents

- [Overview](#overview)
- [🌟 Features](#-features)
- [🛠️ How It Works](#-how-it-works)
- [🚀 Quick Start & Deployment](#-quick-start--deployment)
- [📊 Monitoring Dashboard](#-monitoring-dashboard)
- [🔧 Configuration](#-configuration)
- [⚠️ Disclaimer](#-disclaimer)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)

---

## Overview

**ProctorWatch** is a sophisticated, vanilla JavaScript-based proctoring event logger designed to monitor and detect suspicious activities during online exams. Built entirely with static HTML, CSS, and JavaScript, it requires **zero dependencies** and can be deployed in seconds.

The system implements industry-standard proctoring techniques including:
- Real-time activity tracking
- Focus & attention monitoring
- Behavioral anomaly detection
- Comprehensive event logging

---

## 🌟 Features

### 🖥️ Browser & Navigation Tracking
- **Tab Switching Detection** - Alerts when user switches away from exam window
- **Focus Loss Monitoring** - Tracks when the browser window loses focus
- **Window Resize Detection** - Prevents viewing secondary windows alongside exam
- **Fullscreen Tracking** - Logs exits from fullscreen mode
- **Navigation Prevention** - Blocks unwanted page navigation attempts

### ⌨️ Input & Control Monitoring
- **Copy/Cut/Paste Blocking** - Prevents clipboard-based answer injection
- **Right-Click Interception** - Disables context menu to prevent cheating aids
- **Developer Tool Detection** - Blocks access to browser dev tools (F12, Ctrl+Shift+I, etc.)
- **Hotkey Protection** - Blocks navigation keys (F5, Ctrl+U, Ctrl+P, Cmd+Option+I, etc.)
- **Suspicious Keyboard Activity** - Detects abnormal typing patterns

### 📈 Activity & Behavioral Analytics
- **Real-time Keystroke Analysis** - Measures typing speed (KPM - Keys Per Minute)
- **Mouse Movement Tracking** - Detects erratic movements and off-screen navigation
- **Idle Detection** - Identifies periods of inactivity (configurable threshold)
- **Live Activity Feed** - Real-time event logging and monitoring
- **Focus Score Calculation** - Dynamic scoring based on user attention level
- **Risk Score Assessment** - Comprehensive risk analysis of suspicious behaviors

### 🔍 Environment Detection
- **Developer Tools Heuristics** - Detects dev tools via window size analysis
- **Browser Compatibility Check** - Ensures supported browser environment
- **Screen Sharing Detection** - Identifies potential screen sharing attempts
- **Multi-Monitor Detection** - Alerts on multiple display setups

---

## 🛠️ How It Works

### Architecture Overview

```
┌─────────────────────────────────────────────────┐
│         Frontend Monitoring Layer               │
├─────────────────────────────────────────────────┤
│                                                 │
│  ┌──────────────┐  ┌──────────────┐            │
│  │ Event Layer  │  │ Analytics    │            │
│  │  - Keyboard  │  │ - Scores     │            │
│  │  - Mouse     │  │ - Patterns   │            │
│  │  - Focus     │  │ - Alerts     │            │
│  └──────────────┘  └──────────────┘            │
│                                                 │
│  ┌─────────────────────────────────────┐       │
│  │      Real-time Dashboard            │       │
│  │  - Live Event Feed                  │       │
│  │  - Metrics & Charts                 │       │
│  │  - Risk Assessment                  │       │
│  └─────────────────────────────────────┘       │
│                                                 │
└─────────────────────────────────────────────────┘
```

### Key Monitoring Mechanisms

1. **Event Listeners** - Comprehensive event capturing for all user interactions
2. **Real-time Analytics** - Immediate processing and scoring of suspicious activities
3. **Alert System** - Visual and console-based notifications for violations
4. **Data Logging** - Complete audit trail of all monitored events
5. **Dashboard Visualization** - Real-time display of monitoring metrics

---

## 🚀 Quick Start & Deployment

### Prerequisites
- Modern web browser (Chrome, Firefox, Safari, Edge)
- No build tools or dependencies required!

### Local Development

Simply open the `index.html` file in any modern web browser:

```bash
# Clone the repository
git clone https://github.com/Aryan0312/proctoring-monitor.git
cd proctoring-monitor

# Open in your default browser
open index.html        # macOS
start index.html       # Windows
xdg-open index.html    # Linux
```

**Or use Python's built-in server:**
```bash
python -m http.server 8000
# Visit http://localhost:8000
```

### 🌐 Deploy on Vercel (Recommended)

This project is **Vercel-ready** out of the box - zero configuration needed!

1. **Push to GitHub**
   ```bash
   git push origin main
   ```

2. **Connect to Vercel**
   - Go to [Vercel](https://vercel.com/)
   - Click **Add New** → **Project**
   - Select your repository

3. **Deploy**
   - Leave all settings at default
   - Click **Deploy**
   - Your monitor is live! 🎉

<div align="center">

[![Deploy to Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2FAryan0312%2Fproctoring-monitor)

</div>

### Alternative Deployment Options

| Platform | Steps | Cost |
|----------|-------|------|
| **Vercel** | 3 clicks | Free* |
| **Netlify** | Connect repo, deploy | Free* |
| **GitHub Pages** | Enable in settings | Free |
| **Self-hosted** | Copy files to server | Variable |

*Free tier includes generous usage limits

---

## 📊 Monitoring Dashboard

The real-time dashboard displays:

- **📊 Focus Score** - Percentage of attention maintained (0-100%)
- **⚠️ Risk Score** - Threat level assessment (Low/Medium/High)
- **⌨️ Typing Speed** - Real-time KPM (Keys Per Minute)
- **🖱️ Mouse Activity** - Movement patterns and anomalies
- **📝 Event Log** - Chronological list of all detected events
- **⏱️ Session Duration** - Total exam time elapsed
- **🚨 Violations** - Count of policy violations detected

---

## 🔧 Configuration

### Customizing Detection Thresholds

Edit the configuration in `script.js`:

```javascript
// Idle Detection Threshold (milliseconds)
const IDLE_THRESHOLD = 30000; // 30 seconds

// Keystroke Monitoring
const KPM_ALERT_THRESHOLD = 150; // Alert if typing < 150 KPM

// Focus Monitoring
const FOCUS_PENALTY = 5; // Points deducted per violation

// Mouse Movement
const ERRATIC_MOVEMENT_THRESHOLD = 500; // pixels
```

### Disabling Specific Features

```javascript
// In script.js, comment out event listeners:
// document.addEventListener('keydown', handleKeydown);  // Disable hotkey blocking
// document.addEventListener('contextmenu', handleRightClick); // Allow right-click
```

---

## 📁 File Structure

```
proctoring-monitor/
├── index.html          # Main HTML file
├── styles.css          # Styling and animations
├── script.js           # Core monitoring logic
├── dashboard.js        # Dashboard visualization
└── README.md          # This file
```

### Code Organization

- **HTML** - Semantic structure with dashboard UI
- **CSS** - Modern styling with responsive design
- **JavaScript** - Event handling, analytics, and monitoring logic

---

## ⚠️ Disclaimer

### Important Security Note

This tool demonstrates **client-side** proctoring techniques. Because all checks execute within the browser using JavaScript, they **can be bypassed** by:

- Advanced users disabling JavaScript
- Browser extensions or developer console manipulation
- Custom HTTP clients or proxies
- Local script modification

### Best Practices for Implementation

For production environments, combine this with:
- ✅ **Server-side verification** of exam submissions
- ✅ **Backend logging** and validation
- ✅ **Secure authentication** and session management
- ✅ **Encrypted communication** (HTTPS)
- ✅ **Human proctors** or video recording
- ✅ **WebRTC monitoring** for additional verification

### Ethical Considerations

This tool should be used **responsibly and transparently**:
- Inform users they are being monitored
- Comply with local privacy laws (GDPR, CCPA, etc.)
- Collect only necessary data
- Securely store and protect all logs
- Provide clear opt-out/privacy policies

---

## 🤝 Contributing

Contributions are welcome! To contribute:

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/amazing-feature`)
3. **Commit** your changes (`git commit -m 'Add amazing feature'`)
4. **Push** to the branch (`git push origin feature/amazing-feature`)
5. **Open** a Pull Request

### Ideas for Improvement

- [ ] Add WebRTC camera monitoring
- [ ] Implement server-side event logging
- [ ] Create advanced analytics dashboard
- [ ] Add multi-language support
- [ ] Enhance AI-based anomaly detection
- [ ] Create mobile app version
- [ ] Add biometric verification

---

## 📊 Statistics & Performance

| Metric | Value |
|--------|-------|
| **Bundle Size** | < 50 KB |
| **Load Time** | < 1 second |
| **Dependencies** | 0 (Zero) |
| **Browser Support** | All modern browsers |
| **Monitoring Overhead** | < 5% CPU |

---

## 🔗 Resources

- **[MDN Web Docs](https://developer.mozilla.org/)** - JavaScript API Documentation
- **[Privacy Regulations](https://gdpr-info.eu/)** - GDPR Compliance
- **[Web Security](https://owasp.org/)** - OWASP Security Guidelines

---

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

```
MIT License

Copyright (c) 2024 Aryan0312

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.
```

---

<div align="center">

### Made with ❤️ by [Aryan0312](https://github.com/Aryan0312)

**[⬆ Back to top](#-proctorwatch---exam-integrity-monitor)**

<a href="https://github.com/Aryan0312/proctoring-monitor/stargazers">
  <img src="https://img.shields.io/github/stars/Aryan0312/proctoring-monitor?style=social" alt="GitHub Stars">
</a>
<a href="https://github.com/Aryan0312/proctoring-monitor/network/members">
  <img src="https://img.shields.io/github/forks/Aryan0312/proctoring-monitor?style=social" alt="GitHub Forks">
</a>

</div>