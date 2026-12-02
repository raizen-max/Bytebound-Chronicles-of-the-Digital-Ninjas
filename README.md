<div align="center">

<img src="docs/banner.png" alt="Bytebound title screen background" width="640">

# BYTEBOUND
### Chronicles of the Digital Ninjas

**A pixel-art Java story game where you fix a crashed company by fixing its code.**

![Java](https://img.shields.io/badge/Java-Swing-B3121F?style=for-the-badge&logo=openjdk&logoColor=white)
![Genre](https://img.shields.io/badge/Genre-Point--and--Click%20Story-0A2A5E?style=for-the-badge)
![Course](https://img.shields.io/badge/OOP%20101-BatStateU-2F7D5B?style=for-the-badge)

*It's Friday, 4:55 PM. One merge. One God Object. Zero weekend plans.*

</div>

---

## Table of Contents

1. [Project Overview](#-project-overview)
2. [Project Features](#-project-features)
3. [OOP Principles Applied](#-oop-principles-applied)
4. [Project Structure](#-project-structure)
5. [How to Run the Program](#-how-to-run-the-program)
6. [Sample Screenshots](#-sample-screenshots)
7. [Thank You](#-thank-you)
8. [Team Members](#-team-members)
9. [Acknowledgment](#-acknowledgment)

---

## 🥷 Project Overview

**Bytebound: Chronicles of the Digital Ninjas** is a Java Swing, pixel-art, point-and-click story game about object-oriented programming.

You play **Alex**, a Senior Java Architect. It is 4:55 PM on a Friday when junior developer **Lucy** merges a "SuperManager" God Object and the company's whole checkout system crashes. Across **three acts and nine scenes**, you talk to your coworkers, click around the office, and repair the broken code by solving fill-in-the-blank Java puzzles.

The "digital ninjas" are the developers themselves: they work fast and quietly under pressure, fixing a disaster before the rest of the world notices.

**Why we made it:** many students find OOP too abstract, and teachers often lack engaging material for it. In Bytebound you *see what happens* when OOP principles are ignored, then fix it yourself.

**Who it is for:** IT students reviewing OOP, IT educators looking for a supplementary activity, and IT enthusiasts who like to learn by playing.

---

## ✨ Project Features

| Feature | What it does |
|---|---|
| **Point-and-click exploration** | Click characters, monitors and objects (hotspots) in each scene. Hotspots unlock in order and an objective tracker shows what to do next. |
| **Story and dialogue** | A 9-scene, 3-act story with character portraits and talking animations, loaded from `script/dialogue.txt`. A dialogue log lets you reread past lines. |
| **7 Java code puzzles** | 3 main puzzles and 4 mini-fixes. Pick the correct line of code from four options. Every step has a hint and an explanation. |
| **Three live meters** | **Sanity**, **Tech Debt** and **JVM Heap** react to every correct answer, mistake and hint. |
| **RUN GC** | Press the RUN GC button (or the `G` key) during Puzzle 3 to free up heap before it overflows. |
| **Multiple endings** | Ending A (Clean Architecture), Ending B (The Spaghetti Patch) or a Game Over, followed by a credits screen with an animated class diagram. |
| **Autosave and save slots** | The game autosaves at the start of every scene. Quick save and quick load, plus save slots in the menu. |
| **Settings** | Toggle animations and fullscreen. Settings are remembered between runs. |

### The puzzles

| # | Puzzle | File you are fixing | Concept |
|---|---|---|---|
| 1 | Refactor `extends` → `implements` | `CreditCardPayment.java` | Inheritance vs. interfaces |
| 2 | Encapsulation and access modifiers | `UserAccount.java` | Encapsulation |
| 3 | Abstraction and dynamic method dispatch | `Transaction.java` | Abstraction, polymorphism (has the RUN GC button) |
| 4 | Mini-fix: extract `taxRate` into a constants class | `TaxConstants.java` | Constants |
| 5 | Mini-fix: try-with-resources | `ReportJob.java` | Exception handling |
| 6 | Mini-fix: Singleton connection manager | `ConnectionManager.java` | Design pattern |
| 7 | Mini-fix: restore the DTO getters | `UserDTO.java` | Encapsulation (DTOs) |

### Game controls

| Key | Action |
|---|---|
| Mouse click | Talk, click hotspots, pick puzzle answers |
| `Space` / `Enter` | Continue dialogue, confirm |
| `↑` / `↓` | Move through the title menu |
| `G` | RUN GC (in puzzles that have the button) |
| `F5` / `F9` | Quick save / quick load (only while exploring a scene) |
| `F11` | Toggle fullscreen |
| `Esc` | Open the in-game menu |

---

## 🧱 OOP Principles Applied

Everything below points to real code in `src/Main/`.

### 🔒 Encapsulation
**Where:** `Player.java`

The player's story flags live in a package-private `ArrayList` and are only reached through `has()`, `set()`, `hasAll()` and `claim()`. The three meters are changed through `changeSanity()`, `changeDebt()` and `changeHeap()`, which clamp each value between 0 and 100, so a meter can never go out of range.

```java
public void changeSanity(int d) { sanity = Math.max(0, Math.min(100, sanity + d)); }
public void set(String flag)    { if (!flags.contains(flag)) flags.add(flag); }
```

Private helpers hide internals too: `SaveManager.file()` and `read()`, and `EventHandler.advance()`, `runCommand()` and `tick()`.

> **Known limitation:** the meter fields (`sanity`, `techDebt`, `heap`) are still `public`, so some classes (for example `SaveManager.load()`) write them directly. Making them `private` is on our to-do list.

### 🧬 Inheritance
**Where:** `UI.java` (nested classes)

Our custom interface components extend Swing and AWT classes, reusing their behavior and adding the game's pixel-art look.

| Child class | Extends |
|---|---|
| `MenuButton` | `JButton` |
| `LayerPanel` | `JPanel` |
| `UmlPanel` | `JPanel` |
| `Pointer`, `Divider`, `TitleCard` | `JComponent` |
| `HotspotClick` | `MouseAdapter` |

```java
static class MenuButton extends JButton { ... }
static class Pointer extends JComponent { ... }
```

### 🎭 Polymorphism
**Where:** `UI.java`, `MenuUI.java`

Each custom component **overrides** `paintComponent()`, so Swing draws every one of them in its own way through the same method call (`MenuButton`, `Pointer`, `Divider`, `TitleCard`, `UmlPanel`). Buttons also pass different `ActionListener` objects to the same `addActionListener()` method. For example, the deploy **Yes** and **No** buttons call `deploy(true)` and `deploy(false)`.

### 🫥 Abstraction
**Where:** `EventHandler.java`, `GameManager.java`, `PuzzleHandler.java`, `SaveManager.java`

The rest of the game uses simple calls and does not care how things work inside:

- **Java interfaces:** `ActionListener` (the game timer and every button), `Runnable` (`GameManager.main`, keyboard shortcuts) and `MouseAdapter` (hotspot clicks).
- **Data hidden behind methods:** `Puzzles.get(id)`, `SceneData.info(n)`, `Cast.role(name)` and `SaveManager.save()` / `load()` hide the puzzle data, scene data and file handling.

> We use Java's interfaces but did not declare an abstract class or interface of our own. The abstract `Transaction` class belongs to Puzzle 3's lesson, not to the game's classes.

---

## 🗂️ Project Structure

```text
Bytebound-Chronicles-of-the-Digital-Ninjas/
├── README.md
├── src/
│   └── Main/
│       ├── GameManager.java     # Entry point (main). Creates and connects every part
│       ├── Player.java          # Meters, play stats and story flags
│       ├── SceneChanger.java    # Title screen, scenes and endings
│       ├── SceneData.java       # Scene info, actors, hotspots and objectives
│       ├── EventHandler.java    # Dialogue script, commands, hotspot clicks, game timer
│       ├── PuzzleHandler.java   # Runs puzzles step by step and checks answers
│       ├── Puzzles.java         # Data for the seven puzzles
│       ├── SaveManager.java     # Autosave, quick save and save slots
│       ├── Settings.java        # Remembers animations and fullscreen choices
│       ├── UI.java              # Swing window, HUD, panels and custom components
│       ├── MenuUI.java          # In-game menu (save, load, settings, dialogue log)
│       ├── Actor.java           # A character on screen
│       ├── Hotspot.java         # A clickable spot in a scene
│       └── Cast.java            # Character names and job titles
├── script/
│   └── dialogue.txt             # The whole story script
├── assets/
│   ├── backgrounds/             # Scene backgrounds
│   ├── portraits/               # Character portraits
│   └── ui/                      # Logo and interface art
├── Sprite Files/                # Piskel sprite sources for every character
└── docs/                        # README images and the UML diagram
```

The game also creates `saves/` (save files) and a settings file the first time you play or quit.

### UML Class Diagram

<a href="docs/UML_Class_Diagram.png">
  <img src="docs/UML_Class_Diagram.png" alt="Bytebound UML class diagram" width="100%">
</a>

*Click the image to open it full size, or download the [PDF version](docs/UML_Class_Diagram.pdf) (text stays sharp when you zoom).*

### Meet the cast

<img src="docs/cast.png" alt="Bytebound characters" width="480">

---

## 🚀 How to Run the Program

### What you need
- **JDK 17 or newer** (the story itself mentions Java 17). Check with `java -version` and `javac -version`.
- **Git** (optional, only to clone).
- A desktop screen. The game uses a 16:9 window that can be resized or put in fullscreen with `F11`.

### Option A: Command line

> ⚠️ Run these commands **from the project's root folder**, because the game loads `script/dialogue.txt` and `assets/` using relative paths.

```bash
# 1. Clone the project
git clone https://github.com/raizen-max/Bytebound-Chronicles-of-the-Digital-Ninjas.git
cd Bytebound-Chronicles-of-the-Digital-Ninjas

# 2. Compile into an "out" folder
mkdir out
javac -d out src/Main/*.java

# 3. Run
java -cp out src.Main.GameManager
```

On Windows (PowerShell or Command Prompt), compile with `javac -d out src\Main\*.java`.

### Option B: IntelliJ IDEA / Eclipse / VS Code
1. Open the project's **root folder** (not `src`).
2. Make sure the project SDK is **JDK 17+**.
3. Run **`src/Main/GameManager.java`**.
4. Set the **working directory** to the project root if your IDE asks.

### Troubleshooting

| Problem | Fix |
|---|---|
| Missing dialogue or blank art | You started the game from the wrong folder. Run it from the project root. |
| `javac` not found | Install a full JDK, not just a JRE. |
| **Continue** is greyed out | There is no autosave yet. Press **New Game** first. |

### Quick play guide
1. Press **New Game** and talk to Granger.
2. Click the highlighted hotspots. The objective tracker tells you what to do next.
3. When a puzzle opens, choose the line of code that fixes the problem. Use a hint if you are stuck, but watch your meters.
4. Keep **Sanity** above 0 and **JVM Heap** below 100%, or the game ends.

---

## 📸 Sample Screenshots

<img src="docs/screenshots/storyboard.png" alt="Bytebound sample screenshots: title screen, Scene 1, Puzzle 1, Puzzle 3, Scene 7, Game Over" width="100%">

| # | Screenshot | What it shows |
|---|---|---|
| 1 | Title screen | New Game, Continue, Load Game, Settings, Exit |
| 2 | Scene 1: explore the office | Click characters and objects; the objective tracker at the bottom |
| 3 | Puzzle 1 | Refactor `extends` → `implements` |
| 4 | Puzzle 3 | Abstract class and the RUN GC button |
| 5 | Scene 7 | Heap critical: the meters react |
| 6 | Game Over | `EXCEPTION IN THREAD "MAIN"` |

### Highlights
- **Learn by consequence:** wrong answers raise Tech Debt and Heap and lower Sanity, so messy code has a price.
- **Three outcomes:** how cleanly you code decides your ending.
- **No internet, no account:** everything runs locally with standard Java. There are no third-party libraries.

---

## 💙 Thank You

Thank you for playing Bytebound and for reading this far! We built this game to show that OOP does not have to feel abstract: sometimes the best way to learn clean code is to survive a very bad Friday.

If you enjoyed it, feel free to ⭐ the repository.

---

## 👥 Team Members

**Team ReneVerse** (Team 04), Section **IT 2107**

| Name | GitHub |
|---|---|
| Dan Raizen M. Llaneta | [@raizen-max](https://github.com/raizen-max) |
| Vince Joseph Nolan L. Medel | [@vjnleywin](https://github.com/vjnleywin) |
| Carmichael Phillip S. Perez | [@Malicious-Railcannon-II](https://github.com/Malicious-Railcannon-II) |

All three of us shared the planning, programming, testing, debugging, writing and designing.

---

## 🙏 Acknowledgment

- **Ms. Fatima Marie P. Agdon, MSCS**, our OOP 101 instructor, for the guidance and feedback on this project.
- **Batangas State University, The National Engineering University, Alangilan Campus** and the **College of Informatics and Computing Sciences**, for the course and the opportunity.
- **[Piskel](https://www.piskelapp.com/)**, the free pixel-art editor we used to draw our character sprites.
- **RyiSnow**, whose Java game tutorials inspired our `SceneChanger` idea (credited in the code).

---

<div align="center">

**OOP 101 – Object-Oriented Programming · Information Technology Department · 1st Semester, AY 2026–2027**

*Leading Innovations, Transforming Lives, Building the Nation*

</div>
