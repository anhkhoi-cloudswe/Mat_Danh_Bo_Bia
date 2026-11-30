<!-- 
README Language Switcher
This file contains both English and Vietnamese versions with language toggle functionality.
 -->

<style>
  .language-switcher {
    display: flex;
    gap: 8px;
    margin-bottom: 16px;
  }
  .lang-btn {
    padding: 6px 12px;
    border: 1px solid #30363d;
    border-radius: 6px;
    background: #0d1117;
    color: #c9d1d9;
    cursor: pointer;
    font-size: 14px;
  }
  .lang-btn.active {
    background: #1f6feb;
    border-color: #1f6feb;
    color: #ffffff;
  }
  .lang-btn:hover:not(.active) {
    background: #21262d;
  }
  .lang-content {
    display: none;
  }
  .lang-content.active {
    display: block;
  }
  @media (max-width: 600px) {
    .language-switcher {
      flex-wrap: wrap;
    }
  }
</style>

<div class="language-switcher">
  <button class="lang-btn active" onclick="switchLanguage('en')">English</button>
  <button class="lang-btn" onclick="switchLanguage('vi')">Tiếng Việt</button>
</div>

<div id="en-content" class="lang-content active">

# 🕵️‍♂️ Mật Danh Bò Bía (3D Game)

**Mật Danh Bò Bía** is a unique 3D detective role-playing game developed on the **Unity Editor 6000.4.6f1** platform. The game is set in a characteristic Vietnamese working-class neighborhood, where players take on the role of a street vendor selling "Bò bía" (spring rolls) to investigate cases, gather hidden clues, and solve complex mysteries.

<img width="1672" height="941" alt="Bo_Bia_Agent_Thumbnail" src="https://github.com/user-attachments/assets/464d6ce5-a5eb-4e05-921a-06f5762a5158" />
---

</div>

<div id="vi-content" class="lang-content">

# 🕵️‍♂️ Mật Danh Bò Bía (Game 3D)

**Mật Danh Bò Bía** là một dự án game nhập vai trinh thám 3D độc đáo được phát triển trên nền tảng **Unity Editor 6000.4.6f1**. Game lấy bối cảnh một khu phố lao động đặc trưng của Việt Nam, nơi người chơi sẽ hóa thân thành anh bán Bò bía lề đường để thực hiện các nhiệm vụ điều tra, thu thập manh mối ngầm và phá giải các vụ án phức tạp.

<img width="1672" height="941" alt="Bo_Bia_Agent_Thumbnail" src="https://github.com/user-attachments/assets/464d6ce5-a5eb-4e05-921a-06f5762a5158" />
---

</div>

<div id="en-content2" class="lang-content active">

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

</div>

<div id="vi-content2" class="lang-content">

## 🌟 Tính Năng Nổi Bật

### 📅 Hệ Thống Cốt Truyện và Nhiệm Vụ Theo Tuyến Thời Gian
Dự án được thiết kế xoay quanh các giai đoạn cốt truyện chi tiết (Phase 1 & Phase 2), dẫn dắt người chơi qua chuỗi hoạt động ngày đêm chân thực:
*   **Giai Đoạn 1 (Phase 1 - Anh Bò Bía):** Bắt đầu hành trình điều tra đối tượng tình nghi (Huy Sẹo). Người chơi sẽ chứng kiến hoạt cảnh đối tượng bỏ chạy, làm rơi hột quẹt, phi tang vật chứng vào bãi rác và tiến hành nhiệm vụ tìm kiếm manh mối ngầm.
*   **Giai Đoạn 2 (Phase 2 - Mật Phục):** Đóng vai người bán Bò bía vào buổi sáng để tiếp cận các khách hàng quen thuộc trong khu phố (Bà Nga, anh Shipper, Mê Liu), thu thập lời thoại tình nghi trước khi tiến hành mật phục, theo dõi căn biệt thự khả nghi vào ban đêm.

### 🎭 Điện Ảnh Hóa và Cắt Cảnh (Cutscenes & Cinematic)
*   Sử dụng camera điện ảnh để chuyển đổi góc nhìn mượt mà giữa góc nhìn thứ ba điều khiển nhân vật và góc nhìn tự động của hoạt cảnh.
*   Hệ thống hội thoại bóng nói (**Dialogue Bubbles**) và giao diện trò chuyện chi tiết giúp bộc lộ nội tâm nhân vật và diễn biến câu chuyện.

### 🔍 Cơ Chế Trinh Thám & Quản Lý Manh Mối
*   **Evidence HUD / Clue Notification:** Thông báo thời gian thực và quản lý các manh mối đã thu thập được để phục vụ mục đích phá án.
*   **Bán hàng tương tác:** Mini-game làm và bán Bò bía đóng vai trò là vỏ bọc hoàn hảo để tiếp cận nhân chứng và thu thập tin tình báo.

---

</div>

<div id="en-content3" class="lang-content active">

## 🛠️ Technologies Used

*   **Engine:** Unity 6000.4.6f1
*   **Language:** C# (State Machine, Coroutines, NavMesh Navigation, New Input System)
*   **Large asset management:** Git LFS integrated for storing heavy 3D models (.fbx) and high-quality textures.

---

</div>

<div id="vi-content3" class="lang-content">

