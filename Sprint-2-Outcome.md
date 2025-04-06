# Sprint 2 Outcome

Through continued development efforts and coordination across four team meetings, Sprint 2 successfully delivered substantial progress in multiple critical areas, further advancing both the frontend and backend systems.

## 1. Web Functionality Implementation

### Station, Order, and User Management
- **Station Management Interface**: A fully functional station management page was implemented, enabling administrators to create, edit, view, and delete station records.
- **Order Management Dashboard**: Admins can now view, filter, and update orders with real-time status tracking, improving operational clarity.
- **User Administration**: User information can be viewed and modified with role-based access controls integrated to support differentiated permissions.

### Guest Rental Experience
- **Unauthenticated Access Flow**: Guests (unauthenticated users) can browse available stations and vehicles without login, initiating a guided rental process that encourages account creation before checkout.
- **UI/UX Enhancements**: Clear prompts, tooltips, and dynamic map integration offer intuitive navigation and improved interaction for first-time visitors.

## 2. Mobile App Feature Completion

### Authentication Module
- **Registration & Login**: Mobile users can now register via email or phone, log in securely, and reset their passwords. Verification code logic has been implemented.
- **Session Management**: Token-based login status is persistently stored with proper logout flow and expired session handling.

### Map-Based Station and Scooter Info
- **Map Integration**: Users can explore stations on a mobile-optimized map, view real-time vehicle availability, and receive dynamic updates.
- **Station Detail Popups**: Tapping on a station marker displays detailed information such as scooter counts, operational hours, and rental status.

## 3. Backend Development Milestones

### API Implementation
- **Functional API Endpoints**: Completed APIs for user login/registration, station listing, scooter availability, and order creation.
- **Guest Mode Support**: APIs were designed to accommodate unauthenticated user queries with limited access scope.
- **Data Validation and Error Handling**: Improved error messaging and input validation enhance robustness and user guidance.

### Architecture Optimization
- **Service Layer Refinement**: The business logic layer has been refactored for modularity, ensuring reusability across the web and app interfaces.
- **Scalability Improvements**: Preparations for future concurrent access and scalability were made through service decoupling and load-aware designs.
![image](https://github.com/user-attachments/assets/72ff4624-de97-4592-bd60-80f71b3601fd)


## 4. Server Deployment and Testing

### Server Setup and Deployment
- **Backend Service Deployment**: The backend was successfully deployed on the staging server, with environment variables, database access, and routing configured.
- **Deployment Script Automation**: CI/CD pipeline for basic deployment was drafted, enabling rapid push-to-deploy iterations.
![image](https://github.com/user-attachments/assets/7a14c1b7-a62c-4712-b39a-aa9fe41b560c)

### System Testing
- **Manual Testing**: Key workflows including user login, order submission, and station management were tested on both desktop and mobile.
- **Bug Fixing and Logging**: Debugging and error logging systems were implemented to identify and resolve integration issues early.

## 5. Team Collaboration and Progress Management

### Cross-Platform Coordination
- Web and mobile teams collaborated closely during the API integration phase, enabling consistent logic and UI behavior across platforms.

### Sprint Documentation and Follow-Up
- Meeting discussions were documented thoroughly.
- Progress tracking and issue tickets were maintained in the project repository, aligning team members on weekly deliverables.

---

## Summary
Sprint 2 marks the transition from design to functional implementation. With core modules like station management, authentication, and order handling now operational across platforms, the project is well-positioned for feature expansion and user interaction refinement in Sprint 3.
