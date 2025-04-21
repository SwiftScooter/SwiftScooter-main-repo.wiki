# Meeting Minutes and Attendance

This document summarizes the key discussion points, outcomes, and attendance for the five meetings held during the project planning phase. Each session was attended by all core team members.

---

## Meeting 1

**Duration:** Approximately 2 hours and 30 minutes

**Attendees:**  
- NuoChen (Backend Development)  
- Wenhao Nie (Documentation & Coordination)  
- Chenxi Li (Android Application Development)  
- Linyan Ouyang (Testing & Support)  
- Fengyuntan (Web Frontend Development)  

**Key Discussion Points:**  
- **CW1 Requirements & Submission Timeline:** Detailed discussion on the specific requirements and milestone deadlines, including the sequence of deliverables.  
- **Project Backlog – Sheet 2, Item 18:** Clarified the content related to project backlog item 18, addressing functionality specifics.  
- **Scooter Rental Methods:** Explored different rental options such as on-demand versus reserved locking, including optimal locking durations and station-based rental considerations.  
- **User vs. Administrator Functionality:** Outlined the key functionalities for both customer (e.g., account management, real-time scooter tracking, rental, and payment) and administrator (e.g., user and device management, revenue monitoring) sides.

**Outcomes:**  
- Established the initial scope and timeline for key deliverables.  
- Identified and recorded primary concerns regarding rental method specifications.

---

## Meeting 2

**Duration:** Approximately 2 hours and 45 minutes

**Attendees:**  
- NuoChen  
- Wenhao Nie  
- Chenxi Li  
- Linyan Ouyang  
- Fengyuntan  

**Key Discussion Points:**  
- **Station Determination & Scheduling:** Discussed the concept of multiple rental stations versus a single station model.  
- **Booking & Pre-Reservation Strategies:** Debated whether to use a locking mechanism for reservations and the implications for booking intervals and cancellation policies.  
- **Operational Workflow:** Reviewed how different rental processes (e.g., same-site borrowing and returning) would impact both customer convenience and system operations.

**Outcomes:**  
- Confirmed the multi-station approach with a “where you borrow is where you return” policy.  
- Outlined preliminary pre-reservation policies including potential fees and cancellation charges.

---

## Meeting 3

**Duration:** Approximately 2 hours and 40 minutes

**Attendees:**  
- NuoChen  
- Wenhao Nie  
- Chenxi Li  
- Linyan Ouyang  
- Fengyuntan  

**Key Discussion Points:**  
- **Multi-Site Rental Logic:** Finalized the concept of multiple sites with site-specific borrowing and returning rules.  
- **Reservation Locking Mechanism:** Explored the pros and cons of a reservation locking system, discussing time slots and potential overlaps.  
- **Additional Functional Requirements:** Reviewed customer account management, feedback submission, and administrative oversight processes.  
- **Unregistered User Handling:** Addressed the process by which station staff can manually create orders for unregistered users.

**Outcomes:**  
- Agreed on a unified multi-site model.  
- Defined initial guidelines for reservation locking and its integration with the overall system.

---

## Meeting 4

**Duration:** Approximately 3 hours

**Attendees:**  
- NuoChen  
- Wenhao Nie  
- Chenxi Li  
- Linyan Ouyang  
- Fengyuntan  

**Key Discussion Points:**  
- **Database Architecture & Schema:** Reviewed and finalized the database design, including the necessary tables for user data, scooter management, rental orders, and payment records.  
- **User Payment Logic:** Detailed the payment process, emphasizing “pay-first” for both regular and guest users, and discussed policies regarding additional charges for extended usage.  
- **Data Integrity & Field Specifications:** Determined field types, constraints, and additional information such as deposit and identity verification details.

**Outcomes:**  
- Completed the database schema design with a clear outline of all required tables and relationships.  
- Established the payment flow and related business rules to support secure and efficient transactions.

---

## Meeting 5

**Duration:** Approximately 2 hours and 50 minutes

**Attendees:**  
- NuoChen  
- Wenhao Nie  
- Chenxi Li  
- Linyan Ouyang  
- Fengyuntan  

**Key Discussion Points:**  
- **API Design & Finalization:** Reviewed and confirmed all API endpoints, including naming conventions, request/response formats, and data type specifications.  
- **Database Field Revalidation:** Revisited the database design to ensure consistency between API requirements and data storage specifications.  
- **Comprehensive Integration Planning:** Ensured that all functionalities—from user account management to real-time scooter monitoring—were coherently integrated into both web and mobile prototypes.
- **Payment System Clarification:** Reconfirmed the “pay-first, use-after” logic for both standard and extended rental periods.

**Outcomes:**  
- Finalized API documentation with clearly defined endpoints and data structures.  
- Revalidated database fields to align with the comprehensive system requirements.  
- Solidified the integration approach for web and app platforms, setting the stage for development.

---

## Meeting 6

**Duration:** 2 hours and 35 minutes

**Attendees:**

- NuoChen

- Wenhao Nie

- Chenxi Li

- Linyan Ouyang

- Fengyuntan

**Key Discussion Points:**

