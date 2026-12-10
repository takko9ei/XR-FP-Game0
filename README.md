## Ask ZRead

A Zread document has been constructed.
You can ask ZRead about this project, by clicking [![zread](https://img.shields.io/badge/Ask_Zread-_.svg?style=for-the-badge&color=00b0aa&labelColor=000000&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB3aWR0aD0iMTYiIGhlaWdodD0iMTYiIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0ibm9uZSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KPHBhdGggZD0iTTQuOTYxNTYgMS42MDAxSDIuMjQxNTZDMS44ODgxIDEuNjAwMSAxLjYwMTU2IDEuODg2NjQgMS42MDE1NiAyLjI0MDFWNC45NjAxQzEuNjAxNTYgNS4zMTM1NiAxLjg4ODEgNS42MDAxIDIuMjQxNTYgNS42MDAxSDQuOTYxNTZDNS4zMTUwMiA1LjYwMDEgNS42MDE1NiA1LjMxMzU2IDUuNjAxNTYgNC45NjAxVjIuMjQwMUM1LjYwMTU2IDEuODg2NjQgNS4zMTUwMiAxLjYwMDEgNC45NjE1NiAxLjYwMDFaIiBmaWxsPSIjZmZmIi8%2BCjxwYXRoIGQ9Ik00Ljk2MTU2IDEwLjM5OTlIMi4yNDE1NkMxLjg4ODEgMTAuMzk5OSAxLjYwMTU2IDEwLjY4NjQgMS42MDE1NiAxMS4wMzk5VjEzLjc1OTlDMS42MDE1NiAxNC4xMTM0IDEuODg4MSAxNC4zOTk5IDIuMjQxNTYgMTQuMzk5OUg0Ljk2MTU2QzUuMzE1MDIgMTQuMzk5OSA1LjYwMTU2IDE0LjExMzQgNS42MDE1NiAxMy43NTk5VjExLjAzOTlDNS42MDE1NiAxMC42ODY0IDUuMzE1MDIgMTAuMzk5OSA0Ljk2MTU2IDEwLjM5OTlaIiBmaWxsPSIjZmZmIi8%2BCjxwYXRoIGQ9Ik0xMy43NTg0IDEuNjAwMUgxMS4wMzg0QzEwLjY4NSAxLjYwMDEgMTAuMzk4NCAxLjg4NjY0IDEwLjM5ODQgMi4yNDAxVjQuOTYwMUMxMC4zOTg0IDUuMzEzNTYgMTAuNjg1IDUuNjAwMSAxMS4wMzg0IDUuNjAwMUgxMy43NTg0QzE0LjExMTkgNS42MDAxIDE0LjM5ODQgNS4zMTM1NiAxNC4zOTg0IDQuOTYwMVYyLjI0MDFDMTQuMzk4NCAxLjg4NjY0IDE0LjExMTkgMS42MDAxIDEzLjc1ODQgMS42MDAxWiIgZmlsbD0iI2ZmZiIvPgo8cGF0aCBkPSJNNCAxMkwxMiA0TDQgMTJaIiBmaWxsPSIjZmZmIi8%2BCjxwYXRoIGQ9Ik00IDEyTDEyIDQiIHN0cm9rZT0iI2ZmZiIgc3Ryb2tlLXdpZHRoPSIxLjUiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPgo8L3N2Zz4K&logoColor=ffffff)](https://zread.ai/takko9ei/XR-FP-Game0)

## Project Status

* **Completion Date:** June 2024
* **Upload Date:** October 2025

## Project Summary: Multiplayer XR Combat Game

This project is a fully-developed **Multiplayer Mixed Reality (MR) game** built for an XR (Extended Reality) platform, during time in university.
Development prioritized core functionality over architectural optimization, due to the compressed timeline.

### Key Highlights & Developer Contribution

* Solo End-to-End Delivery: The entire project, from initial concept to final documentation, was completed independently.
* Intense Development Cycle: Delivered a complete, functional game in a **highly constrained one-month (1-month) timeframe**.
* Full-Stack Game Development: Personally handled all core development disciplines:
* Art/Modeling
* Rendering/Shading implementation
* Programming/Gameplay Logic
* Testing & Quality Assurance
* Technical Documentation

### Critical Challenges Overcome:

* Successfully integrated Multiplayer Functionality within the XR environment, a technically complex task.
* Achieved a Stylized Rendering Aesthetic to enhance visual appeal and thematic consistency.


## Game Description

This is a cooperative **Multiplayer Mixed Reality (MR) game** designed for virtual and physical collaboration.

Players step into an immersive experience within their own physical space, where they must work together to survive against waves of enemies.

## Key Features

* **Multiplayer Co-op:** Designed for simultaneous play, requiring teamwork to succeed.
* **Device Compatibility:** Fully compatible with **Meta Quest 3** and **Meta Quest Pro**.
* **Boundary System:** Players can define their activity zone within the room. Enemies, weapons, and essential items will automatically spawn within this defined boundary.
* **Dynamic Spawning:** Automatic spawning of enemies, weapons, and items keeps the gameplay challenging and unpredictable.
* **Styleized Shader:** Implemented custom "Phisical based cartoon shader", with manga shadow effect stuffs.

## Technical Breakdown

| Component | Technology / Source | Notes |
| :--- | :--- | :--- |
| **Networking** | **Mirror** | Used for reliable multiplayer synchronization. |
| **Enemy Models** | **SketchFab** | Selected models were sourced from the SketchFab platform. |
| **Animations** | **Mixamo** | Animation data was utilized from the Mixamo library. |
| **Custom Development** | **Self-Developed** | Core **modeling (excluding specified assets)**, **shader creation**, and **scripting/code** were completed by myself. |

## 2026-12-10 瘦身

移除了 Photon PUN、Mirror、TextMesh Pro 和 ParrelSync 插件目录、`TutorialInfo` 模板资源，以及 Unity 生成的工程文件。关键代码归档于 `takko9ei/code-archive` 的 `xr/mr-coop-survival`。[归档 PR #4](https://github.com/takko9ei/code-archive/pull/4)

恢复运行时，重新导入 PUN 2.45/2.46 系列（含脚本引用的 PUN Basics 和 Cockpit 示例）及 Mirror。UPM 会按 `Packages/manifest.json` 自动恢复 TextMesh Pro 3.0.6。需要原项目的定制 HUD 和字体时，从归档恢复。将本仓历史提交 `a3352e7` 中 `Assets/Photon/PhotonUnityNetworking/Resources/PhotonServerSettings.asset` 的 `AppIdRealtime` 取回并填入重新导入的 `PhotonServerSettings`。

重新导入网络插件前，`Assets/Scripts/` 中直接引用 Photon 或 Mirror 命名空间的 14 个脚本会出现预期的编译错误。`Launcher.cs` 和 `multi_gamemanager.cs` 含 Photon 教程改编，因许可未核实而留在本仓，未收入归档。
