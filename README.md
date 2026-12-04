<div align="center">
  <h1>Dino Runner — OpenTK 3D Voxel</h1>
  <p>
    <img src="https://img.shields.io/badge/C%23-74070D?style=for-the-badge&logo=csharp&logoColor=FCF7E9" alt="C#" />
    <img src="https://img.shields.io/badge/.NET_8.0-46462A?style=for-the-badge&logo=dotnet&logoColor=FCF7E9" alt=".NET 8.0" />
    <img src="https://img.shields.io/badge/OpenTK_4-240B0C?style=for-the-badge&logo=opengl&logoColor=F3E3B2" alt="OpenTK 4" />
    <img src="https://img.shields.io/badge/GLSL_Shaders-74070D?style=for-the-badge" alt="GLSL Shaders" />
  </p>
</div>


<p align="center"><img src="CG/assets/gameplay.gif" alt="Dino Runner Gameplay" width="50%" /></p>

---

### Overview

A 3D voxel reimagining of the classic **Chrome Dino** endless runner, built from scratch in **C# (.NET 8.0)** using **OpenTK 4** and **OpenGL 3.3 Core**. Developed as a Computer Graphics project, the game renders all characters, obstacles, and parallax scenery procedurally without relying on external game engines.

---

### Technical & Graphical Features

* **Procedural Voxel Models:** Both the Dino (`Player`) and obstacles (`Cactus`) are constructed from individual 3D cube primitives (`Utils.DrawCube()`) with multi-part coloring, animated running leg frames, and periodic eye-blinking timers.
* **Dynamic Day/Night Shader Cycle:** Custom vertex and fragment GLSL shaders (`vertex.glsl` / `fragment.glsl`) smoothly interpolate sky clear colors and scene lighting via a `brightness` uniform every 500 points.
* **Multi-Layer 3D Parallax:** Infinite scrolling background (`Background3D`) featuring layered mountain ranges and clouds moving at distinct depth speeds with seamless tile wrapping.
* **AABB Collision & Physics:** Frame-rate-independent gravity, jump impulse mechanics, randomized obstacle spawn intervals, and Axis-Aligned Bounding Box (`CheckCollision`) detection.

---

### Project Architecture

| File / Module | Responsibility |
| :--- | :--- |
| **`Program.cs`** | Configures `NativeWindowSettings` (800×600) and initializes the `GameWindow` loop. |
| **`DinoGame.cs`** | Core game loop (`OnLoad`, `OnUpdateFrame`, `OnRenderFrame`), score tracking, day/night interpolation, and AABB collision detection. |
| **`Player.cs`** | Voxel dinosaur mesh builder, jump physics, leg-cycle animation, and eye-blinking state machine. |
| **`Cactus.cs`** | Multi-part voxel obstacle generator (sand base, trunk, arms, and spines) with horizontal movement. |
| **`Background3D.cs`** | Procedural triangle-mesh generator for parallax clouds and mountains with infinite horizontal tiling. |
| **`Shader.cs` & `Utils.cs`** | GLSL shader compiler/uniform binder and shared VAO/VBO/EBO unit-cube renderer. |

---

### Controls

* **`Space`:** Jump
* **`Enter`:** Restart after Game Over
* **`Esc`:** Exit game

---

### How to Build & Run

**Prerequisites:**
* **.NET 8.0 SDK** or higher

**Running via Terminal:**
~~~bash
# Clone the repository
git clone https://github.com/gaiakaa/dino-runner-opentk.git
cd dino-runner-opentk/CG

# Restore packages and run
dotnet run
~~~

---

<div align="center">
  <sub>Part of <a href="https://github.com/gaiakaa"><strong>gaiakaa</strong></a>'s Game Dev & Graphics portfolio</sub>
</div>