- **Frontend-Backend Interface Standardization:** Finalized the communication protocols and data formats between frontend and backend systems, ensuring consistent data exchange and error handling.

- **Real-Time Scooter Tracking:** Discussed technical approaches for implementing live location tracking using GPS, WebSockets, and periodic updates.

- **User Notification System:** Planned the notification framework for key events such as reservation confirmation, rental expiry, and payment alerts via push and in-app messaging.

- **Testing Plan Drafting:** Outlined preliminary strategies for system testing, including unit, integration, and user acceptance testing (UAT).

**Outcomes:**

- Established standardized frontend-backend API interaction format.

- Chose GPS polling combined with WebSocket for real-time tracking.

- Confirmed the types and triggers for user notifications.

- Created a draft of the comprehensive testing plan and responsibilities.

---

## Meeting 7

**Duration:** 2 hours and 20 minutes

**Attendees:**

- NuoChen

- Wenhao Nie

- Chenxi Li

- Linyan Ouyang

- Fengyuntan

**Key Discussion Points:**

- **Security & Data Privacy:** Evaluated security measures such as HTTPS, token-based authentication, and data encryption, ensuring compliance with data protection standards.

- **System Monitoring & Logging:** Planned infrastructure for monitoring performance, error tracking, and maintaining audit logs for administrative oversight.

- **Deployment Strategy:** Discussed CI/CD pipeline setup, environment separation (dev, staging, production), and version control policies.

- **Post-Launch Support & Maintenance:** Assigned responsibilities for bug tracking, user feedback collection, and periodic system updates.

**Outcomes:**

- Finalized core security protocols and user data handling guidelines.

- Outlined logging and monitoring components to be integrated.

- Confirmed deployment strategy with clear CI/CD stages.

- Defined post-launch roles and support workflow for the team.

## Meeting 8

**Duration:** 2 hours and 40 minutes

**Attendees:**
- NuoChen
- Wenhao Nie
- Chenxi Li
- Linyan Ouyang
- Fengyuntan

**Key Discussion Points:**

- **Sprint 3 Progress Review:** Detailed assessment of current development status across all platforms.   Frontend team reported completion of Feedback.  vue and significant progress on Discounts.  vue and Pricing.  vue interfaces.   Backend team demonstrated completed API endpoints for both user and admin functionalities.

- **GPS Coordinate System Challenge:** Technical discussion regarding the coordinate offset issue between WGS-84 and GCJ-02 systems affecting map accuracy in mainland China.   Team evaluated multiple solutions including client-side versus server-side coordinate conversion.

- **Android Development Architecture:** Presentation and approval of the MVVM architecture implementation for the mobile application, including detailed component interactions and data flow diagrams.

- **Order Creation Time Synchronization:** Addressed the time discrepancy issue in order creation due to network delays.   Evaluated several potential solutions including server-side time calibration and client-server time synchronization protocols.

- **Testing Strategy for Sprint 3 Deliverables:** Outlined comprehensive testing approaches for new features, with emphasis on discount logic validation, order flow testing, and security verification.

**Outcomes:**
- Approved solution for GPS coordinate conversion, choosing to implement WGS-84 to GCJ-02 transformation to ensure accurate location services.
- Established backend logic modifications to handle order time calibration within acceptable tolerance ranges.
- Created detailed testing schedule with assigned responsibilities for all Sprint 3 features.
- Approved final UI designs for Discounts.  vue and mobile order management interfaces.

---

## Meeting 9

**Duration:** 2 hours and 55 minutes

**Attendees:**
- NuoChen
- Wenhao Nie
- Chenxi Li
- Linyan Ouyang
- Fengyuntan

**Key Discussion Points:**

- **Sprint 3 Completion Assessment:** Comprehensive review of all Sprint 3 deliverables.   Frontend team demonstrated completed data visualization components including daily/weekly charts and map visualization features.   Android team showcased functioning mobile interfaces for scooter location, order management, and user feedback submission.

- **Backend Logging System Enhancement:** Detailed discussion on the interceptor compatibility issue affecting the new logging system.   Team evaluated code modifications needed to ensure request parameter compatibility with existing controllers.

- **Discount Management System:** In-depth review of the complex discount logic implementation, addressing priority conflict concerns and establishing clear rules for discount application precedence.

- **Sprint 3 Presentation Preparation:** Outlined key points for the upcoming Sprint 3 presentation, assigning speaking roles and preparing demonstration sequences for different platform features.

- **Sprint 4 Planning Initiation:** Preliminary discussion of Sprint 4 objectives, including email notification system, enhanced map interactions, and user group verification features.

**Outcomes:**
- Resolved backend logging interceptor issue with agreed-upon code modifications to maintain parameter compatibility.
- Finalized discount priority logic with clear documentation of precedence rules.
- Established Sprint 3 presentation structure with assigned responsibilities.
- Created initial Sprint 4 task breakdown with preliminary estimates and dependencies.
- Approved dark mode implementation for Android application.
- Compiled comprehensive list of remaining challenges to address in Sprint 4, including email integration, final UI polish, and extended testing requirements.