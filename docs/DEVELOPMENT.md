# Development approach and engineering methods

## Project purpose

CoMemo was conceived as an Android learning application for people beginning to learn programming. The intended learning experience combines structured educational material with short Java-focused quizzes. The project was developed as an individual BEng Software Engineering project during 2021–2022.

## Lifecycle and delivery method

The project used an iterative Agile approach. Work was organised into short development iterations (planned around one- to two-week periods), with implementation and testing taking place throughout the development period rather than leaving all testing until the end.

The project plan was maintained using a work breakdown structure (WBS) and Gantt chart. The schedule and sprint plan were revised when requirements, technical research or time constraints changed. The original plan was reduced from seven planned implementation sprints to six. This is documented as a project-management adjustment, not as evidence that every original feature was delivered.

## Requirements engineering

Requirements were elicited with input from a prospective end user and translated into functional and non-functional requirements. The project used:

- **Volere-style requirement specification** to structure and record requirements.
- **MoSCoW prioritisation** to classify requirements as Must Have, Should Have, Could Have or Won't Have (within the project scope).
- **Kano analysis** to consider basic, performance and excitement features.

The original report records 28 requirements in total: 21 were taken forward into the final product and seven were not implemented. The scope was reviewed during development when a feature was found to require more research or effort than the remaining schedule allowed.

## Design

The design work considered system architecture, interface layout, data support and user interaction. Wireframes and navigation/tree diagrams were used to reason about screen structure and movement through the application. The application was designed around an Android Java/XML client with Firebase providing cloud-backed services.

## Implementation

The Android application was implemented in Java, with XML layout and resource files. Android Studio was used as the IDE and Gradle as the build system. Firebase services were integrated for authentication, realtime data and image storage. Git/GitHub were used during the original project for source versioning and backup.

The original project report records approximately 2,809 lines across Java and XML, 14 Java files, 14 XML layout resource files, nine Activities and four Fragment classes at the time of reporting. The source snapshot in this repository may differ from that exact reporting snapshot.

## Change and scope management

The iterative approach allowed requirements and priorities to be revisited as the implementation progressed. The community feature area is an example: the original report explains that the work was not completed within the available time and was deferred rather than risking the delivery of higher-priority requirements.

## Engineering reflection

The project involved learning and applying Android development, XML layouts, Firebase integration and mobile application navigation. The main engineering lesson was the importance of researching unfamiliar technologies early, validating technical assumptions in small increments and adjusting scope transparently when effort estimates prove unrealistic.

---
This document is a newly written portfolio summary based on the original project materials and source tree. It is not a reproduction of the university dissertation.