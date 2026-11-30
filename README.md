<p align="center">
  <a href="README_VI.md">
    <img src="https://img.shields.io/badge/Tiếng_Việt-0078D7?style=flat-square&logo=googletranslate&logoColor=white" alt="Tiếng Việt">
  </a>
  <a href="README.md">
    <img src="https://img.shields.io/badge/English-25D366?style=flat-square&logo=whatsapp&logoColor=white" alt="English">
  </a>
</p>

# 🕵️‍♂️ Mật Danh Bò Bía (3D Game)

**Mật Danh Bò Bía** is a unique 3D detective role-playing game developed on the **Unity Editor 6000.4.6f1** platform. The game is set in a characteristic Vietnamese working-class neighborhood, where players take on the role of a street vendor selling "Bò bía" (spring rolls) to investigate cases, gather hidden clues, and solve complex mysteries.

<img width="1672" height="941" alt="Bo_Bia_Agent_Thumbnail" src="https://github.com/user-attachments/assets/464d6ce5-a5eb-4e05-921a-06f5762a5158" />

---

## 🌟 Features

### 📅 Storyline & Mission Timeline System
The project is designed around detailed story phases (Phase 1 & Phase 2), guiding players through a realistic day-night activity chain:
*   **Phase 1 (Mr. Bò Bía):** Begin investigating the suspect (Huy Sẹo). Players witness the suspect fleeing, dropping a lighter, disposing of evidence in a trash dump, and then conducting the mission to search for hidden clues.
*   **Phase 2 (Undercover):** Play as a Bò bía seller in the morning to approach regular customers in the neighborhood (Ms. Nga, the delivery driver, Mê Liu), collect suspicious dialogues before conducting undercover operations and following the suspicious villa at night.

### 🎭 Cinematic & Cutscenes
*   Use cinematic camera to smoothly transition between third-person character control view and automatic view for scenes.
*   Thought bubble dialogue system (**Dialogue Bubbles**) and detailed chat interface to reveal character inner thoughts and story developments.

### 🔍 Detective Mechanic & Clue Management
*   **Evidence HUD / Clue Notification:** Real-time notifications and management of collected clues for solving cases.
*   **Interactive selling:** The Bò bía making and selling mini-game serves as the perfect cover to approach witnesses and collect intelligence.

---

## 🛠️ Technologies Used

*   **Engine:** Unity 6000.4.6f1
*   **Language:** C# (State Machine, Coroutines, NavMesh Navigation, New Input System)
*   **Large asset management:** Git LFS integrated for storing heavy 3D models (.fbx) and high-quality textures.

---

## 📂 Source Code Structure (Scripts)

Below is the diagram of the core control source code section (contained in the `Assets/Scripts/` folder):

*   📂 **Managers**: Contains classes managing main event flows, game time, and mission status (`StoryPhase1Manager.cs`, `StoryPhase2Manager.cs`, `GameTimeManager.cs`, `CustomerManager.cs`, `CaseManager.cs`).
*   📂 **UI**: Controls the entire user interface, dialogue subtitles, cutscenes, and clue systems (`DialogueScreenUI.cs`, `EvidenceHUD.cs`, `ClueNotificationManager.cs`, `FinalCutsceneController.cs`).
*   📂 **Controllers**: Controls character movement, behavior, and camera.
*   📂 **Audio** & **Animation**: Synchronizes background audio and complex NPC/Player animations.

---

## 👥 Project Contributors

* **Anh Khôi (`anhkhoi-cloudswe`) — Project Manager & Main Lead**
    * **Management & Design:** Coordinate schedule, write story script, direct Virtual Camera/Timeline scenes (Cutscenes).
    * **Programming:** Develop and optimize main control interface (Main Menu).
    * **Art & Environment:** Directly contribute to 3D character model development, technical refinement, and map layout (Level Design).
* **Gia Bảo (`hackerviet-dev`) — Lead Gameplay Programmer**
    * **Programming:** Build operational logic, handle interaction mechanisms, and the main game control system (Main Gameplay).
* **Bách Khoa (`BachKhoaHL`) — Environment & 3D Artist**
    * **Art:** Initialize building architecture for map area, set scene assets, and complete surrounding environment (Background).

> [!NOTE]
> To protect intellectual property regarding unique artistic and level design rights, this public repository **only shares the core programming source code and guiding documentation**. 3D image assets, character models (Models), pre-structured Prefabs, Shader effects, and original soundtracks (Soundtrack) have been omitted from this branch.