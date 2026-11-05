# 🔧 IETE ISF – Embedded Systems Project Bank

Welcome, juniors! 👋

This repository contains **16 project ideas** in embedded systems, IoT, security and machine learning. Every project has its own folder with a **PRD (Product Requirements Document)**: a plan that tells you *what to build, what parts you need, and in what order*.

**You do NOT need to know GitHub to start.** This guide explains everything step by step.

---

## 📑 Table of Contents

1. [How this repository works](#-how-this-repository-works)
2. [All 16 Projects](#-all-16-projects)
3. [How to choose a project](#-how-to-choose-a-project)
4. [What is a PRD? How do I read it?](#-what-is-a-prd-how-do-i-read-it)
5. [Quick Start (5 steps)](#-quick-start-5-steps)
6. [GitHub for Beginners](#-github-for-beginners-no-command-line-needed)
7. [Software to Install](#-software-to-install)
8. [Suggested Learning Path](#-suggested-learning-path)
9. [Rules and Good Habits](#-rules-and-good-habits)
10. [Glossary](#-glossary-confusing-words-explained)
11. [Need Help?](#-need-help)

---

## 📂 How this repository works

Each project has **one folder**, and inside it is its PRD:

```
IETE-Projects-/
│
├── README.md                                  ← You are here
│
├── Web-Based Smart Home Automation Platform/
│   ├── PRD Web-Based Smart Home Automation Platform.md   ← Read this first
│   └── your-team-name/                        ← YOUR work goes here (you create this)
│       ├── README.md
│       ├── firmware/
│       ├── software/
│       └── docs/
│
├── IoT Intrusion Detection System/
│   └── PRD IoT Intrusion Detection System.md
│
└── ... (one folder for each project)
```

**Golden rule:** put your work **only inside your own team folder** within the project you chose.

---

## 🚀 All 16 Projects

Click **Read PRD** to open the plan for that project.

### 🌐 Web + IoT

| # | Project | What you will build | Difficulty | PRD |
|---|---------|--------------------|-----------|-----|
| 1 | **Web-Based Smart Home Automation Platform** | Website to monitor and control appliances, set schedules and view energy use via ESP32. | ⭐⭐⭐ | [Read PRD](Web-Based%20Smart%20Home%20Automation%20Platform/PRD%20Web-Based%20Smart%20Home%20Automation%20Platform.md) |

### 🔐 Security

| # | Project | What you will build | Difficulty | PRD |
|---|---------|--------------------|-----------|-----|
| 2 | **IoT Intrusion Detection System** | Detect suspicious traffic or behaviour in an IoT network and raise alerts. | ⭐⭐⭐⭐ | [Read PRD](IoT%20Intrusion%20Detection%20System/PRD%20IoT%20Intrusion%20Detection%20System.md) |
| 3 | **Secure IoT Communication Using Encryption** | Send sensor data between devices and server with encryption so it cannot be read or tampered with. | ⭐⭐⭐ | [Read PRD](Secure%20IoT%20Communication%20Using%20Encryption/PRD%20Secure%20IoT%20Communication%20Using%20Encryption.md) |
| 4 | **Secure OTA Firmware Update System** | Update ESP32 firmware over Wi-Fi safely, with verification so fake firmware is rejected. | ⭐⭐⭐⭐ | [Read PRD](Secure%20OTA%20Firmware%20Update%20System/PRD%20Secure%20OTA%20Firmware%20Update%20System.md) |
| 5 | **Tamper Detection and Secure Embedded Device** | Detect physical tampering of a device or enclosure and respond securely. | ⭐⭐⭐ | [Read PRD](Tamper%20Detection%20and%20Secure%20Embedded%20Device/PRD%20Tamper%20Detection%20and%20Secure%20Embedded%20Device.md) |
| 6 | **Multi-Factor Authentication-Based Smart Access System** | Door/access control needing more than one proof (for example RFID card plus PIN or biometric). | ⭐⭐⭐ | [Read PRD](Multi-Factor%20Authentication-Based%20Smart%20Access%20System/PRD%20Multi-Factor%20Authentication-Based%20Smart%20Access%20System.md) |

### 🤖 AI / Machine Learning

| # | Project | What you will build | Difficulty | PRD |
|---|---------|--------------------|-----------|-----|
| 7 | **Human Activity Recognition Using Wearable Sensors** | Recognise activities like walking, running, sitting from motion-sensor data. | ⭐⭐⭐⭐ | [Read PRD](Human%20Activity%20Recognition%20Using%20Wearable%20Sensors/PRD%20Human%20Activity%20Recognition%20Using%20Wearable%20Sensors.md) |
| 8 | **Intelligent Plant Disease and Stress Detection** | Spot plant disease or stress from images and sensor readings. | ⭐⭐⭐⭐ | [Read PRD](Intelligent%20Plant%20Disease%20and%20Stress%20Detection/PRD%20Intelligent%20Plant%20Disease%20and%20Stress%20Detection.md) |
| 9 | **Intelligent Waste Classification System** | Classify waste (plastic, paper, metal and so on) automatically using a trained model. | ⭐⭐⭐ | [Read PRD](Intelligent%20Waste%20Classification%20System/PRD%20Intelligent%20Waste%20Classification%20System.md) |
| 10 | **ML-Based Energy Consumption Prediction** | Predict future energy usage from past consumption data. | ⭐⭐⭐ | [Read PRD](ML-Based%20Energy%20Consumption%20Prediction/PRD%20ML-Based%20Energy%20Consumption%20Prediction.md) |
| 11 | **Predictive Maintenance System Using Vibration Analysis** | Detect early signs of machine failure from vibration signals. | ⭐⭐⭐⭐ | [Read PRD](Predictive%20Maintenance%20System%20Using%20Vibration%20Analysis/PRD%20Predictive%20Maintenance%20System%20Using%20Vibration%20Analysis.md) |

### ⚙️ Core Embedded Systems

| # | Project | What you will build | Difficulty | PRD |
|---|---------|--------------------|-----------|-----|
| 12 | **Embedded Memory Management and Fault Detection System** | Track memory usage and detect faults such as leaks, overflows and crashes on a microcontroller. | ⭐⭐⭐⭐ | [Read PRD](Embedded%20Memory%20Management%20and%20Fault%20Detection%20System/PRD%20Embedded%20Memory%20Management%20and%20Fault%20Detection%20System.md) |
| 13 | **Embedded Processor Performance Benchmarking Platform** | Measure and compare the speed and efficiency of different microcontrollers. | ⭐⭐⭐ | [Read PRD](Embedded%20Processor%20Performance%20Benchmarking%20Platform/PRD%20Embedded%20Processor%20Performance%20Benchmarking%20Platform.md) |
| 14 | **Linux-Based Embedded Device Monitoring System** | Monitor CPU, memory, temperature and services of a Linux device such as a Raspberry Pi. | ⭐⭐⭐ | [Read PRD](Linux-Based%20Embedded%20Device%20Monitoring%20System/PRD%20Linux-Based%20Embedded%20Device%20Monitoring%20System.md) |
| 15 | **Low-Cost Embedded Logic Analyser** | Build a budget logic analyser to capture and display digital signals. | ⭐⭐⭐⭐ | [Read PRD](Low-Cost%20Embedded%20Logic%20Analyser/PRD%20Low-Cost%20Embedded%20Logic%20Analyser.md) |
| 16 | **Real-Time Operating System Task Scheduler** | Build or study a task scheduler for an RTOS (for example FreeRTOS on ESP32). | ⭐⭐⭐⭐ | [Read PRD](Real-Time%20Operating%20System%20Task%20Scheduler/PRD%20Real-Time%20Operating%20System%20Task%20Scheduler.md) |

> ⭐ = easier, ⭐⭐⭐⭐ = harder. Ratings are a rough guide; check the PRD for the real requirements.

---

## 🎯 How to choose a project

Ask yourself these questions:

| Question | Suggestion |
|----------|-----------|
| I am new to ESP32 / Arduino | Pick a ⭐⭐⭐ project, such as the Smart Home Automation Platform |
| I like coding and data | Try an **AI / ML** project |
| I like cybersecurity | Try a **Security** project |
| I like low-level hardware and how processors work | Try a **Core Embedded** project |
| I do not have the components | Read the "Hardware" section of the PRD first, then ask your senior what is available in the lab |

**Team size:** 2 to 4 members. **One team per project**, so tell your senior your choice before you start.

---

## 📖 What is a PRD? How do I read it?

A **PRD (Product Requirements Document)** is the blueprint of a project. Think of it as a recipe: you read it before you start cooking.

> 💡 The PRD files are written in **Markdown (.md)**. Click the file on GitHub and it will display nicely formatted, with tables and headings. You do not need any special software.

**How to read it:** do not try to read everything at once. Follow this order:

1. **Read the overview and problem** to understand *what* and *why*.
2. **Note what is out of scope.** Do not build things marked as non-goals.
3. **Make a checklist** from the requirements. Items marked **Must** are compulsory, **Should** are good to have, **Could** are bonus.
4. **Look at the hardware / tools list** and make a shopping list.
5. **Draw the architecture** in your notebook so you understand how the parts connect.
6. **Follow the milestones**, building one small piece at a time.
7. **Check the risks** before wiring or testing.

> ⚠️ **Safety:** if your project involves **mains (230V) electricity**, always start with low-voltage loads (LED, small 5V/12V motor) and **never work on mains wiring without your senior or a qualified person present.**

---

## ⚡ Quick Start (5 steps)

1. **Create a GitHub account** (see below) and send your username to your senior.
2. **Pick a project** and form a team.
3. **Open the project folder** and read the PRD.
4. **Create your team folder** inside the project folder and add a short `README.md` for your team.
5. **Build step by step** and upload your progress at least once a week.

---

## 🧑‍💻 GitHub for Beginners (no command line needed)

> You only need a **web browser** for Option A. Start there if you are new.

### Step 0: Create a GitHub account
1. Go to **https://github.com** and click **Sign up**.
2. Use your college email, choose a simple username, and verify your email.
3. Send your username to your senior so they can add you as a **collaborator** (you will get an email invitation; click **Accept**).

---

### ✅ Option A: Browser only (easiest)

#### A1. Download the whole repository to read PRDs offline
1. Open the repository page.
2. Click the green **`<> Code`** button.
3. Click **Download ZIP**.
4. Right-click the ZIP file → **Extract All**.
5. Open your project's folder and read the PRD `.md` file (any text editor or VS Code will open it).

#### A2. Create your team folder and upload your work
1. Open the repository on GitHub and click your **project folder**.
2. Click **Add file → Create new file**.
3. In the name box type: `your-team-name/README.md` (typing `/` creates a folder automatically).
4. Write a short description of your team and project, then scroll down and click **Commit changes** (this means "save").
5. To add code or photos: open your team folder, click **Add file → Upload files**, drag and drop your files, then click **Commit changes**.

> 📝 A **commit message** is a short note about what you changed, for example *"Added DHT22 sensor code"*.

---

### 🖥️ Option B: GitHub Desktop (a clickable app, no commands)

1. Download **GitHub Desktop** from https://desktop.github.com and install it.
2. Sign in with your GitHub account.
3. Click **File → Clone repository**, select this repository, choose a folder, and click **Clone**.
4. Add or edit files inside **your team folder** as normal.
5. In GitHub Desktop you will see your changes on the left. Type a short summary at the bottom-left, then click **Commit to main**.
6. Click **Push origin** in the top bar to upload.
7. Every day before starting work, click **Fetch origin**, then **Pull origin**, to get the latest updates.

---

### ⌨️ Option C: Command line (for those who want to learn)

Open **PowerShell** (Windows) or Terminal (Mac/Linux):

```bash
# 1. Download the repository (only once)
git clone https://github.com/IETE-ISF/IETE-Projects-.git
cd IETE-Projects-

# 2. Get the latest updates (every time you start work)
git pull

# 3. After adding or editing files in your team folder
git add .
git commit -m "Short message about what you did"
git push
```

> 💡 **Folder names with spaces:** put the name in quotes when using `cd`, for example `cd "IoT Intrusion Detection System"`. Without quotes it will not work.

---

### 🆘 Common problems

| Problem | Fix |
|---------|-----|
| "Permission denied" when uploading | Ask your senior to add you as a **collaborator**, then accept the email invite |
| `cd` says "positional parameter cannot be found" | The folder name has spaces. Put it in **quotes**: `cd "Folder Name"` |
| "I deleted something by mistake" | Do not panic. GitHub keeps history. Tell your senior and it can be restored |
| "Conflict" message | Two people edited the same file. Ask your senior, and avoid editing the same file at the same time |
| "File too large" | GitHub rejects files over 100 MB. Share videos through Google Drive and put the link in your README |

---

## 🛠️ Software to Install

You do not need everything. Install what your PRD asks for.

| Software | Used for | Link |
|----------|----------|------|
| **Arduino IDE 2.x** | Programming the ESP32 | https://www.arduino.cc/en/software |
| **ESP32 board package** | Lets Arduino IDE work with ESP32 (open *Boards Manager* and search "esp32") | Inside Arduino IDE |
| **VS Code** | Writing code and reading PRDs | https://code.visualstudio.com |
| **PlatformIO** (optional) | Advanced embedded development in VS Code | Extension in VS Code |
| **Python 3** | ML projects, backends, scripts | https://www.python.org |
| **Node.js (LTS)** | Web dashboards and backends | https://nodejs.org |
| **GitHub Desktop** (optional) | Easy uploading | https://desktop.github.com |

**ESP32 USB tip:** if your computer does not detect the board, install the **CP210x** or **CH340** USB driver (depends on your board).

---

## 🗺️ Suggested Learning Path

Do not try to build everything at once. For **any** project:

1. **Set up your tools** and run a basic example (for example blink an LED).
2. **Get one small piece working** (read one sensor, or load one dataset).
3. **Print results** to the Serial Monitor or terminal and confirm they make sense.
4. **Connect the pieces** (Wi-Fi, server, model, display, whatever the PRD describes).
5. **Add the "Must" features** from the PRD, one at a time.
6. **Add "Should" and "Could" features** if time permits.
7. **Test against the success metrics** in the PRD.
8. **Document everything** (README, circuit diagram, photos, results) and present.

> This matches the **Milestones** section in each PRD.

### What your team `README.md` should contain
- Team name and member names
- Project title
- Components / software used
- Circuit diagram or architecture diagram
- How to run your code
- Progress: which **Must** features are done

---

## ✅ Rules and Good Habits

**Do ✔️**
- Work only inside **your own team folder**.
- Upload progress **at least once a week**.
- Write clear commit messages.
- Add **circuit diagrams, photos and results.** They help the next batch.
- Comment your code.
- Ask questions early. Nobody will judge you.

**Don't ❌**
- **Never upload Wi-Fi names/passwords, passwords or API keys.** Keep them in a separate file such as `secrets.h` or `.env` and list that file in a `.gitignore`.
- Do not edit or delete other teams' folders or the PRDs.
- Do not upload huge files (videos, installers, datasets over 100 MB).
- Do not copy-paste code you do not understand. You may be asked to explain it.
- Do not work on mains voltage without supervision.

---

## 📚 Glossary (confusing words explained)

| Word | Simple meaning |
|------|---------------|
| **Repository (repo)** | A project folder stored on GitHub |
| **Clone** | Download the repo to your computer, still linked to GitHub |
| **Commit** | Save a snapshot of your changes with a note |
| **Push** | Upload your commits to GitHub |
| **Pull** | Download the latest changes from GitHub |
| **Fork** | Your own personal copy of someone else's repo |
| **Pull Request (PR)** | A request asking the owner to accept your changes |
| **Branch** | A separate line of work so you do not break the main code |
| **README** | The "welcome page" of a repo or folder (this file!) |
| **PRD** | Project plan: what to build and why |
| **Markdown (.md)** | A simple text format that GitHub displays neatly |
| **ESP32** | A small Wi-Fi + Bluetooth microcontroller board |
| **Firmware** | The program that runs on the microcontroller |
| **RTOS** | Real-Time Operating System, software that schedules tasks with precise timing |
| **OTA** | Over-The-Air update: updating firmware wirelessly |
| **MQTT** | A lightweight messaging system that IoT devices use to talk to a server |

---

## 🙋 Need Help?

1. **Read the PRD again.** Most answers are there.
2. **Ask your teammates.**
3. **Ask your senior / the IETE-ISF core team.**
4. If you are stuck on GitHub, send a screenshot of the error to your senior.

---

### 🎯 Final Tip

> Build **small and test often.** A project where one sensor works and shows a value on screen is already **a big step**. The rest is adding features one by one.

**Happy building! 🚀**
*IETE ISF*
