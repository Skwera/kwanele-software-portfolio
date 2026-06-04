enter">Kwanele Brian Shabane</h1>
<p align="center">
  <b>Software Engineer</b> | Full-Stack Systems • React • Node.js • SQL Server • IIS
</p>
<p align="center">
  <a href="mailto:mbanjwakwanele859@gmail.com">📧 mbanjwakwanele859@gmail.com</a> • 
  <a href="tel:+27815323268">📱 081 532 3268</a> • 
  📍 KwaZulu-Natal, South Africa
</p>
👤 Profile
Production-grade systems engineer with hands-on experience building government-scale platforms for KZN Provincial Treasury. Proven track record delivering end-to-end software architecture — from database schema design and API contract definition through to IIS deployment, reverse proxy configuration, and stakeholder handover.
🛠 Technical Skills
Systems & Architecture
REST API Design JWT Auth & Session Management RBAC Token Lifecycle Management Real-Time Proctoring Anti-Cheat Detection Async Job Processing Bulk Data Ingestion Pipelines
Frontend Engineering
React.js / SPA Architecture React Router / Route Guards Component Design Systems State Management (Hooks) Secure Document Viewers Context-Aware UI States Responsive / Mobile-First CSS
Backend & Data
Node.js / Express.js SQL Server / PostgreSQL Stored Procedures Query Optimization Bulk XLSX Parsing CSV Export / Data Reporting PDF Report Generation (jsPDF)
DevOps & Tooling
Git / GitHub IIS / ARR / iisnode Windows Services JIRA / Agile System Documentation Stakeholder Communication
🚀 Featured Systems
Online Assessment Management System
Multi-Tenant Assessment Platform | KZN Provincial Treasury | 🔗 Live
Production platform managing candidate assessments across multiple government departments. Handles authentication, bulk data ingestion, timed test windows, automated token lifecycle management, async email/SMS dispatch, and PDF report generation.
<details>
<summary><b>🔧 Engineering Highlights (click to expand)</b></summary>
Authentication & Security System: JWT-based auth with session persistence, protected route guards, role-based dashboard access (Admin vs. Candidate). Rate-limiting (5 attempts/15min) + bcrypt password hashing.
Real-Time Proctoring & Anti-Cheat Engine: Multi-vector cheat detection monitoring 7+ violation vectors — fullscreen exit, print screen, dev tools, copy/paste, tab switching, window resize, right-click. Debounced violation handling (2s cooldown) with 3-strike escalation: warning → final warning → automatic termination.
Bulk Data Ingestion Pipeline: Excel/XLSX parser handling hundreds of candidate records with validation, error handling, and automated one-time token generation per candidate.
Asynchronous Job Processing: Non-blocking invitation dispatch with live progress tracking, handling 50+ concurrent email/SMS sends without frontend timeout. In-memory job storage with auto-cleanup.
Database Architecture: Relational schema (SQL Server) managing departments, tests, questions, candidates, assignments, and token states with foreign key constraints, indexing for paginated queries, and stored procedures for answer scoring.
SMS Dispatch Integration: CSV generation pipeline conforming to Vodacom bulk SMS gateway specifications, with file-based dispatch logging and whitelist-aware email routing.
Time-Bound Access Control: Token lifecycle with configurable start/end windows; real-time countdown sync between server (SAST) and client. Session recovery — validates JWT on re-entry and restores test state without data loss or timer reset.
Accessibility & Accommodation System: Disability accommodation module flags candidates with accessibility needs, applies automatic time extensions (+10 minutes), and displays accommodation badges.
Deployment: Windows Server 2019 via IIS with iisnode module, ARR reverse proxy, and dedicated application pools for process isolation and auto-restart on reboot.
</details>
Tech: React Node.js Express SQL Server JWT jsPDF IIS ARR
KZN Provincial Financial Recovery Plan Platform
Multi-Channel Communication Platform | KZN Provincial Treasury
Province-wide government financial recovery plan dissemination. Combines React-based internal information portal with cross-platform desktop notification application distributed to all department workstations.
<details>
<summary><b>🔧 Engineering Highlights (click to expand)</b></summary>
Desktop Notification System: Cross-platform Tkinter application compiled to native Windows executable via PyInstaller with custom .spec build pipeline. Stripped 20+ unused modules, filtered TCL/TK bloat, and removed unnecessary encoding tables to minimize executable footprint. PIL-based asset preprocessing pipeline optimizes PNGs before build, eliminating runtime image processing dependencies.
Headless CMS Architecture: JSON-driven content model enabling dynamic updates to hero sections, statistics, workstream data, and role-specific responsibility modules without code deployment or server restart. Non-technical administrators edit content through password-protected React admin dashboard.
Interactive Information Portal: Multi-page React SPA with scroll-triggered animations, expandable workstream cards, animated progress indicators, timeline visualizations, and risk matrix displays. Sticky navigation with animated page transitions, floating back button, and mobile-first responsive breakpoint strategy.
Financial Data Visualization: Interactive bar charts, pressure indicators, and unauthorized expenditure tracking with animated rendering and expandable root cause analysis sections.
Role-Based Information Architecture: "Our Role" module mapping department-specific responsibilities, critical success factors, and implementation timelines with animated shape reveals and progress tracking.
Distribution & Deployment: Packaged notification app for silent deployment across government workstations. Application triggers 3x daily popups with direct portal links, ensuring consistent employee engagement without browser dependency.
</details>
Tech: React Tkinter PyInstaller PIL Express JSON CMS CSS3
💼 Professional Experience
Software Engineer (Contract)
KZN Provincial Treasury — KwaZulu-Natal | 2024 – 2025
End-to-End System Delivery: Architected and deployed two production systems independently — from requirements analysis and stakeholder workshops through to deployment and post-launch support.
Stakeholder Engineering: Translated non-technical government requirements into technical specifications, iterating based on feedback across multiple departments (IT, HR, Treasury).
Production Operations: Managed IIS deployment architecture, application pool configuration, reverse proxy routing, and Windows Service integration. Diagnosed and resolved front-end and API integration bugs methodically across React state, REST endpoints, and database layers.
Quality Assurance: Maintained code quality through modular architecture, consistent coding standards, and structured version control enabling long-term maintainability.
Technical Documentation: Authored user-facing system guides and technical documentation for non-technical administrators.
Anti-Cheat Engineering: Designed and iterated real-time proctoring system based on user testing feedback — refined violation thresholds to eliminate false positives while maintaining test integrity across 200+ concurrent candidates.
🏆 Awards & Recognition
Certificate of Recognition — KZN Provincial Treasury
Awarded by the Head of Department (Carol Coetzee) for innovative system design and delivery of the Online Assessment Management Platform and KZN Provincial Financial Recovery Plan Communication System. Recognized for end-to-end architecture, production deployment, and stakeholder impact across multiple government departments.
🎓 Education
Diploma in Information Technology (NQF Level 6)
Berea College of Technology — Durban, KwaZulu-Natal
📅 Conferred: September 2025
🧠 Key Attributes
Table
Systems Thinking	Approaches problems across the full stack — traces bugs from UI state through API contracts to database queries and server configuration.
Independent Learner	Upskilled across React, Node.js, Express, SQL Server, and IIS deployment through self-directed study while delivering live production projects.
Methodical Troubleshooter	Diagnoses issues systematically across UI, API, database, and infrastructure layers.
Security-Conscious	Builds systems that protect data integrity and prevent circumvention — from input lockdown and navigation restriction to multi-layer cheat detection and audit trail generation.
Collaborative Engineer	Coordinates with stakeholders across government, design, and technical domains. Comfortable working independently on assigned modules and contributing within larger development teams.
📋 References
Table
Name	Role	Contact
Osborn Mhlangu	Assistant Director: Systems Development, KZN Treasury	033 897 4434 / 082 780 5207
Nitesh Singh	Deputy Director: IT Management & Development, KZN Treasury	033 897 4558
Phelelani Shange	Assistant Director: IT Management, KZN Treasury	033 897 4340 / 067 592 8556
<p align="center">
  <i>Currently seeking Software Engineer opportunities where I can contribute to operational systems requiring reliability, performance, and maintainability.</i>
</p>
