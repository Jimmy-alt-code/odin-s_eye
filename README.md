# 👁️ Odin's Eye

**Odin's Eye** is an open-source, AI-powered deepfake and synthetic-media detection platform built to analyze and verify manipulated images and videos. It pairs a modern React dashboard with a dedicated Python detection backend (`deepfake_radar_backend`) to help developers, journalists, and digital platforms spot altered media and inspect confidence metrics.

---

## 🚀 Key Features

- **Synthetic Media & Deepfake Detection:** Analyzes uploaded images and video frames via `deepfake_radar_backend` for facial manipulation and generation artifacts.
- **Interactive Analysis Dashboard:** Displays authenticity verdicts, confidence breakdowns, and visual metrics using D3.js and Recharts.
- **One-Click Local Startup:** Includes Windows startup scripts (`start-deepfake-radar.bat` and `start-deepfake-radar.ps1`) alongside detailed setup docs (`SETUP_INSTRUCTIONS.md`).
- **Responsive Modern UI:** Built with React 18, Vite, Tailwind CSS, and Framer Motion for fast uploads and real-time status feedback.

---

## 🛠️ Tech Stack

- **Frontend:** React 18, Vite, Redux Toolkit, React Router v6, Tailwind CSS, Framer Motion
- **Data Visualization:** D3.js, Recharts
- **Backend & AI Pipeline:** Python (`deepfake_radar_backend`)

---

## 📁 Project Structure

```text
odin-s_eye/
├── deepfake_radar_backend/  # Python AI/ML detection backend & inference API
├── public/                  # Static frontend assets
├── src/                     # React frontend source code (components, pages, styles)
├── SETUP_INSTRUCTIONS.md    # Detailed environment & backend setup guide
├── DEPLOYMENT_STATUS.md     # Current deployment & build status notes
├── start-deepfake-radar.bat # Windows batch launcher
├── start-deepfake-radar.ps1 # Windows PowerShell launcher
├── package.json             # Frontend dependencies and scripts
└── vite.config.js           # Vite configuration


⚙️ Quick Start
Clone the repository:

Bash
git clone [https://github.com/Jimmy-alt-code/odin-s_eye.git](https://github.com/Jimmy-alt-code/odin-s_eye.git)
cd odin-s_eye
Follow the full setup guide:
Check SETUP_INSTRUCTIONS.md for backend Python dependencies and environment variables.

Run the application:

Windows quick launch: Run start-deepfake-radar.bat or start-deepfake-radar.ps1

Frontend dev server:

Bash
npm install
npm run dev
📄 License
This project is open-source under the MIT License.


3. **Click `Commit changes...`:** Once pasted, click the green **`Commit changes...`** button in the top-right corner, then click **`Commit changes`** in the popup dialog.

---

### One Important Security Check (`.env` File)
Notice in your left file list that **`.env`** is committed directly to the public repository[cite: 2]. Before submitting your Claude application:
* Click on **`.env`** in that left sidebar to check if it contains any secret API keys, passwords, or private tokens.
* If it only has safe local URLs (like `VITE_API_URL=h
