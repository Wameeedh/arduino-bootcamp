# 🛠️ Getting Started with Arduino
---

## 💻 Install the Arduino IDE

Download the IDE from **<https://www.arduino.cc/en/software>**, then follow the video for your system:

| System | Video |
|--------|-------|
| 🪟 Windows | [Watch on YouTube](https://www.youtube.com/watch?v=wkWVTNgpgOg) |
| 🐧 Linux | [Watch on YouTube](https://www.youtube.com/watch?v=AKYQOttW158) |

---

## 🎯 Select Your Board and Port

### 1. Choose the board and port

1. Plug the board in with the USB cable.
2. Click the board selector at the top of the IDE.
3. Choose **Arduino UNO** and the port it is connected to.

---

## 📚 Install Libraries

Libraries are ready-made code that make it easy to use sensors, screens and other modules.

### Method 1: Library Manager (recommended)

1. Open **Sketch → Include Library → Manage Libraries…** (or click the books icon in the left sidebar).
2. Type the name of the library in the search bar.
3. Click **Install**. If the IDE asks to install dependencies, click **Install all**.

For example, for an OLED screen you can search for:

| Library | Used for |
|---------|----------|
| `Adafruit SSD1306` | OLED display |
| `Adafruit GFX Library` | Graphics for displays |

### Method 2: Install from a ZIP file

Use this when a library is not available in the Library Manager (for example, one downloaded from GitHub).

1. Download the library as a `.zip` file. Do **not** extract it.
2. Open **Sketch → Include Library → Add .ZIP Library…**.
3. Select the `.zip` file and click **Open**.

### Use a library in your code

After installing, add it to your sketch with **Sketch → Include Library → (library name)**. The IDE writes the `#include` line for you.

---

*Happy building! 💡 — Wameedh Scientific Club*
