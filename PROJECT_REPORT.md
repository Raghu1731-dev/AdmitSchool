# Project Report – AdmitSchool
**School Admission Management System | WD-SCH-004 | DAS-SCH-004**

## 1. Objective
The objective of AdmitSchool is to demonstrate a simple, organized online admission workflow for an educational institution. The prototype brings applicant registration, application tracking, document checklist management, application review, entrance score entry, merit ranking, fee records and admission confirmation into one responsive interface.

## 2. Technologies Used
- **HTML5:** semantic structure for dashboard, forms, tables and application modules.
- **CSS3:** responsive layouts, reusable UI styles, purple-and-white visual theme, hover states and dark mode.
- **JavaScript:** form handling, applicant/application data management, search, filters, review decisions, merit calculation, CSV export and offer-letter generation.
- **Local Storage:** persistence of demo data within the browser.

## 3. Features Implemented
1. Dashboard with admission summary cards, recent applications, status overview and course summaries.
2. Student registration with personal, contact, course and parent/guardian details.
3. Application creation and listing with search and status/course filters.
4. Application review with comments and Submitted, Under Review, Shortlisted and Rejected status updates.
5. Document selection interface for the requested admission documents.
6. Entrance examination score entry and score listing.
7. Merit list sorted by a weighted score: 60% academic and 40% entrance score.
8. Fee record simulation and payment history.
9. Admission confirmation and printable offer letter.
10. CSV export, responsive mobile navigation and dark mode.

## 4. Learning Outcomes
This project provided practice in structuring a multi-section web application, creating reusable responsive components, validating forms, handling events, rendering dynamic tables, filtering data, using arrays of objects, persisting state with Local Storage and generating downloadable CSV files.

## 5. Challenges
A key challenge was coordinating related records such as applicants, applications, exam scores and fee entries using identifiers. Another challenge was ensuring that navigation, forms and data tables remained usable on smaller screens. These were addressed with shared JavaScript data structures, reusable rendering functions and responsive CSS breakpoints.

## 6. Limitations
AdmitSchool is a frontend-only academic prototype. It does not provide production authentication, a database, server-side document storage, real payment processing, or actual email notifications. Document uploads and payments are simulated. All sample records are fictional.

**Conclusion:** AdmitSchool demonstrates the main stages of a school admission workflow through a clean and responsive web interface using HTML, CSS and JavaScript.