## 🛠️ Công Nghệ Sử Dụng

*   **Engine:** Unity 6000.4.6f1
*   **Ngôn ngữ:** C# (State Machine, Coroutines, NavMesh Navigation, New Input System)
*   **Quản lý tài nguyên lớn:** Git LFS được tích hợp để lưu trữ các model 3D nặng (.fbx) và texture chất lượng cao.

---

</div>

<div id="en-content4" class="lang-content active">

## 📂 Source Code Structure (Scripts)

Below is the diagram of the core control source code section (contained in the `Assets/Scripts/` folder):

*   📂 **Managers**: Contains classes managing main event flows, game time, and mission status (`StoryPhase1Manager.cs`, `StoryPhase2Manager.cs`, `GameTimeManager.cs`, `CustomerManager.cs`, `CaseManager.cs`).
*   📂 **UI**: Controls the entire user interface, dialogue subtitles, cutscenes, and clue systems (`DialogueScreenUI.cs`, `EvidenceHUD.cs`, `ClueNotificationManager.cs`, `FinalCutsceneController.cs`).
*   📂 **Controllers**: Controls character movement, behavior, and camera.
*   📂 **Audio** & **Animation**: Synchronizes background audio and complex NPC/Player animations.

---

</div>

<div id="vi-content4" class="lang-content">

## 📂 Cấu Trúc Mã Nguồn (Scripts)

Dưới đây là sơ đồ cấu trúc của phần mã nguồn điều khiển cốt lõi (chứa trong thư mục `Assets/Scripts/`):

*   📂 **Managers**: Chứa các lớp quản lý luồng sự kiện chính, thời gian trong game và trạng thái nhiệm vụ (`StoryPhase1Manager.cs`, `StoryPhase2Manager.cs`, `GameTimeManager.cs`, `CustomerManager.cs`, `CaseManager.cs`).
*   📂 **UI**: Điều khiển toàn bộ giao diện người dùng, phụ đề hội thoại, cắt cảnh và hệ thống manh mối (`DialogueScreenUI.cs`, `EvidenceHUD.cs`, `ClueNotificationManager.cs`, `FinalCutsceneController.cs`).
*   📂 **Controllers**: Điều khiển di chuyển, hành vi nhân vật và camera.
*   📂 **Audio** & **Animation**: Đồng bộ âm thanh nền và các chuyển động phức tạp của NPC/Người chơi.

---

</div>

<div id="en-content5" class="lang-content active">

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

</div>

<div id="vi-content5" class="lang-content">

## 👥 Đóng Góp Dự Án (Contributors)

* **Anh Khôi (`anhkhoi-cloudswe`) — Project Manager & Main Lead**
    * **Quản lý & Thiết kế:** Điều phối tiến độ, biên kịch kịch bản cốt truyện, dàn dựng các phân cảnh Virtual Camera/Timeline (Cutscenes).
    * **Lập trình:** Phát triển và tối ưu giao diện điều khiển chính (Main Menu).
    * **Mỹ thuật & Môi trường:** Trực tiếp đóng góp phát triển mô hình nhân vật 3D, tinh chỉnh kỹ thuật và bố trí không gian bản đồ (Level Design).
* **Gia Bảo (`hackerviet-dev`) — Lead Gameplay Programmer**
    * **Lập trình:** Xây dựng logic vận hành, xử lý cơ chế tương tác và hệ thống điều khiển chính của trò chơi (Main Gameplay).
* **Bách Khoa (`BachKhoaHL`) — Environment & 3D Artist**
    * **Mỹ thuật:** Khởi tạo kiến trúc khu nhà bản đồ, sắp đặt asset bối cảnh và hoàn thiện môi trường xung quanh (Background).

> [!NOTE]
> Để bảo vệ quyền sở hữu trí tuệ về mặt mỹ thuật và thiết kế màn chơi độc quyền, kho lưu trữ public này **chỉ chia sẻ phần mã nguồn lập trình cốt lõi và tài liệu hướng dẫn**. Các tài nguyên hình ảnh 3D, mô hình nhân vật (Models), các Prefab đã được cấu dựng sẵn, hiệu ứng Shader và âm thanh gốc (Soundtrack) đã được lược bỏ khỏi nhánh này.

<script>
  function switchLanguage(lang) {
    // Update button styles
    const buttons = document.querySelectorAll('.lang-btn');
    buttons.forEach(btn => {
      if (btn.textContent.toLowerCase().includes(lang === 'en' ? 'english' : 'tiếng việt')) {
        btn.classList.add('active');
      } else {
        btn.classList.remove('active');
      }
    });

    // Show/Hide content sections
    const sections = document.querySelectorAll('[id$="-content"], [id$="-content2"], [id$="-content3"], [id$="-content4"], [id$="-content5"]');
    sections.forEach(section => {
      if (section.id.startsWith(lang)) {
        section.classList.add('active');
      } else {
        section.classList.remove('active');
      }
    });

    // Save preference to localStorage
    localStorage.setItem('readmeLang', lang);
  }

  // Check user preference on page load
  document.addEventListener('DOMContentLoaded', function() {
    const savedLang = localStorage.getItem('readmeLang');
    if (savedLang === 'vi') {
      switchLanguage('vi');
    }
    // English is default, so no action needed if no preference saved
  });
</script>

</div>
