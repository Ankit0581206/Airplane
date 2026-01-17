# ✈️ Airplane Game – Computer Graphics Mini Project

**Python 3.9+ OpenGL Implementation**

A 2D airplane game demonstrating **core Computer Graphics algorithms** implemented from scratch using **Python, OpenGL, and Pygame**.

---

## 📌 Key Highlights

* Manual implementation of classic **CG algorithms**
* Platform-independent (macOS, Linux, Windows)
* Uses **OpenGL for rendering**, not high-level engines
* Suitable for **Computer Graphics lab / mini-project**

---

## 🧩 Requirements

### Software

* **Python** ≥ 3.9
* **pip** ≥ 21
* **OpenGL-capable GPU** (integrated is sufficient)

### Python Libraries

* `pygame`
* `PyOpenGL`
* `PyOpenGL_accelerate` *(optional)*
* `numpy`

---

## 🛠 Installation

### ✅ Recommended (All Platforms)

Create a **virtual environment** to avoid dependency issues.

```bash
python3 -m venv venv
source venv/bin/activate        # Linux / macOS
venv\Scripts\activate           # Windows
```

Upgrade pip:

```bash
pip install --upgrade pip
```

---

## 🍎 macOS (Apple Silicon M1 / M2 / M3)

```bash
pip install pygame PyOpenGL PyOpenGL_accelerate numpy
```

If `PyOpenGL_accelerate` fails:

```bash
pip install pygame PyOpenGL numpy
```

**Notes**

* Uses Metal → OpenGL translation internally
* Works best with Python from `python.org` or Homebrew

---

## 🐧 Linux (Ubuntu / Debian / Arch / Fedora)

### Step 1: Install system OpenGL dependencies

```bash
# Ubuntu / Debian
sudo apt update
sudo apt install -y python3-dev python3-pip \
freeglut3 freeglut3-dev \
mesa-utils libglu1-mesa-dev
```

```bash
# Arch Linux
sudo pacman -S python python-pip mesa glu freeglut
```

```bash
# Fedora
sudo dnf install python3 python3-pip mesa-libGL mesa-libGLU freeglut
```

### Step 2: Install Python packages

```bash
pip install pygame PyOpenGL PyOpenGL_accelerate numpy
```

### Verify OpenGL

```bash
glxinfo | grep "OpenGL version"
```

---

## 🪟 Windows 10 / 11

### Step 1: Install Python

* Download from: [https://www.python.org/downloads/](https://www.python.org/downloads/)
* ✅ Check **“Add Python to PATH”**

### Step 2: Install dependencies

```powershell
pip install pygame PyOpenGL PyOpenGL_accelerate numpy
```

### Common Windows Fixes

If OpenGL errors occur:

* Update **GPU drivers** (Intel / NVIDIA / AMD)
* Avoid running inside Remote Desktop
* Run using **Command Prompt**, not PowerShell (older GPUs)

---

## ▶️ Running the Game

```bash
cd Airplane
python main.py
```

> On Windows:

```bash
python main.py
```

---

## 🎮 Controls

| Key       | Action                      |
| --------- | --------------------------- |
| **↑ / W** | Fly up                      |
| **↓ / S** | Fly down                    |
| **SPACE** | Boost (consumes extra fuel) |
| **P**     | Pause / Resume              |
| **ESC**   | Quit game                   |

---

## 📁 Project Structure

```
Airplane/
├── main.py                  # Game entry point and main loop
├── game_objects.py          # Airplane, Missile, Cloud, Fuel, etc.
├── renderer.py              # OpenGL rendering logic
├── graphics_algorithms.py   # CG algorithms (line, circle, clipping)
└── README.md                # Documentation
```

---

## 🧠 Implemented Computer Graphics Algorithms

### 1️⃣ Bresenham’s Line Drawing Algorithm

* Polygon outlines
* Propeller blades
* HUD / UI elements
* Integer-only arithmetic (high efficiency)

---

### 2️⃣ Midpoint Circle Algorithm

* Clouds
* Engine parts
* Outline & filled circles
* Uses **8-way symmetry**

---

### 3️⃣ Midpoint Ellipse Algorithm

* Airplane cockpit
* Flame effects
* Outline & filled ellipses
* Uses **4-way symmetry**

---

### 4️⃣ 2D Transformations (Homogeneous Coordinates)

All transformations use **3×3 matrices**:

* Translation
* Rotation
* Scaling
* Rotation about arbitrary points

Matrix representation:

```
| a  b  tx |   | x |   | x' |
| c  d  ty | × | y | = | y' |
| 0  0  1  |   | 1 |   | 1  |
```

---

### 5️⃣ Cohen–Sutherland Line Clipping

* Viewport clipping
* 4-bit region codes
* Trivial accept / reject

---

### 6️⃣ Sutherland–Hodgman Polygon Clipping

* Polygon clipping against rectangular viewport
* Edge-by-edge clipping
* Supports complex shapes

---

## 🚀 Game Features

* Infinite scrolling background with **parallax effect**
* Dynamic missile spawning (difficulty scaling)
* Fuel system with collectibles
* AABB collision detection
* Particle-based explosions
* Animated propeller (rotation transform)
* Scrolling terrain

---

## 🧪 Troubleshooting

### Black Screen

* Ensure GPU drivers are installed
* Run outside VM / Remote Desktop

### `pygame.error: OpenGL support not available`

* Install OpenGL system libraries (Linux)
* Update graphics drivers (Windows)

### Low FPS

* Disable `PyOpenGL_accelerate`
* Reduce window size


## 👥 Authors

**Ankit Kumar Karn**

**Aditya Shrestha**


