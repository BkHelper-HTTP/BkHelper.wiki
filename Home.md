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
| **Slogan** | ***BkHelper – Ứng dụng hỗ trợ sinh viên Bách Khoa trong việc quản lý thời khóa biểu, phòng học và thông báo quan trọng theo thời gian thực.*** |
| **Purpose and goals** | ***BkHelper is a smart application designed specifically for students of Ho Chi Minh City University of Technology. The application helps optimize the learning experience and manage academic information in an effective, intuitive and modern way.*** |[text](url)
---

## 📊 2. Market Research
**Mục tiêu:** Phân tích các sản phẩm tương tự và xác định cơ hội thị trường cho ứng dụng của nhóm.

| Ứng dụng | Chức năng chính | Điểm mạnh | Hạn chế / Cơ hội cải thiện |
|-----------|----------------|------------|-----------------------------|
| App 1 | ... | ... | ... |
| App 2 | ... | ... | ... |
| App 3 | ... | ... | ... |
| App 4 | ... | ... | ... |
| App 5 | ... | ... | ... |

> 💬 *Nhận xét:* Từ bảng trên, nhóm xác định được khoảng trống thị trường nằm ở…  
> (viết ngắn gọn 2–3 câu tóm tắt insight chính).

---

## 🧱 3. Business Model Canvas

![Business Canvas](https://github.com/ThinhNguyen7204/Share_Images/blob/master/1.%20DACN_Images/Business_canvas.png)

---

## 🚀 4. MVP Features

### 📑 **Minimum Viable Product (MVP)** features
**Target:** Identify the core features needed for the first version (Minimum Viable Product – MVP).

<p align="center">
  <img src="https://github.com/ThinhNguyen7204/Share_Images/blob/master/1.%20DACN_Images/MVP%20Features.png" width="700"/>
</p>

### 🎯 Impact–Effort Matrix
<p align="center">
  <img src="https://github.com/ThinhNguyen7204/Share_Images/blob/master/1.%20DACN_Images/ImpactEffort%20Matrix.png" width="700"/>
</p>

**📝 Description:**
Impact–Effort Matrix helps the team determine the **impact** and **effort** of each feature, thereby deciding which part to prioritize for the MVP.

| Quadrant | Meaning | Project Example | Action |
|-----------|----------|------------------|------------|
| **Must Have (High Impact – Low Effort)** | Những tính năng mang lại giá trị lớn cho người dùng nhưng dễ phát triển. Đây là **ưu tiên cao nhất** cho phiên bản MVP. | Login, Course Schedule Information, Push Notification | ✅ Phát triển ngay trong giai đoạn đầu (MVP). |
| **Should Have (High Impact – High Effort)** | Tính năng quan trọng, nhưng cần nhiều thời gian hoặc công sức hơn để hoàn thiện. | Personal Calendar, Campus Map Navigation, Course Tasks Management, Class Chatroom | 🔄 Lên kế hoạch cho giai đoạn mở rộng (Beta). |
| **Could Have (Low Impact – Low Effort)** | Có thể thêm vào để tăng trải nghiệm, nhưng không cần thiết cho MVP. | Shared Course Forum, Course Session Notion | 💭 Cân nhắc thêm sau khi hoàn thiện chức năng chính. |
| **Delegate (Low Impact – High Effort)** | Tính năng không mang lại giá trị lớn so với công sức bỏ ra. | Notation, Map Path Finding | 🚫 Tạm thời loại bỏ khỏi phạm vi dự án hoặc giao cho giai đoạn R&D. |

> 💡 *Insight:* Categorization helps the team focus development resources on features with **High Impact – Low Effort**, ensuring a quick, efficient MVP launch that is of real value to students.

---

## 🔄 5. User Flows

**Mô tả cách người dùng tương tác với các tính năng chính trong ứng dụng BkHelper.**  
Dưới đây là hai luồng người dùng quan trọng nhất trong MVP: *Campus Map* và *Course Schedule*.

---

### 🗺️ 5.1 Campus Map Flow

<p align="center">
  <img src="https://github.com/ThinhNguyen7204/Share_Images/blob/master/1.%20DACN_Images/Campus%20map%20Flow.drawio.png" alt="Campus Map Flow" width="700"/>
</p>

**📘 Mô tả:**  
Luồng này mô tả cách sinh viên sử dụng tính năng **Bản đồ AR trong khuôn viên** để tìm đường đến lớp học.  
1. Sinh viên mở ứng dụng → chọn **Campus Map**.  
2. Hệ thống truy cập vị trí hiện tại của người dùng.  
3. Sinh viên nhập tên tòa nhà hoặc mã lớp.  
4. Ứng dụng hiển thị **bản đồ 3D/AR** và chỉ dẫn di chuyển.  
5. Khi đến gần điểm đích, hệ thống gửi thông báo “Bạn đã đến nơi!”.  

> 🎯 *Giá trị:* Giúp sinh viên mới nhanh chóng tìm đến phòng học, giảm thời gian tìm kiếm và cải thiện trải nghiệm trong khuôn viên trường.

---

### 📅 5.2 Course Schedule Flow

<p align="center">
  <img src="https://github.com/ThinhNguyen7204/Share_Images/blob/master/1.%20DACN_Images/Course%20Schedule%20Flow.drawio.png" alt="Course Schedule Flow" width="700"/>
</p>

**📘 Mô tả:**  
Luồng này thể hiện quá trình sinh viên tương tác với tính năng **Thời khóa biểu thông minh**.  
1. Người dùng đăng nhập vào ứng dụng.  
2. Ứng dụng đồng bộ dữ liệu lịch học từ **MyBK / Google Calendar**.  
3. Lịch học hiển thị dưới dạng **bảng hoặc timeline trực quan**.  
4. Sinh viên có thể lọc theo ngày, tuần hoặc học phần.  
5. Khi có thay đổi từ hệ thống (phòng học, giảng viên, thời gian), ứng dụng gửi thông báo đẩy (push notification).  

> 🎯 *Giá trị:* Giúp sinh viên theo dõi thời khóa biểu theo thời gian thực, tránh bỏ lỡ buổi học và dễ dàng quản lý lịch cá nhân.

---

[⬆️ Back to top](#-table-of-contents)


