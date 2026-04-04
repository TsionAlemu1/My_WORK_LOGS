**April 1, 2026 – Work Log**

Today marks the first day of the second quarter of the year (Wednesday). I am currently working on **Sprint 1 (ATL) of the ERP system**, focusing on the **ATS (Applicant Tracking System)** module.

### 🔹 Task Focus

My responsibility for this sprint is implementing:

- Search
- Filter
- Sort
- Export functionality
  for **Job Positions** in the ATS backend.

---

### 🔹 Progress Today

- Continued studying system optimization concepts (inspired by SEO-related performance thinking) and started applying them to backend query efficiency.
- Began implementing the **ATS Position Search, Filter, Sort, and Export logic**.
- Designed the backend structure and API approach for handling these features.
- Worked on improving UI structure to support filters and future integration.

---

### 🔹 Key Implementation Plan

#### 1. Schema Changes (Position Entity)

- Replace `IsOpen` boolean with `Status` string:

  - Values: `Active`, `Closed`, `Filled`, `On Hold`

- Add new fields:

  - `ClientName`
  - `ProjectName`
  - `Priority` (High, Medium, Low)
  - `TargetStartDate`

#### 2. Database Handling

- Plan to use **raw SQL migration inside `Program.cs`** to:

  - Add new columns
  - Migrate `IsOpen` → `Status`

- Pending confirmation on this approach

---

#### 3. API Improvements

- Introduce **DTOs (Data Transfer Objects)** instead of returning raw entities
- Create:

  - `PositionSummaryDto` (includes ApplicantCount)
  - `PaginatedList<T>` for structured responses

---

#### 4. Search, Filter, Sort Logic

- Search by:

  - Title, ClientName, ProjectName (partial match)

- Filter by:

  - Status (multi-select)

- Tech Stack filtering:

  - Multi-select matching

- Sort by:

  - Priority
  - Created Date
  - Target Start Date
  - Support ascending/descending

---

#### 5. Export Feature

- Implement endpoint:

  - `GET /api/ats/positions/export`

- Generate CSV using `StringBuilder`
- Include fields like:

  - Title, Client, Project, Status, Priority, Applicant Count

---

### 🔹 Technical Considerations / Questions

- Whether to use **Enums vs Strings** for `Status` and `Priority`
- How to properly sort `Priority` (custom order vs alphabetical)
- CSV format requirements (standard vs customized)

---

### 🔹 Verification Plan

- Build backend using `dotnet build`
- Test endpoints using sample API requests
- Validate:

  - Search accuracy
  - Filter behavior
  - Sorting correctness
  - Applicant count calculation
  - CSV export functionality

---

### 🔹 UI Progress

- Improved UI structure for filters and layout
- Designed a dedicated container for position filtering (independent from global navigation search)
- Focused on aligning UI with system workflow and usability

---

### 🔹 Reflection

Today I focused on breaking down the feature into smaller components and asking the right technical questions before implementation. This helped me better understand both backend logic and UX considerations.

I will continue working on this feature tomorrow and proceed with further implementation and integration.

![UI Improvement Screenshot](image.png)

**April 2, 2026 – Work Log**

Today, I did not go to the office because I had a quiz, but I worked remotely from my dorm.

I focused on enhancing the Position Search, Filter, and Sort functionality, along with improving the UI.

- Implemented a search bar with a combo box on the left side to allow searching by different fields.
- Added a filter section on the right side of the page for better usability.
- Worked on the Tech Stack feature, enabling selection from predefined options with the ability to add and remove multiple items (chip-based UI).
- Improved the positions list view to support sorting based on user preferences.

Below is the updated UI:

![Position UI Update](image-1.png)

# 📅 Work Log – April 4, 2026

## 🧠 Overview

Yesterday, we discussed the system architecture for the ERP system we are developing. Initially, we considered adopting a **microservices architecture** for the entire system.

---

## 🔍 Research & Learning

Today, I explored how microservices architecture works.

Based on my understanding:

- Implementing full microservices would be **challenging for interns**
- Local development setup is **complex**
- Requires deeper knowledge of **distributed systems**

---

## 💡 Proposed Approach (Hybrid Architecture)

Instead of converting the entire ERP system, I am considering a **hybrid approach**:

- 🏢 **ERP System** → Monolithic Architecture
- 📦 **ATS Subsystem** → Microservices Architecture

### ✅ Why this approach?

- Easier to manage and develop
- Allows gradual learning of microservices
- Reduces system complexity
- More practical for our current skill level

---

## ⚠️ Challenges Identified

- Microservices are harder to manage locally
- Requires handling:
  - Service communication
  - Multiple services setup
  - Debugging across services

---

## 📚 Learning Resources

I studied the following materials to improve my understanding:

- 🎥 [Microservices Introduction](https://youtu.be/7IFJb-uLEaI)
- 🎥 [Microservices Explanation](https://youtu.be/rv4LlmLmVWk)
- 🎥 [System Design Concepts](https://youtu.be/s9Qh9fWeOAk)
- 📄 [Microservices Architecture Patterns](https://microservices.io/patterns/microservices.html)

---

## 🛠️ Practical Work

After reviewing the materials:

- I returned to the codebase
- Continued analyzing and understanding the system in more detail

---

## 🚀 Next Steps

- Deepen understanding of ATS module
- Identify possible services for microservice extraction
- Continue learning system design concepts
