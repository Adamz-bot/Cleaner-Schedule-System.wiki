# Project Background

## 1. Problem Statement and Justification
Maintaining a clean and organized campus at Universiti Malaysia Terengganu (UMT)—including lecture rooms, offices, corridors, and public areas—requires consistent scheduling and coordination based on specific days, times, and locations.

Managing cleaning activities through manual records, spreadsheets, or informal communication makes it difficult for cleaner supervisors to coordinate recurring weekly schedules, assign tasks, update changes, and monitor completed work. The lack of centralized schedule information also makes it inconvenient for lecturers to know when their teaching or work areas will be cleaned, while leaving them without a proper channel to request extra cleaning or provide feedback.

Therefore, the **Cleaner Schedule System** is proposed as a centralized web-based application to systematically organize recurring weekly cleaning schedules and additional cleaning requests.

### Key Justifications
* **Centralized Management:** Stores and organizes schedule, request, and report information in one platform.
* **Weekly Organization:** Establishes specific cleaning days and times for locations and assigned cleaners.
* **Clear Responsibilities:** Supports task assignment according to location, day, time, and cleaner.
* **Additional Service Requests:** Allows lecturers to request cleaning when needs arise outside the routine schedule.
* **Monitoring and Transparency:** Provides request status updates and cleaning reports for review.
* **Feedback and Improvement:** Enables lecturers to comment on reported cleaning work and share service feedback.

---

## 2. Proposed System Overview
The Cleaner Schedule System organizes cleaning activities by recurring days of the week, time, location, and assigned cleaning staff. It also supports a request-and-report feedback cycle where lecturers can submit extra cleaning requests (specifying location, optional requested date, and cleaning details) and track their status. Once completed, the cleaner supervisor submits a completion report, allowing lecturers to view the report and provide a rating or comment.

### Key Users
| User | Main Responsibilities |
| :--- | :--- |
| **Cleaner Supervisors** | Create and update recurring weekly cleaning schedules; assign cleaners; manage campus cleaning locations; review and update lecturer request statuses; monitor operations; submit cleaning reports. |
| **Lecturers** | View regular weekly cleaning schedules; submit additional cleaning requests; track their request status; view reports associated with their requests; provide ratings and comments. |

### Core System Modules
| Module | Description |
| :--- | :--- |
| **1. Cleaning Schedule Management** | Create, view, update, and delete recurring weekly schedules based on weekday, time, location, and assigned cleaner. |
| **2. Cleaner Task Assignment** | Assign cleaning responsibilities to cleaners for specific tasks, locations, days, and time periods, including additional request-based cleaning. |
| **3. Cleaning Location Management** | Maintain campus cleaning location records such as buildings, lecture rooms, offices, corridors, and other zones. |
| **4. Schedule Monitoring, Reports & Feedback** | Monitor schedule arrangements and potential conflicts; manage cleaning requests and statuses; submit completion reports; and allow lecturers to view reports, request additional cleaning, and provide reviews/comments. |