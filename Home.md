# 📱 BkHelper - Mobile App Development Project

Welcome to the **BkHelper – Mobile App Project documentation**!
Below are the main content sections of the Wiki.

---

## 📑 Table of Contents
1. [🧭 Project Overview](#-1-project-overview)
2. [📊 Market Research](#-2-market-research)
3. [🧱 Business Model Canvas](#-3-business-model-canvas)
4. [🚀 MVP Features](#-4-mvp-features)
5. [🔄 User Flows](#-5-user-flows)

---

## 🧭 1. Project Overview
| | |
|--|--|
| **Project Name** | ***BkHelper*** |
| **Slogan** | ***BkHelper – The Guardian of Every HCMUTer’s Journey.*** |
| **Purpose and goals** | ***BkHelper is a smart application designed specifically for students of Ho Chi Minh City University of Technology. The application helps optimize the learning experience and manage academic information in an effective, intuitive and modern way.*** |[text](url)
---

## 📊 2. Market Research
**Objective:** Analyze similar products and identify market opportunities for the team's application.

| Application | Main functions | Strengths | Limitations / Opportunities for improvement |
|-----------|----------------|------------|-----------------------------|
| Moodle | LMS: courses, exercises, quizzes, forums, plugin extensions | Open source, many plugins, strong learning management | Complex installation, unfriendly interface |
| BK-StudyHub | Timetable management, score prediction, progress tracking and review | Easy to use, quick access, optimized for BK students | Few advanced features, unclear support for testing & evaluation |
| Google Maps | Navigation, location search, satellite maps, location information | Detailed maps, good navigation, continuous updates | Network required, errors in remote areas, privacy concerns |
| Google Calendar | Create & share events, reminders, Gmail/Meet integration | Fast sync, easy to use, effective reminders | Minimally customizable interface, no complex task management |
| Notion | Notes, database, project management, multi-content integration | Flexible, combines notes & tasks, easy to share | Needs time to get used to, reminders and calendar are limited |

> 💬 *Comments:* From the table above, the team identified a market gap in simple, lightweight, easy-to-access learning applications, but still supports documents, review and assessment. Large platforms like Moodle are too heavy, while StudyHubBKU lacks advanced features — this is an opportunity to develop an optimal learning solution for students.

---

## 🧱 3. Business Model Canvas

![Business Canvas](https://github.com/ThinhNguyen7204/Share_Images/blob/master/DACN_Images/Business_canvas.png)

---

## 🚀 4. MVP Features

### 📑 **Minimum Viable Product (MVP)** features
**Target:** Identify the core features needed for the first version (Minimum Viable Product – MVP).

<p align="center">
  <img src="https://github.com/ThinhNguyen7204/Share_Images/blob/master/DACN_Images/MVP_Features.png" width="700"/>
</p>

### 🎯 Impact–Effort Matrix
<p align="center">
  <img src="https://github.com/ThinhNguyen7204/Share_Images/blob/master/DACN_Images/ImpactEffort%20Matrix.png" width="700"/>
</p>

**📝 Description:**
Impact–Effort Matrix helps the team determine the **impact** and **effort** of each feature, thereby deciding which part to prioritize for the MVP.

| Quadrant | Meaning | Project Example | Action |
|-----------|----------|------------------|------------|
| **Must Have (High Impact – Low Effort)** | Features that provide great value to users but are easy to develop. These are the **highest priority** for an MVP. | Login, Course Schedule Information, Push Notification | ✅ Develop right in the early stage (MVP). |
| **Should Have (High Impact – High Effort)** | An important feature, but one that takes more time or effort to perfect. | Personal Calendar, Campus Map Navigation, Course Tasks Management, Class Chatroom | 🔄 Planning for the expansion phase (Beta). |
| **Could Have (Low Impact – Low Effort)** | Can be added for added experience, but not necessary for MVP. | Shared Course Forum, Course Session Notion | 💭 Consider further after completing the main function. |
| **Delegate (Low Impact – High Effort)** | The feature does not provide much value for the effort. | Notation, Map Path Finding | 🚫 Temporarily remove from project scope or assign to R&D phase. |

> 💡 *Insight:* Categorization helps the team focus development resources on features with **High Impact – Low Effort**, ensuring a quick, efficient MVP launch that is of real value to students.

---

## 🔄 5. User Flows

**Describe how users interact with key features in the BkHelper app.**
Here are the two most important user flows in the MVP: *Campus Map Flow* and *Course Schedule Flow*.

---

### 🗺️ 5.1 Campus Map Flow

<p align="center">
  <img src="https://github.com/ThinhNguyen7204/Share_Images/blob/master/DACN_Images/Campus%20map%20Flow.drawio.png" alt="Campus Map Flow" width="700"/>
</p>

**📘 Description:**  
This flow describes how a student uses the **Campus AR Map** feature to find their way to class.
1. The student opens the app → selects **Campus Map**.
2. The system accesses the user’s current location.
3. The student enters the building name or class code.
4. The app displays the **3D/AR map** and directions.
5. When approaching the destination, the system sends a notification “You have arrived!”.

> 🎯 *Value:* Help new students quickly find their classrooms, reduce search time and improve the campus experience. Especially the campus at Campus 1 at 268 Ly Thuong Kiet, District 10, Ho Chi Minh City (14.8ha wide)

---

### 📅 5.2 Course Schedule Flow

<p align="center">
  <img src="https://github.com/ThinhNguyen7204/Share_Images/blob/master/DACN_Images/Course%20Schedule%20Flow.drawio.png" alt="Course Schedule Flow" width="700"/>
</p>

**📘 Description:**  
This flow shows the process of students interacting with the **Personal Timetable** feature.
1. User logs into the application.
2. The application synchronizes class schedule data from **MyBK / Google Calendar**.
3. Class schedule is displayed as a **visual table or timeline**.
4. Students can filter by day, week or section.
5. When there is a change from the system (classroom, lecturer, time), the application sends a push notification.

> 🎯 *Value:* Helps students track their schedules in real time, avoid missing classes, and easily manage their personal schedules.

---

[⬆️ Back to top](#-table-of-contents)


