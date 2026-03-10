# ProctorWatch - Exam Integrity Monitor

**Live Demo:** [https://proctoring-monitor.vercel.app/](https://proctoring-monitor.vercel.app/)

ProctorWatch is a frontend-based proctoring event logger built to monitor and track user behavior during online exams or assessments. It uses vanilla JavaScript to detect suspicious activities and logs them in real-time on a beautifully designed, hacker-themed dashboard.

## 🌟 Features

This tool implements many of the common tracking mechanisms used by modern proctoring software:

- **Browser & Navigation Tracking:**
  - Detects tab switches and loss of window focus.
  - Monitors window resizing to prevent viewing secondary windows alongside.
  - Logs exits from fullscreen mode.
- **Input Monitoring:**
  - Tracks and intercepts `Copy`, `Cut`, and `Paste` attempts (preventing answer injection).
  - Blocks right-click (context menu).
  - Blocks common developer and navigation hotkeys (e.g., `F12`, `F5`, `Ctrl+U`, `Ctrl+P`, `Ctrl+Shift+I`).
- **Activity & Behavioral Analytics:**
  - Real-time **Keystroke tracking** (Typing rate in keys per minute - KPM).
  - Tracks erratic mouse movements (detects potential off-screen navigation).
  - **Idle Detection:** Logs periods of inactivity (> 30s).
- **Environment Detection:**
  - Detects if browser Developer Tools are opened via window size heuristics.
  - Dynamic **Focus Score** and **Risk Score** calculations based on recent events.

## 🚀 Quick Start & Deployment

Because this project is built entirely with static HTML, CSS, and JavaScript, it is incredibly easy to deploy.

### Vercel Deployment (Recommended)

This project is **Vercel-ready** out of the box. 

1. Push your code to a GitHub/GitLab/Bitbucket repository.
2. Log in to [Vercel](https://vercel.com/).
3. Click **Add New...** > **Project**.
4. Import your repository.
5. Leave the framework preset and build settings as default.
6. Click **Deploy**.

Within seconds, your proctoring monitor will be live globally!

### Local Development
To run locally, simply open the `index.html` file in any modern web browser. No local server, build steps, or dependencies are required.

## ⚠️ Disclaimer

This tool is built to demonstrate *client-side* proctoring techniques. Because all checks are executed within the browser using JavaScript, they can potentially be bypassed by advanced users disabling JavaScript or using browser extensions. For a production-ready system, this frontend should be paired with a secure backend that validates heartbeat signals, webcam feeds, and strict browser lockdown tools (like Safe Exam Browser).

## 📄 License
MIT License
