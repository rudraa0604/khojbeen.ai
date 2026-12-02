# Khojbeen.ai 2.0 (खोजबीन) — Multi-Campus Intelligent Lost & Found Ecosystem

> **"Khoya hai? Khojbeen karega."**  
> *AI-Powered Multi-Tenant Campus Lost & Found Matcher, Pre-Emptive QR Smart Tag Ecosystem, and Privacy-Preserving Cross-College Recovery Platform*  
> **Version:** `2.0.0` | **Domain:** Campus Utility, Information Retrieval & Multi-Tenant Web Engineering |
---

## Table of Contents

1. [Project Title](#1-project-title)
2. [Project Overview](#2-project-overview)
3. [Abstract](#3-abstract)
4. [Introduction](#4-introduction)
5. [Problem Statement](#5-problem-statement)
6. [Proposed Solution](#6-proposed-solution)
7. [Project Objectives](#7-project-objectives)
8. [Scope of the Project](#8-scope-of-the-project)
9. [Existing System and Its Limitations](#9-existing-system-and-its-limitations)
10. [Proposed System and Advantages](#10-proposed-system-and-advantages)
11. [Target Users](#11-target-users)
12. [Key Features and Functionalities](#12-key-features-and-functionalities)
13. [Detailed Module Description](#13-detailed-module-description)
14. [Functional Requirements](#14-functional-requirements)
15. [Non-Functional Requirements](#15-non-functional-requirements)
16. [Technology Stack](#16-technology-stack)
17. [Frontend Architecture](#17-frontend-architecture)
18. [Backend Architecture](#18-backend-architecture)
19. [Database Design and Schema](#19-database-design-and-schema)
20. [System Architecture](#20-system-architecture)
21. [Data Flow and Application Workflow](#21-data-flow-and-application-workflow)
22. [Use Case Description](#22-use-case-description)
23. [User Roles and Permissions](#23-user-roles-and-permissions)
24. [API Documentation](#24-api-documentation)
25. [Authentication and Security](#25-authentication-and-security)
26. [AI/ML Implementation](#26-aiml-implementation)
27. [Third-Party Integrations](#27-third-party-integrations)
28. [Folder and Project Structure](#28-folder-and-project-structure)
29. [Installation and Setup Guide](#29-installation-and-setup-guide)
30. [Environment Variables Configuration](#30-environment-variables-configuration)
31. [How to Run the Project](#31-how-to-run-the-project)
32. [Deployment Process](#32-deployment-process)
33. [Testing and Validation](#33-testing-and-validation)
34. [Limitations of the Project](#34-limitations-of-the-project)
35. [Future Enhancements](#35-future-enhancements)
36. [Expected Outcomes](#36-expected-outcomes)
37. [Conclusion](#37-conclusion)
38. [References and Resources](#38-references-and-resources)

---

## 1. Project Title

**Khojbeen.ai 2.0 (खोजबीन): A Multi-Campus Intelligent Lost & Found Matching, Pre-Emptive QR Smart Tagging, and Privacy-Preserving Recovery Platform**

---

## 2. Project Overview

**Khojbeen.ai** (`khojbeen.ai`, version `2.0.0`) is a full-stack, multi-tenant campus utility and information retrieval platform designed to modernize how higher-education institutions manage lost and found property. Built with a decoupled **React 19 + Vite** frontend and a **FastAPI + SQLAlchemy** backend, the platform eliminates manual logbook comparisons and unverified notice-board postings by introducing:

1. **Automated Multi-Factor & Multi-Modal Matching:** Pairs lost and found reports automatically upon submission by combining synonym-normalized TF-IDF similarity, cross-lingual dense semantic hashing (English, Hindi, and Hinglish), perceptual image feature matching (RGB color histograms + spatial luminance descriptors), category equality, campus-zone proximity, and time-decay scoring.
2. **Pre-Emptive QR Protection ("Tag My Item"):** Allows authenticated students to pre-register up to 20 personal belongings in a `safe` state, generate tamper-resistant `KB-XXXXXXXX` QR Smart Tags (single printable stickers or 6-per-sheet layouts), and convert a tagged belonging into an active lost report in one click while retaining the same QR identifier.
3. **Zero-PII Public QR Scan & 3-Option Finder Workflow:** Features a built-in WebRTC/gallery/manual QR scanner (`/scan`) and public tag landing portal (`/tag/:uniqueCode`) that never expose owner contact information. Finders can respond via anonymous message (Option A), hand over to a faculty coordinator desk (Option B), or submit verified contact details with explicit consent (Option C).
4. **Multi-Tenant Campus Federation & Verified Handover:** Enforces strict `campus_id` isolation for College Admins while allowing Super Admins to govern the institutional network, and enables cross-college federated search with portal-mediated inquiries and 4-digit handover OTP verification.
5. **Multilingual Accessibility & Conversational Guidance:** Ships 9 Indian language UI translations (including automatic RTL layout for Urdu) alongside a draggable, voice-enabled TF-IDF assistant mascot (`SearchMascot` + `ChatAssistant`).

---

## 3. Abstract

Campus lost-and-found operations traditionally rely on fragmented physical desks, paper registers, and informal social messaging groups. These manual approaches suffer from three systemic failures: (a) **lexical mismatch**, where an owner and a finder describe the same item using different vocabulary or languages (e.g., *"black matte water flask"* vs. *"black Milton bottle"* vs. *"काली बोतल"*); (b) **reactive reporting**, which begins only after loss occurs and lacks prior ownership proof; and (c) **privacy leakage**, caused by affixing personal phone numbers onto belongings or broadcasting contact details publicly.

**Khojbeen.ai 2.0** addresses these challenges through an integrated web architecture combining lightweight natural language processing, perceptual computer vision, cryptographic identity tokens, and multi-tenant relational modeling. On the server side, FastAPI orchestrates RESTful workflows over SQLAlchemy ORM models, automatically extracting normalized text and image feature vectors whenever an item is submitted, storing WebP-sanitized media, and computing composite confidence scores (`0–100%`) against opposite-type reports. On the client side, React 19, Tailwind CSS, `i18next`, and `html5-qrcode` deliver a responsive, dark/light-mode, 9-language experience with live camera timestamp watermarking, student self-service dashboards, and an explainable Admin Match Verification Console. Role-based JWT authentication isolates each college's records while supporting controlled cross-campus inquiry routing and 4-digit handover code verification with brute-force lockout. The system demonstrates how lightweight, CPU-efficient retrieval algorithms and privacy-by-design workflows can replace ad-hoc campus recovery processes with an auditable digital ecosystem.

---

## 4. Introduction

Educational institutions experience high daily footfall across libraries, cafeterias, laboratories, auditoriums, sports complexes, and parking zones. Personal items such as water flasks, student identity cards, scientific calculators, wireless earbuds, keys, laptops, and notebooks are frequently misplaced. Because campuses often span multiple affiliated buildings or sister colleges, recovered items frequently end up at departmental offices or security desks far removed from where the owner is searching.

Traditional resolution workflows depend on human staff manually scanning spreadsheets or physical cabinets, leading to delayed recoveries, false claims, and administrative overload. **Khojbeen.ai 2.0** bridges this gap by acting as a centralized, multi-campus digital clearinghouse. Rather than forcing users into exact keyword searches or exposing student phone numbers on public boards, the platform automates similarity discovery, introduces proactive QR smart tagging before an item is lost, and preserves strict privacy boundaries until a desk administrator verifies ownership proof and issues a 4-digit handover verification code.

---

## 5. Problem Statement

In multi-campus college networks, lost-and-found management faces five verified operational problems:

1. **The Description & Language Mismatch Problem:** A student reports a *"black matte water flask with a small dent"*, whereas cafeteria staff log a *"black Milton-type bottle"*, or a user writes in Hindi/Hinglish (*"kala basta"*, *"पानी की बोतल"*). Exact keyword matching fails to surface these pairs.
2. **Reactive-Only Item Tracking:** Students typically seek help only after losing a belonging, with no pre-registered serial metadata, timestamped photos, or scannable identifier linking the physical object to an account.
3. **Personal Privacy Exposure:** Printing names, phone numbers, or email addresses on physical stickers or public lost-and-found notices creates harassment and spam risks.
4. **Cross-Campus Silos:** Students attending inter-college events, shared libraries, or sister campuses (e.g., Jagran Main Campus, Jagran City Campus, Jagran Institute of Management) have no unified yet privacy-scoped channel to search or inquire across institutions.
5. **Unverified Claims & Administrative Friction:** Campus desks lack structured workflows to compare lost and found metadata side by side, evaluate proof of ownership, prevent fraudulent claims, and confirm physical handover.

---

## 6. Proposed Solution

**Khojbeen.ai 2.0** resolves these problems through an end-to-end, five-pillar architecture:

| Pillar | Architectural Solution Implemented in Codebase |
| :--- | :--- |
| **1. Hybrid AI Matching Engine** | Combines regex synonym normalization (`SYNONYM_MAP`), TF-IDF cosine similarity + token overlap, multilingual Hinglish/Hindi/English dense vector hashing (`HINGLISH_HINDI_ENGLISH_MAP` + 3-gram subwords), perceptual RGB + spatial luminance image matching, category match, campus-zone proximity (`LOCATION_ZONES`), and 14-day temporal decay (`backend/app/services/matcher.py`, `semantic_matcher.py`, `image_matcher.py`). |
| **2. Proactive QR Smart Tags** | Authenticated students pre-register up to 20 belongings (`status='safe'`), generate unique `KB-XXXXXXXX` QR codes via `qrcode` + Pillow, print single or 6-sticker sheets, and trigger 1-click `Mark as Lost` preserving the exact same QR code (`backend/app/routers/students.py`). |
| **3. Privacy-Safe Finder 3-Option Flow** | Public `/scan` (`html5-qrcode`) and `/tag/:uniqueCode` (`ItemTagPublic.jsx`) show only item attributes and campus affiliation—never owner PII. Finders pick Option A (anonymous message), Option B (coordinator handover), or Option C (consented contact held for admin verification), automatically creating a `100%` QR-confirmed match record. |
| **4. Multi-Tenant RBAC & Handover OTP** | `college_admin` queries are strictly filtered by `campus_id`; `super_admin` oversees global analytics, campuses, and admin accounts. Claim approval generates a 4-digit `handover_code` verified via `/api/students/verify-handover` with a 5-attempt lockout (`backend/app/routers/admin.py`, `students.py`, `super_admin.py`). |
| **5. Multilingual UI & Self-Service Help** | 9-language `i18next` localization (`en`, `hi`, `bn`, `ta`, `te`, `mr`, `gu`, `pa`, `ur` with automatic RTL), dark/light/system theme, live WebRTC camera timestamping, and a draggable TF-IDF knowledge-base chatbot (`ChatAssistant.jsx`, `chatbot.py`). |

---

## 7. Project Objectives

1. **Automate Lost-and-Found Pairing:** Compute explainable similarity scores (`0–100%`) immediately upon item submission and display ranked match cards with text, visual, category, location, and date breakdowns.
2. **Enable Proactive Asset Protection:** Provide students with a pre-loss inventory (`Tag My Item`, max 20 items) and downloadable/printable QR stickers.
3. **Guarantee Zero Public PII Exposure:** Strip owner contact details (`contact_name`, `contact_email_or_phone`, `email`, `mobile`) from all public item listings, search APIs, and QR scan responses.
4. **Enforce Multi-Tenant Isolation with Controlled Federation:** Isolate administrative operations by `campus_id` while allowing opt-in cross-campus public search (`share_reports`) and staff-mediated `CrossCollegeInquiry` routing.
5. **Streamline Verification & Handover:** Equip campus administrators with side-by-side match review modals, claim decision workflows (`approved`, `rejected`, `more_proof_requested`), and 4-digit handover OTP verification.
6. **Maximize Campus Accessibility:** Support 9 Indian languages (including Urdu RTL), WCAG-conscious light/dark themes, mobile-first layouts, live camera capture with timestamp burn-in, and voice-enabled conversational assistance.

---

## 8. Scope of the Project

### Included Within Implemented Scope
- Multi-campus relational database (`campuses`, `users`, `items`, `matches`, `claims`, `scan_events`, `finder_responses`, `faculty_coordinators`, `notifications`, `cross_college_inquiries`, `admins`, plus legacy `registered_items`).
- Public lost and found reporting with client + server validation, live camera timestamp capture, and WebP image sanitization (max 1200px full, 400px thumbnail, EXIF stripped).
- Multi-factor matching engine running automatically on item creation and on-demand via `/api/items/{id}/matches`.
- Student registration/login, unified Lost Report + auto-account creation, Student Dashboard, and Tag My Item lifecycle (`safe` -> `lost` -> `recovered`/`safe`).
- Universal QR scanner (`/scan`) supporting live WebRTC camera, image upload/clipboard paste, and manual `KB-XXXXXXXX` entry.
- Privacy-safe 3-option Finder Response portal (`/tag/:uniqueCode`) and 4-digit handover code verification.
- College Admin Command Center (overview metrics, reports management, AI matches review modal, claims verification, finder responses, student enable/disable, scan logs, cross-college inquiries, coordinator CRUD, college settings).
- Super Admin Portal (global stats, college provisioning/toggling, admin account management, network-wide coordinator management).
- 9-language frontend localization + Urdu RTL, consent-gated analytics hook, and TF-IDF chatbot assistant.

### Excluded / Out of Scope in Current Version
- Real-time peer-to-peer WebSocket chat between finder and owner (explicitly excluded in `files/prd.md` for privacy; communication is mediated via portal notifications/admin).
- Native iOS/Android mobile binaries (implemented as a responsive web SPA).
- Monetary rewards, payments, or user rating systems.
- Heavy deep-learning GPU inference pipelines in default deployment (`sentence-transformers` / `CLIP` hooks exist in code as optional runtime imports if installed, but are omitted from `backend/requirements.txt`).

---

## 9. Existing System and Its Limitations

| Dimension | Traditional / Existing Campus System | Limitations |
| :--- | :--- | :--- |
| **Record Keeping** | Paper registers at security gates, library desks, or isolated Excel sheets. | Prone to human error, lost logs, zero searchability across buildings, and no audit trail. |
| **Item Matching** | Manual visual inspection or basic `Ctrl+F` keyword lookup. | Fails whenever synonyms, brand names, or regional languages (Hindi/Hinglish) differ. |
| **Proactive Tagging** | Hand-written labels or personal phone numbers taped to items. | Exposes student phone numbers publicly; offers no scan logging or status flipping. |
| **Cross-Campus Visibility** | Siloed departmental desks and informal WhatsApp groups. | Messages get buried; students visiting another campus have no structured recovery path. |
| **Ownership Verification** | Informal verbal questions at the counter without centralized records. | Susceptible to false claims and disputes; no OTP-verified handover tracking. |

---

## 10. Proposed System and Advantages

| Advantage | How Khojbeen.ai 2.0 Delivers It |
| :--- | :--- |
| **Instant Semantic & Visual Matching** | Automatically compares every new report against opposite-type candidates using TF-IDF, Hinglish/Hindi concept vectors, RGB/spatial image descriptors, and zone/date heuristics. |
| **Proactive Pre-Registration** | Students tag belongings *before* losing them (`Tag My Item`), print 6-sticker QR sheets, and flip status to `lost` in one click if misplaced. |
| **Privacy-by-Design** | Public APIs (`ItemPublic`, `PublicItemScan`) omit all owner PII; cross-campus admin views mask contact info from other campuses (`Protected by Cross-College Privacy`). |
| **Verifiable Chain of Custody** | Scan events (`ScanEvent`), finder responses (`FinderResponse` Options A/B/C), admin claim decisions, and 4-digit `handover_code` verification create an end-to-end audit log. |
| **Zero-Cost Lightweight Deployment** | Pure CPU Python stack (`scikit-learn`, `numpy`, `Pillow`) runs on standard free-tier cloud containers or SQLite without GPU dependencies, while supporting PostgreSQL via `DB_URL`. |
| **Inclusive Multilingual UX** | Supports 9 Indian languages with automatic RTL flipping for Urdu, dark/light/system themes, and voice-input chatbot support. |

---

## 11. Target Users

| User Group | Primary Goals on Khojbeen.ai | Entry Points |
| :--- | :--- | :--- |
| **Students / Item Owners** | Pre-tag valuables with QR stickers, report lost items quickly, receive AI match & QR scan alerts, submit ownership claims, and mark items recovered. | `/report-lost`, `/student/login`, `/dashboard`, `/claim/:id` |
| **Finders / Good Samaritans** | Report found items in under a minute, scan a `KB-XXXXXXXX` QR tag via camera/image/manual code, and notify the owner or coordinator desk anonymously or securely. | `/report-found`, `/scan`, `/tag/:uniqueCode` |
| **College Admins (Desk Staff)** | Monitor campus metrics, review AI match breakdowns side by side, verify claim proof, approve/reject claims to issue 4-digit handover codes, manage faculty coordinators, and respond to cross-college inquiries. | `/admin/login`, `/admin`, `/admin/matches`, `/admin/matches/:matchId` |
| **Super Admins (Platform Owners)** | Provision and toggle participating colleges, create/update College Admin accounts, monitor network-wide recovery statistics, and manage coordinators across campuses. | `/admin/login`, `/super-admin` |
| **Faculty Coordinators** | Listed in the public and Option-B handover directory as physical drop-off points with department, office, timings, email, and phone details. | `/faculty`, `/tag/:uniqueCode` (Option B) |

---

## 12. Key Features and Functionalities

| Feature Area | Implemented Capabilities | Implementation Status |
| :--- | :--- | :--- |
| **Lost & Found Reporting** | Separate `/report-lost` and `/report-found` forms; image upload (JPG/PNG/WEBP, max 5 MB) or Live Camera capture with burned-in date/time watermark; automatic WebP resizing (1200px & 400px thumb) and EXIF stripping. Lost reports auto-generate `KB-XXXXXXXX` QR codes and optionally create/link a student account. | **Implemented** |
| **Hybrid AI Matching** | Automatic matching on report creation & `Mark as Lost`; on-demand ranked matches on `/item/:id`; scores `0–100%` with text, visual, category, location zone, and date decay breakdowns. | **Implemented** (Lightweight CPU TF-IDF + concept/3-gram vectors + RGB/spatial perceptual vectors; optional `sentence-transformers` / `CLIP` hooks inactive unless installed) |
| **Tag My Item (Pre-Registration)** | Up to 20 belongings per student (`status='safe'`); unique `KB-XXXXXXXX` QR code; PNG download, single sticker print, 6-sticker sheet print; edit/delete; 1-click `Mark as Lost` & `Mark Recovered`; per-item scan history modal. | **Implemented** |
| **Universal Live QR Scanner** | Dedicated `/scan` route; WebRTC live camera (`html5-qrcode`) with front/back switch and torch toggle; drag-and-drop/file upload/clipboard paste (`Ctrl+V`) QR decoding; manual `KB-XXXXXXXX` lookup. | **Implemented** |
| **Privacy-Safe 3-Option Finder Flow** | Public `/tag/:uniqueCode` portal showing item summary without owner PII; Option A (anonymous message + quick-reply chips + optional photo), Option B (handover to campus Faculty Coordinator), Option C (consented contact details + meeting place/time); auto-creates 100% QR-confirmed match. | **Implemented** |
| **Claims & 4-Digit Handover OTP** | Public claim submission (`/claim/:id`); admin approve/reject/more-proof workflow; approval generates 4-digit `handover_code`; `/api/students/verify-handover` enforces 5-attempt lockout and marks item `recovered`. | **Implemented** (Note: `secret_question` / `proof_image` fields exist in DB/schemas/admin modal, while public `ClaimForm` submits `claimant_name`, `claimant_contact`, `proof_text` — **Partially Implemented**) |
| **Multi-Campus Federation** | Top-bar `CampusSelector`; `/search` filtering by campus or "All Colleges" (respecting `share_reports`); institutional badges; `CrossCollegeInquiry` creation and admin inbox/reply workflow. | **Implemented** |
| **College Admin Command Center** | 9-tab workspace (`overview`, `reports`, `matches`, `claims`, `finderResponses`, `students`, `inquiries`, `coordinators`, `scanLogs`, `settings`) + side-by-side `MatchReviewModal` with circular SVG gauge, keyword highlighting, and reason/penalty chips. | **Implemented** |
| **Super Admin Console** | Platform-wide KPIs, college CRUD + active toggle, admin account provisioning (`college_admin` / `super_admin`), global faculty coordinator management. | **Implemented** |
| **Multilingual UI & Chatbot** | 9-language `i18next` UI (`en`, `hi`, `bn`, `ta`, `te`, `mr`, `gu`, `pa`, `ur` RTL); draggable snapping `SearchMascot` + `ChatAssistant` with Web Speech API voice typing. | **Implemented** (Note: Chatbot KB stores answers in `en`, `hi`, and `hinglish` with fallback for other languages — **Partially Localized KB**) |
| **Notifications (In-App, Email, SMS)** | Database `Notification` records + `NotificationBell` polling every 25s; background SMTP email & Fast2SMS/Twilio SMS dispatchers. | **Implemented** (Email/SMS run in live mode when `.env` credentials are supplied; otherwise safely log mock dispatches) |
| **Bot & Spam Protection** | Honeypot `website` field + `slowapi` rate limiting (`120/min`) + scan IP rate limit (`10/min`) + server-side Turnstile verification endpoint. | **Implemented / Partially Live** (Frontend `Turnstile.jsx` currently emits Cloudflare's test pass token silently; live widget requires site-key widget integration) |

---

## 13. Detailed Module Description

| Module | File Path(s) | Responsibility |
| :--- | :--- | :--- |
| **Application Bootstrap & Middleware** | `backend/app/main.py`, `config.py`, `db.py` | Initializes SQLAlchemy tables and inline schema migrations (`run_migrations`), runs idempotent startup seeding (`ensure_seed_data`), configures `slowapi` rate limiting, CORS, security headers, HTTPS redirect in production, `/uploads` static mount, and unified SPA serving from `frontend/dist`. |
| **Authentication & RBAC Module** | `backend/app/routers/auth.py`, `students.py` | Issues and verifies HS256 JWT tokens for Admins (`24h` expiry, `college_admin` / `super_admin`) and Students (`7d` expiry, `student` role) using `bcrypt` password hashing. |
| **Items & Federation Module** | `backend/app/routers/items.py` | Handles lost/found creation (`POST /api/items`), auto-linking/creation of student accounts on lost reports, image compression, embedding precomputation, paginated multi-campus search (`GET /api/items`), and cross-college inquiries (`POST /api/items/{id}/inquire`). |
| **AI Matching & Embeddings Module** | `backend/app/services/matcher.py`, `semantic_matcher.py`, `image_matcher.py`, `routers/matches.py` | Normalizes text with `SYNONYM_MAP` and `HINGLISH_HINDI_ENGLISH_MAP`, computes TF-IDF + dense semantic vectors + perceptual image vectors + category/zone/date scores, persists top 6 matches (`>=25%`), and serves ranked match lists. |
| **Media Sanitization Module** | `backend/app/services/images.py` | Validates JPG/PNG/WEBP (`<= 5 MB`), strips EXIF metadata via Pillow re-encoding, and generates WebP images (`1200px` max) and thumbnails (`400px` max). |
| **Student Portal, QR & Handover Module** | `backend/app/routers/students.py`, `qr_tags.py` | Manages student profiles, dashboard aggregation, `Tag My Item` CRUD (max 20), QR PNG streaming (`qrcode`), public zero-PII scan info, 3-option finder responses, scan rate limiting, and 4-digit handover OTP verification. Also retains legacy `/api/my-items` and `/api/public/tag/{code}` routes. |
| **Claims Verification Module** | `backend/app/routers/claims.py` | Validates and records ownership claims (`proof_text >= 15 chars`) against found items and updates item status to `claimed`. |
| **College Admin Module** | `backend/app/routers/admin.py` | Provides campus-scoped dashboard stats, item CRUD/status transitions, AI match pair formatting with reason/penalty chips and keyword extraction, claim approval/rejection (with 4-digit `handover_code` generation), finder response inbox, student enable/disable, scan logs, cross-college inquiry replies, and college settings. |
| **Super Admin & Campus Module** | `backend/app/routers/super_admin.py`, `campuses.py` | Global analytics (`SuperAdminStats`), campus creation/updates/activation toggles, and admin account creation/editing. |
| **Faculty & Notifications Module** | `backend/app/routers/faculty.py`, `notifications.py`, `services/notifications.py`, `sms.py` | Public directory & campus-scoped CRUD for faculty coordinators; in-app notifications CRUD; background SMTP email and Fast2SMS/Twilio SMS delivery. |
| **Conversational Assistant Module** | `backend/app/routers/chat.py`, `services/chatbot.py`, `frontend/src/components/ChatAssistant.jsx` | 20-topic TF-IDF + intent-rule FAQ engine with script-based language detection, draggable/snapping mascot UI, and Web Speech API voice input. |
| **Frontend Shell, i18n & Pages** | `frontend/src/App.jsx`, `lib/api.js`, `i18n/index.js`, `pages/*`, `components/*` | SPA router, persistent sidebar + header + campus selector, 9-language i18next setup with Urdu RTL, theme toggle, cookie banner, camera timestamp modal, QR scanner, and role-specific dashboards. |

---

## 14. Functional Requirements

| Req ID | Requirement Description | Verification in Codebase |
| :--- | :--- | :--- |
| **FR-01** | Users shall submit Lost and Found item reports with title (3–80 chars), description (10–500 chars), validated category, campus location, non-future event date, contact info, and optional image (<=5 MB). | `ItemBase` / `ItemCreate` (`schemas.py`), `create_item` (`items.py`), `validateItemForm` (`validators.js`). |
| **FR-02** | System shall automatically compress uploaded images to WebP (max 1200px) and generate 400px thumbnails while stripping metadata. | `save_and_compress_image` (`images.py`). |
| **FR-03** | System shall compute similarity matches automatically on report submission using text, visual, category, location zone, and date decay factors, storing top matches (`>=25%`). | `run_matching_for_new_item` (`items.py`), `calculate_match` (`matcher.py`). |
| **FR-04** | Users shall browse, search, and filter active lost/found items by type, category, location, date range, keyword, status, and campus (including "All Colleges" federation). | `list_items` (`items.py`), `Search.jsx`. |
| **FR-05** | System shall never expose item reporter/owner contact details on public endpoints or public QR scan views. | `ItemPublic`, `PublicItemScan` (`schemas.py`), `test_api.py`, `test_finder_response_and_handover.py`. |
| **FR-06** | Authenticated students shall pre-register up to 20 belongings (`status='safe'`), download/print QR stickers, edit/delete tags, and flip items between `safe` and `lost` with 1 click. | `/api/students/me/tagged-items*` (`students.py`), `StudentDashboard.jsx`. |
| **FR-07** | Any user shall scan a `KB-XXXXXXXX` QR code via live camera, image upload/paste, or manual input and submit a privacy-safe Option A, B, or C finder response. | `ScanQR.jsx`, `ItemTagPublic.jsx`, `/api/students/scan/{unique_code}/finder-response`. |
| **FR-08** | Users shall submit ownership claims with proof text (>=15 chars); College Admins shall approve, reject, or request more proof, generating a 4-digit handover code on approval. | `create_claim` (`claims.py`), `update_claim_status` (`admin.py`). |
| **FR-09** | Handover verification shall validate the 4-digit code with a 5-attempt brute-force lockout and transition matched lost/found items to `recovered`. | `verify_handover_code` (`students.py`). |
| **FR-10** | College Admins shall be strictly scoped to their `campus_id`, while Super Admins shall manage all campuses and admin accounts globally. | `admin.py`, `super_admin.py`, `test_api.py`. |
| **FR-11** | Users shall switch between 9 Indian languages (with Urdu RTL), Dark/Light/System themes, and query the floating AI assistant via text or voice. | `i18n/index.js`, `ThemeToggle.jsx`, `ChatAssistant.jsx`, `chatbot.py`. |

---

## 15. Non-Functional Requirements

| Category | Requirement & Implementation Mechanism |
| :--- | :--- |
| **Performance & Bandwidth** | Images re-encoded to WebP (`quality=80` main, `quality=75` 400px thumb); API pagination (`page`, `size <= 100`, default 12/20); text & image embeddings precomputed at write time and stored as JSON columns in DB. |
| **Security & Privacy** | Passwords hashed with `bcrypt` + salt; stateless HS256 JWT auth; zero PII in `ItemPublic` / `PublicItemScan`; cross-college contact masking in `format_admin_item`; production HTTPS redirect + `HSTS`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy`, `X-XSS-Protection`. |
| **Abuse & Rate Limiting** | `slowapi` global rate limit (`120/minute` per IP); in-memory scan endpoint rate limit (`10/minute` per IP); honeypot (`website`) validation across forms; 5-attempt lockout on 4-digit handover codes. |
| **Usability & Accessibility** | Mobile-first responsive grid (`360px`+); skip-to-content link (`.skip-link`); ARIA attributes on modals, tabs, progress bars, and menus; `16px` base input font size to prevent iOS auto-zoom; `:focus-visible` outlines; `ScoreBadge` pairs colors with text labels (`High`/`Medium`/`Low`). |
| **Internationalization (i18n)** | `i18next` with 9 locale bundles (`en`, `hi`, `bn`, `ta`, `te`, `mr`, `gu`, `pa`, `ur`), Google Noto Sans regional fonts + `Noto Nastaliq Urdu`, and automatic `dir="rtl"` document switching. |
| **Portability & Deployability** | Database-agnostic SQLAlchemy 2.0 (SQLite for local/demo, PostgreSQL-ready via `DB_URL`); Docker multi-stage build, `docker-compose.yml`, Nginx config, Vercel SPA rewrite config, and `Procfile`. |

---

## 16. Technology Stack

| Layer | Technology / Library | Version / Spec (Verified) | Purpose in Project |
| :--- | :--- | :--- | :--- |
| **Frontend Core** | React & React DOM | `^19.2.8` | Component-based SPA user interface |
| **Build Tool** | Vite (`@vitejs/plugin-react`) | `^8.3.0` (`^6.1.1`) | Fast HMR dev server, `/api` & `/uploads` proxy, production bundler |
| **Routing** | `react-router-dom` | `^7.18.4` | Client-side routing across 18+ routes |
| **Styling & Motion** | Tailwind CSS, PostCSS, Framer Motion | `^3.4.17`, `^8.5.28`, `^12.4.7` | Utility-first styling, dark mode (`class`), glassmorphism, animations |
| **Icons** | `lucide-react` | `^1.49.0` | Crisp SVG icon library |
| **Internationalization** | `i18next`, `react-i18next` | `^24.2.2`, `^15.4.1` | 9-language localization and Urdu RTL support |
| **QR Scanning & Rendering** | `html5-qrcode`, `qrcode.react` | `^2.3.8`, `^4.2.0` | Live WebRTC/file QR decoding and SVG QR rendering |
| **Backend Framework** | FastAPI & Uvicorn | `>=0.110.0`, `>=0.28.0` | Asynchronous REST API, OpenAPI/Swagger docs, static & SPA serving |
| **Validation & Config** | Pydantic & `pydantic-settings` | `>=2.6.0`, `>=2.2.0` | Strict request/response schemas and `.env` configuration |
| **ORM & Database** | SQLAlchemy (SQLite / PostgreSQL) | `>=2.0.28` | Relational schema, queries, startup schema migrations |
| **ML / NLP / Vision** | `scikit-learn`, `numpy`, Pillow | `>=1.4.0`, `>=1.26.4`, `>=10.2.0` | TF-IDF cosine similarity, vector math, perceptual image histograms, WebP processing |
| **Auth & Security** | `python-jose[cryptography]`, `bcrypt`, `passlib[bcrypt]`, `slowapi` | `>=3.3.0`, `>=4.0.0`, `>=1.7.4`, `>=0.1.9` | JWT signing/verification, bcrypt hashing, IP rate limiting |
| **QR Generation** | `qrcode` (Python) | `>=8.0.0` | Server-side PNG QR tag generation (`KB-XXXXXXXX`) |
| **Testing** | `pytest`, `httpx` | `>=8.0.0`, `>=0.27.0` | FastAPI `TestClient` integration and unit tests |
| **Dev & Deployment** | `concurrently`, Docker, Nginx, Vercel | `^9.1.2`, Node 20, Python 3.11 | Unified dev launcher, multi-stage containers, static/reverse-proxy hosting |

---

## 17. Frontend Architecture

The frontend (`frontend/src/`) is organized as a single-page React 19 application managed by `BrowserRouter` in `App.jsx`:

- **Persistent App Shell (`MainLayout`)**:
  - `LandingSplash`: Full-screen animated intro overlay (`"Khoya hai? Khojbeen karega."`) dismissible by click or any keypress.
  - `Navbar`: Sticky glassmorphic top bar containing mobile drawer toggle, brand logo, global keyword search bar (navigates to `/search?q=...`), and `CampusSelector` (`localStorage` key `khojbeen_campus_id` + custom `campusChanged` window event).
  - `Sidebar`: Collapsible desktop rail (`lg:w-64` / `lg:w-20`) and mobile slide-out drawer with navigation links (`/search`, `/scan`, `/report-found`, `/report-lost`, `/faculty`, `/faq`, `/student/login` or `/dashboard`, `/admin`), plus utility controls (`NotificationBell`, `LanguageSwitcher`, `ThemeToggle`).
  - `ChatAssistant` + `SearchMascot`: Floating draggable mascot button with pointer-tracking tilt (`requestAnimationFrame`), edge-snapping persisted to `localStorage` (`chat_btn_position`), Web Speech API microphone input, language selector, and clickable follow-up suggestion chips.
  - `CookieBanner`: Consent banner persisting `khojbeen_cookie_consent` (`accepted` / `declined`) before `analytics.js` records pageviews/events.
- **API Abstraction (`frontend/src/lib/api.js`)**: Centralizes all `fetch` calls against `import.meta.env.VITE_API_URL || ''`, parses FastAPI `detail` validation arrays into `ApiError`, and extracts `X-Student-Token` headers on automatic lost-report account creation.
- **Frontend Route Map**:

| Route | Component | Access | Purpose |
| :--- | :--- | :--- | :--- |
| `/` | `Home.jsx` | Public | Hero banner, animated counters, 3-step guide, 4 latest items, security banner |
| `/report-lost` | `ReportLost.jsx` | Public / Student | Lost item report + live camera + auto student account creation + instant QR tag modal |
| `/report-found` | `ReportFound.jsx` | Public | Found item report + live camera timestamping |
| `/search` | `Search.jsx` | Public | Multi-filter catalog search + "All Colleges" federation + cross-college inquiry modal |
| `/scan` | `ScanQR.jsx` | Public | Live WebRTC QR scanner, file/clipboard decoder, manual `KB-` entry |
| `/tag/:uniqueCode` | `ItemTagPublic.jsx` | Public | Zero-PII QR landing page with 3-option Finder Response form (A/B/C) |
| `/item/:id` | `ItemDetail.jsx` | Public | Item detail card + ranked AI `MatchCard` list + claim trigger |
| `/claim/:id` | `ClaimForm.jsx` | Public | Ownership proof submission form |
| `/faculty` | `FacultyCoordinators.jsx` | Public / Admin | Searchable coordinator directory with inline admin create/edit/delete |
| `/faq` | `FAQ.jsx` | Public | Categorized searchable FAQ knowledge center |
| `/student/login` | `StudentLogin.jsx` | Public | Student JWT login + forgot-password modal |
| `/dashboard` | `StudentDashboard.jsx` | Student JWT | Tagged items (with PNG/single/6-sheet sticker print), lost items, scan alerts, AI matches, profile editor |
| `/my-items` | Redirect | Public | Redirects to `/dashboard?tab=tagged` (`MyItems.jsx` retained as legacy component) |
| `/admin/login` | `AdminLogin.jsx` | Public | Admin JWT login (routes to `/admin` or `/super-admin` by role) |
| `/admin`, `/admin/matches`, `/admin/matches/:matchId` | `AdminDashboard.jsx` | Admin JWT | Multi-tab College Admin console + `MatchReviewModal` |
| `/super-admin` | `SuperAdminDashboard.jsx` | Super Admin JWT | Global network KPIs, campus & admin provisioning, global coordinators |
| `/privacy`, `/terms`, `*` | `Privacy.jsx`, `Terms.jsx`, `NotFound.jsx` | Public | Compliance pages and custom 404 fallback |

---

## 18. Backend Architecture

The backend (`backend/app/`) follows a clean three-tier FastAPI structure:

1. **Application Entry & Middleware (`main.py`)**:
   - Auto-creates tables (`Base.metadata.create_all`), runs lightweight additive column migrations (`run_migrations`), and executes `ensure_seed_data()` on startup so demo campuses, admins, students, items, matches, coordinators, and notifications exist immediately.
   - Applies `CORSMiddleware` (exposing `X-Student-Token` and `Content-Disposition`), `slowapi` `Limiter` (`120/minute`), HTTP security headers, and production HTTP-to-HTTPS 301 redirect.
   - Mounts `/uploads` via `StaticFiles` and serves `frontend/dist` as a unified SPA fallback when built assets exist.
2. **Router Layer (`app/routers/*.py`)**:
   - 12 modular `APIRouter` modules separating concerns across `auth`, `students`, `items`, `matches`, `claims`, `admin`, `super_admin`, `campuses`, `faculty`, `notifications`, `chat`, and legacy `qr_tags`.
   - Enforces request validation via Pydantic (`schemas.py`) and FastAPI `Form`/`File` dependencies, plus role guards (`get_current_student`, `get_current_admin`, `get_current_super_admin`).
3. **Service Layer (`app/services/*.py`)**:
   - Encapsulates domain logic independent of HTTP routing: matching (`matcher.py`, `semantic_matcher.py`, `image_matcher.py`), image processing (`images.py`), conversational KB (`chatbot.py`), notifications (`notifications.py`, `sms.py`), and CAPTCHA verification (`turnstile.py`).

---

## 19. Database Design and Schema

The database is modeled using SQLAlchemy 2.0 (`backend/app/models.py`) and supports both SQLite (`khojbeen.db`) and PostgreSQL via `DB_URL`. There are **12 tables** in the ORM schema:

### Entity Relationship Diagram (ER Diagram)

```mermaid
erDiagram
    CAMPUSES ||--o{ USERS : "enrolls"
    CAMPUSES ||--o{ ITEMS : "hosts"
    CAMPUSES ||--o{ ADMINS : "managed_by"
    CAMPUSES ||--o{ FACULTY_COORDINATORS : "assigns"
    CAMPUSES ||--o{ FINDER_RESPONSES : "receives"
    CAMPUSES ||--o{ CROSS_COLLEGE_INQUIRIES : "sends_or_receives"

    USERS ||--o{ ITEMS : "owns_or_reports"
    USERS ||--o{ SCAN_EVENTS : "receives"
    USERS ||--o{ CROSS_COLLEGE_INQUIRIES : "initiates"

    ITEMS ||--o{ MATCHES : "lost_or_found_pair"
    ITEMS ||--o{ CLAIMS : "claimed_via"
    ITEMS ||--o{ SCAN_EVENTS : "logs"
    ITEMS ||--o{ FINDER_RESPONSES : "receives_3opt"
    ITEMS ||--o{ CROSS_COLLEGE_INQUIRIES : "subject_of"

    MATCHES ||--o{ CLAIMS : "supports"
    FACULTY_COORDINATORS ||--o{ FINDER_RESPONSES : "option_b_handover"
    ADMINS ||--o{ FACULTY_COORDINATORS : "created_by"

    CAMPUSES {
        int id PK
        string name UK
        string city
        string slug UK
        boolean share_reports
        boolean is_active
        datetime created_at
    }

    USERS {
        int id PK
        int campus_id FK
        string email UK
        string password_hash
        string full_name
        string mobile
        string department
        string role
        boolean is_disabled
    }

    ITEMS {
        int id PK
        int campus_id FK
        int user_id FK
        string unique_qr_code UK
        string type
        string title
        text description
        string category
        string brand
        string color
        boolean is_tagged
        string location
        datetime event_date
        string image_path
        text image_embedding
        text text_embedding
        string status
    }

    MATCHES {
        int id PK
        int lost_id FK
        int found_id FK
        float score
        float text_score
        float image_score
        boolean has_image_match
        float category_score
        float location_score
        float date_score
    }

    CLAIMS {
        int id PK
        int match_id FK
        int found_id FK
        string claimant_name
        string claimant_contact
        text proof_text
        string status
        string handover_code
        string handover_status
        int wrong_code_attempts
    }

    SCAN_EVENTS {
        int id PK
        int item_id FK
        int user_id FK
        string finder_name
        string finder_contact
        text finder_message
        string finder_location
    }

    FINDER_RESPONSES {
        int id PK
        int item_id FK
        string unique_code
        int campus_id FK
        string option_type
        int coordinator_id FK
        string finder_name
        string finder_mobile
        boolean consent_given
        string status
        string finder_token UK
    }

    CROSS_COLLEGE_INQUIRIES {
        int id PK
        int item_id FK
        int from_campus_id FK
        int to_campus_id FK
        int user_id FK
        string inquiry_type
        string status
        text admin_reply
    }

    ADMINS {
        int id PK
        int campus_id FK
        string username UK
        string password_hash
        string role
    }

    FACULTY_COORDINATORS {
        int id PK
        int campus_id FK
        int admin_id FK
        string name
        string department
        string office
        string available_timings
    }

    NOTIFICATIONS {
        int id PK
        string recipient_email
        string recipient_contact
        string type
        string title
        text message
        boolean is_read
    }

    REGISTERED_ITEMS {
        int id PK
        string unique_code UK
        int campus_id FK
        string owner_name
        string owner_contact
        string name
        boolean is_lost
    }
```

### Schema Summary

| Table Name | Primary Key | Key Columns & Purpose |
| :--- | :--- | :--- |
| `campuses` | `id` | `name`, `city`, `slug`, `logo_url`, `contact_email`, `share_reports` (federation toggle), `announcement`, `is_active`. |
| `users` | `id` | Student accounts linked to `campus_id`; `email` (unique), `password_hash`, `full_name`, `mobile`, `department`, `role`, `is_disabled`. |
| `items` | `id` | Unified store for `lost`, `found`, and `tagged` items; stores `unique_qr_code` (`KB-XXXXXXXX`), `brand`, `color`, `finder_note`, `is_tagged`, `image_path`, `thumbnail_path`, JSON `text_embedding` & `image_embedding`, `contact_name`, `contact_email_or_phone`, and `status` (`open`, `matched`, `claimed`, `closed`, `recovered`, `safe`, `lost`). |
| `matches` | `id` | Links `lost_id` and `found_id` with `score` (0–100), `text_score`, `image_score`, `has_image_match`, `category_score`, `location_score`, `date_score`. |
| `claims` | `id` | Links `found_id` (and optional `match_id`); stores `claimant_name`, `claimant_contact`, `proof_text`, `status` (`pending`, `approved`, `rejected`, `more_proof_requested`), `admin_note`, 4-digit `handover_code`, `handover_status`, `wrong_code_attempts`. |
| `scan_events` | `id` | Audit log of QR scans (`item_id`, `user_id`, `finder_name`, `finder_contact`, `finder_message`, `finder_location`, `created_at`). |
| `finder_responses` | `id` | Stores 3-option QR scan submissions (`option_type`: `A`, `B`, or `C`), optional `photo_path`, `coordinator_id`, `meeting_place`, `meeting_time`, `consent_given`, `finder_token`. |
| `admins` | `id` | Admin credentials (`username`, `password_hash`, `role`: `super_admin` or `college_admin`, `campus_id`, `full_name`, `email`). |
| `faculty_coordinators` | `id` | Department coordinators (`campus_id`, `admin_id`, `name`, `department`, `designation`, `email`, `phone`, `office`, `available_timings`, `photo`). |
| `notifications` | `id` | In-app alerts keyed by `recipient_email` / `recipient_contact` with `type`, `title`, `message`, `link_url`, `is_read`. |
| `cross_college_inquiries` | `id` | Inter-campus inquiries (`item_id`, `from_campus_id`, `to_campus_id`, `user_id`, `sender_name`, `sender_contact`, `message`, `inquiry_type`, `status`, `admin_reply`). |
| `registered_items` | `id` | Legacy pre-registration model retained for backward compatibility with `/api/my-items` and `/api/public/tag/{unique_code}`. |

---

## 20. System Architecture

```mermaid
flowchart TD
    subgraph Client["Client Tier (Browser / Mobile PWA-Ready SPA)"]
        UI["React 19 + Vite + Tailwind CSS"]
        I18N["i18next (9 Languages + Urdu RTL)"]
        QRScan["html5-qrcode WebRTC & File Scanner"]
        Cam["WebRTC Live Camera + Canvas Timestamp"]
        BotUI["Draggable SearchMascot + Web Speech API"]
        UI --> I18N
        UI --> QRScan
        UI --> Cam
        UI --> BotUI
    end

    Client -->|"HTTPS / REST JSON & Multipart FormData + Bearer JWT"| API

    subgraph Server["Application Tier (Python 3.11 + FastAPI)"]
        API["FastAPI App + Security Headers + SlowAPI (120 req/min)"]
        Auth["JWT Auth & Multi-Tenant RBAC (Student / College Admin / Super Admin)"]
        Routers["12 Modular REST Routers (/api/*)"]
        API --> Auth
        API --> Routers

        subgraph Services["Domain & AI Service Layer"]
            TextML["TF-IDF + Hinglish/Hindi Dense Semantic Vectorizer"]
            ImgML["Pillow WebP Sanitizer + 128-dim RGB/Spatial Image Matcher"]
            Score["Composite Scoring Engine & Notification Trigger"]
            KB["TF-IDF 20-Topic Multilingual Chatbot Engine"]
            QRGen["Python qrcode PNG Generator"]
            Notify["In-App + SMTP Email + Fast2SMS / Twilio Dispatcher"]
        end

        Routers --> Services
    end

    subgraph Data["Persistence & Storage Tier"]
        DB[("SQLite (khojbeen.db) / PostgreSQL via SQLAlchemy 2.0")]
        FS[("Local / Volume Media Store (/uploads & /uploads/thumbnails)")]
    end

    Services --> DB
    Services --> FS
    Routers --> DB
```

---

## 21. Data Flow and Application Workflow

### Data Flow Diagram (DFD)

```mermaid
flowchart LR
    Student(["Student / Loser"])
    Finder(["Finder / Samaritan"])
    CAdmin(["College Admin"])
    SAdmin(["Super Admin"])

    P1["1.0 Report & Media Processing (WebP + Embeddings)"]
    P2["2.0 Hybrid AI Matching Engine"]
    P3["3.0 QR Tagging & 3-Option Scan Relay"]
    P4["4.0 Claim Verification & 4-Digit Handover"]
    P5["5.0 Multi-Tenant Admin & Federation"]

    D1[("items + embeddings")]
    D2[("matches")]
    D3[("scan_events + finder_responses")]
    D4[("claims + notifications")]
    D5[("campuses + admins + users")]

    Student -->|"Lost Report / Tag Item"| P1
    Finder -->|"Found Report + Photo"| P1
    P1 -->|"Item Record + Vectors"| D1
    D1 -->|"Opposite-Type Candidates"| P2
    P2 -->|"Ranked Pairs (>=25%)"| D2
    P2 -->|"Alerts (>=65%)"| D4

    Student -->|"Generate QR Sticker"| P3
    Finder -->|"Scan KB-Code + Option A/B/C"| P3
    P3 -->|"Zero-PII Item Info"| Finder
    P3 -->|"Log Scan & 100% Match"| D3
    P3 -->|"QR Match Record"| D2
    P3 -->|"Email/SMS/In-App Alert"| D4

    Student -->|"Ownership Proof"| P4
    P4 --> D4
    CAdmin -->|"Approve / Reject / 4-Digit OTP"| P4
    P4 -->|"Update Recovered/Closed"| D1

    SAdmin -->|"Provision Campuses & Admins"| P5
    CAdmin -->|"Scoped Campus Queries & Inquiry Replies"| P5
    P5 <--> D5
```

### Application Workflow Diagram (End-to-End Lifecycle)

```mermaid
flowchart TD
    Start(["User Visits Khojbeen.ai"]) --> Path{"Choose Action"}

    Path -->|"Proactive"| Tag["Student Logs In -> Dashboard -> Tag My Item (Max 20)"]
    Tag --> Safe["Status: Safe | Print 1 or 6 QR Stickers (KB-XXXXXXXX)"]
    Safe -->|"Item Misplaced"| FlipLost["1-Click Mark as Lost (Same QR Code)"]
    FlipLost --> MatchEngine

    Path -->|"Reactive Lost"| RepLost["Submit /report-lost + Live Photo + Auto Student Account"]
    RepLost --> MatchEngine

    Path -->|"Found Item"| RepFound["Submit /report-found + Live Photo"]
    RepFound --> MatchEngine["Run Hybrid Matcher (Text + Visual + Category + Zone + Date)"]

    Path -->|"Found Tagged Item"| ScanQR["Scan QR at /scan or Visit /tag/KB-XXXXXXXX"]
    ScanQR --> ThreeOpt["Select Option A (Anon), B (Coordinator), or C (Verified Contact)"]
    ThreeOpt --> QRMatch["Create ScanEvent + FinderResponse + 100% QR-Confirmed Match"]
    QRMatch --> AlertOwner["Notify Owner (In-App + Email + SMS)"]

    MatchEngine -->|"Score >= 65%"| AlertOwner
    MatchEngine -->|"Saved in Matches Table"| Review["College Admin Reviews Pair in MatchReviewModal"]
    AlertOwner --> Claim["Owner Submits Claim at /claim/:id"]
    Claim --> Review
    Review -->|"Approve"| OTP["Generate 4-Digit Handover Code"]
    Review -->|"Reject"| Reopen["Revert Item to Open / Matched"]
    OTP --> Verify["Verify Code at Desk (/api/students/verify-handover)"]
    Verify -->|"Valid (<5 attempts)"| Done(["Status: Recovered / Closed"])
```

---

## 22. Use Case Description

### Use Case Diagram

```mermaid
flowchart LR
    Student(["Student"])
    Finder(["Finder"])
    CollegeAdmin(["College Admin"])
    SuperAdmin(["Super Admin"])

    subgraph System["Khojbeen.ai 2.0 Platform"]
        UC1("UC-01: Report Lost Item & Auto-Register")
        UC2("UC-02: Pre-Tag Belonging & Print QR Stickers")
        UC3("UC-03: Report Found Item with Live Camera")
        UC4("UC-04: Scan QR & Submit 3-Option Response")
        UC5("UC-05: Federated Multi-Campus Search & Inquire")
        UC6("UC-06: Submit Ownership Claim")
        UC7("UC-07: Review AI Matches & Approve/Reject Claims")
        UC8("UC-08: Verify 4-Digit Handover OTP")
        UC9("UC-09: Manage Campuses, Admins & Coordinators")
        UC10("UC-10: Query Multilingual AI Chatbot")
    end

    Student --> UC1
    Student --> UC2
    Student --> UC5
    Student --> UC6
    Student --> UC10

    Finder --> UC3
    Finder --> UC4
    Finder --> UC5
    Finder --> UC10

    CollegeAdmin --> UC7
    CollegeAdmin --> UC8
    CollegeAdmin --> UC9

    SuperAdmin --> UC9
```

### Detailed Use Case Specifications

| Use Case ID | Name | Primary Actor(s) | Precondition | Main Flow Summary | Postcondition |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **UC-01** | Report Lost Item & Auto-Register | Student | None (or logged in) | Student enters item details, optional live/uploaded photo, contact info, and password -> Backend creates/links `User`, generates `KB-XXXXXXXX`, embeds text/image, runs matcher. | Lost `Item` saved, `X-Student-Token` returned, matches persisted. |
| **UC-02** | Pre-Tag Belonging | Authenticated Student | Valid Student JWT (`< 20` tags) | Student submits item metadata + photo -> Backend assigns `KB-XXXXXXXX` and `status='safe'` -> Student prints single or 6-sticker sheet; later clicks `Mark as Lost`. | Belonging protected; 1-click transition triggers matching. |
| **UC-03** | Report Found Item | Finder | None | Finder submits found description, location, date, contact, and photo -> Pillow converts to WebP -> Matcher compares against active lost items. | Found `Item` saved; high-confidence owners notified. |
| **UC-04** | Scan QR & Submit 3-Option Response | Finder | Physical `KB-XXXXXXXX` tag | Finder scans at `/scan` -> Opens `/tag/:uniqueCode` (zero PII) -> Picks Option A, B, or C -> Backend logs `ScanEvent`, `FinderResponse`, 100% `Match`, and notifies owner. | Owner alerted via in-app/email/SMS without PII leakage. |
| **UC-05** | Federated Search & Inquire | Student / Visitor | Target campus has `share_reports=True` | User toggles "All Colleges" on `/search` -> Clicks "Contact via Portal" -> Submits `CrossCollegeInquiry` -> Routed to target campus admin inbox. | Inquiry logged and visible to destination College Admin. |
| **UC-06** | Submit Ownership Claim | Student / Claimant | Found item exists | Claimant opens `/claim/:id`, provides contact & `proof_text` (>=15 chars) -> Item status updates to `claimed`. | Pending `Claim` queued for College Admin review. |
| **UC-07** | Review AI Matches & Claims | College Admin | Valid Admin JWT | Admin inspects side-by-side `MatchReviewModal` (gauge, keyword highlights, reason/penalty chips, claim proof) and clicks Approve or Reject. | Approval generates 4-digit `handover_code` and closes item. |
| **UC-08** | Verify 4-Digit Handover OTP | College Admin / Coordinator | Approved claim with `handover_code` | Student presents 4-digit code at desk -> `POST /api/students/verify-handover` validates code (max 5 attempts) -> Marks claim `handed_over` and items `recovered`. | Chain of custody closed. |
| **UC-09** | Campus & Admin Provisioning | Super Admin | `super_admin` JWT | Super Admin creates/toggles colleges and assigns `college_admin` accounts via `/super-admin`. | New college tenant active with isolated admin access. |

---

## 23. User Roles and Permissions

| Capability / Resource | Public / Finder | Student (`student` JWT) | College Admin (`college_admin` JWT) | Super Admin (`super_admin` JWT) |
| :--- | :---: | :---: | :---: | :---: |
| Browse & search active items (campus / federated) | ✅ | ✅ | ✅ | ✅ |
| Report Lost / Found item & view matches | ✅ | ✅ | ✅ | ✅ |
| Scan QR (`/scan`) & submit Option A/B/C response | ✅ | ✅ | ✅ | ✅ |
| Submit ownership claim & cross-college inquiry | ✅ | ✅ | ✅ | ✅ |
| View Faculty Coordinators & query AI Chatbot | ✅ | ✅ | ✅ | ✅ |
| Pre-tag belongings (`Tag My Item`, max 20) & 1-click Lost/Recover | ❌ | ✅ (Own items only) | ❌ | ❌ |
| View personal Dashboard, Scan Alerts & edit own profile | ❌ | ✅ (Own data only) | ❌ | ❌ |
| View Admin Dashboard, AI Matches, Claims, Finder Responses, Scan Logs | ❌ | ❌ | ✅ (Scoped to `campus_id`) | ✅ (All campuses) |
| Approve/Reject claims & update/delete items | ❌ | ❌ | ✅ (Scoped to `campus_id`) | ✅ (All campuses) |
| Enable/Disable student accounts & reply to Inquiries | ❌ | ❌ | ✅ (Scoped to `campus_id`) | ✅ (All campuses) |
| Manage Faculty Coordinators (Create/Edit/Delete) | ❌ | ❌ | ✅ (Scoped to `campus_id`) | ✅ (Any campus) |
| Edit own College Settings (`share_reports`, `announcement`, logo) | ❌ | ❌ | ✅ (Own campus) | Via Super Admin panel |
| Create/Toggle Campuses & Create/Edit Admin accounts | ❌ | ❌ | ❌ (`403 Forbidden`) | ✅ |

---

## 24. API Documentation

Interactive Swagger UI is automatically served at `GET /docs` and ReDoc at `GET /redoc`. All endpoints verified directly from `backend/app/routers/*.py` and `main.py`:

### 24.1 System & Health
| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/health` | Public | Returns service health, app name (`khojbeen.ai`), version (`2.0.0`), and environment. |

### 24.2 Authentication (`/api/auth` & `/api/students`)
| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/login` | Public | Admin login (`username`, `password`, optional `turnstile_token`, honeypot `website`). Returns JWT `access_token`, `role`, `campus_id`, `campus_name`, `campus_logo`. |
| `POST` | `/api/students/register` | Public | Registers student (`full_name`, `email`, `mobile`, `department`, `password >= 8 chars`, `campus_id`). Returns 7-day student JWT. |
| `POST` | `/api/students/login` | Public | Student email/password login. Returns 7-day student JWT. |
| `POST` | `/api/students/forgot-password?email=...` | Public | Triggers password reset email instruction (note: currently uses placeholder `?reset=mock_token`). |

### 24.3 Student Portal, Tag My Item & QR Scanning (`/api/students`)
| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/students/me` | Student JWT | Returns authenticated student profile. |
| `PUT` | `/api/students/me` | Student JWT | Updates `full_name`, `mobile`, or `department`. |
| `GET` | `/api/students/me/dashboard` | Student JWT | Aggregated student `items`, `tagged_items`, `matches`, `scan_events`, and `notifications`. |
| `GET` | `/api/students/me/tagged-items` | Student JWT | Lists student's pre-tagged belongings with scan counts. |
| `POST` | `/api/students/me/tagged-items` | Student JWT | Creates pre-tagged belonging (max 20/student, Multipart FormData), generates `KB-XXXXXXXX`, `status='safe'`. |
| `PUT` | `/api/students/me/tagged-items/{item_id}` | Student JWT | Updates a tagged item owned by the student. |
| `DELETE` | `/api/students/me/tagged-items/{item_id}` | Student JWT | Deletes a tagged item owned by the student. |
| `POST` | `/api/students/me/tagged-items/{item_id}/mark-lost` | Student JWT | Converts `safe` tagged item to `lost` preserving QR code and runs matching engine. |
| `POST` | `/api/students/me/tagged-items/{item_id}/mark-recovered` | Student JWT | Restores tagged item back to `safe` / `tagged`. |
| `GET` | `/api/students/me/tagged-items/{item_id}/scans` | Student JWT | Retrieves `ScanEvent` history for a specific item. |
| `POST` | `/api/students/me/items/{item_id}/recover` | Student JWT | Marks student's lost item as `recovered`. |
| `GET` | `/api/students/qr/{unique_code}.png` | Public | Streams PNG QR code pointing to `{FRONTEND_URL}/tag/{unique_code}`. |
| `GET` | `/api/students/scan/{unique_code}` | Public (10/min IP) | Returns zero-PII `PublicItemScan` (falls back to `RegisteredItem`). |
| `POST` | `/api/students/scan/{unique_code}/found` | Public (10/min IP) | Logs `ScanEvent` and dispatches in-app, email, and SMS alerts to owner. |
| `POST` | `/api/students/scan/{unique_code}/notify` | Public (10/min IP) | Alias for `/found` endpoint above. |
| `GET` | `/api/students/scan/{unique_code}/coordinators` | Public | Lists faculty coordinators for the tagged item's campus (Option B). |
| `POST` | `/api/students/scan/{unique_code}/finder-response` | Public (10/min IP) | Submits 3-option finder response (`A`, `B`, or `C`, optional photo), creates `ScanEvent` and 100% QR `Match`. |
| `POST` | `/api/students/verify-handover` | Public / Desk | Verifies 4-digit `code` (5-attempt lockout) and marks claim `handed_over` and items `recovered`. |

### 24.4 Items, Matches, Claims & Campuses (`/api/items`, `/api/claims`, `/api/campuses`)
| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/items` | Public / Optional Student JWT | Creates `lost` or `found` item (Multipart FormData), precomputes embeddings, runs matcher, optionally creates/links student & sets `X-Student-Token` header. |
| `GET` | `/api/items` | Public | Paginated search excluding `safe` items. Query params: `type`, `category`, `location`, `campus_id`, `all_campuses`, `include_all_colleges`, `date_from`, `date_to`, `q`, `status`, `page`, `size`. |
| `GET` | `/api/items/{item_id}` | Public | Returns `ItemPublic` (zero PII) with campus metadata. |
| `GET` | `/api/items/{item_id}/matches` | Public | Computes and returns top 10 ranked opposite-type matches (`score >= 15.0`). |
| `POST` | `/api/items/{item_id}/inquire` | Public | Creates `CrossCollegeInquiry` and notifies item contact. |
| `POST` | `/api/claims` | Public | Submits ownership claim (`found_id`, optional `match_id`, `claimant_name`, `claimant_contact`, `proof_text >= 15 chars`). |
| `GET` | `/api/campuses` | Public | Lists all registered campuses. |
| `POST` | `/api/campuses` | Admin JWT | Creates a new campus. |

### 24.5 College Admin Endpoints (`/api/admin`)
| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/admin/dashboard` | Admin JWT | Campus-scoped KPIs, pending claims, and recent activity. |
| `GET` | `/api/admin/items` | Admin JWT | Lists campus-scoped items with contact details (`type`, `status`, `search`). |
| `PATCH` | `/api/admin/items/{item_id}/status` | Admin JWT | Updates item status (`open`, `matched`, `claimed`, `closed`, `recovered`). |
| `PATCH` | `/api/admin/items/{item_id}/close` | Admin JWT | Marks item `closed`. |
| `DELETE` | `/api/admin/items/{item_id}` | Admin JWT | Deletes item (403 if outside admin's `campus_id`). |
| `GET` | `/api/admin/matches` | Admin JWT | Lists campus-scoped `AdminMatchPair` list (`status`, `verdict`, `category`, `search`, `sort`). |
| `GET` | `/api/admin/matches/{match_id}` | Admin JWT | Detailed match breakdown, keyword matches, reason/penalty chips, and claim info. |
| `GET` | `/api/admin/items/{item_id}/matches` | Admin JWT | Matches for a specific campus item. |
| `GET` | `/api/admin/claims` | Admin JWT | Lists campus-scoped claims with `found_item` details. |
| `PATCH` | `/api/admin/claims/{claim_id}` | Admin JWT | Approves (generates 4-digit `handover_code`), rejects, or requests more proof. |
| `GET` | `/api/admin/finder-responses` | Admin JWT | Lists campus-scoped 3-option finder responses. |
| `GET` | `/api/admin/students` | Admin JWT | Lists students registered under the admin's campus. |
| `PATCH` | `/api/admin/students/{user_id}/toggle-status` | Admin JWT | Toggles `user.is_disabled`. |
| `GET` | `/api/admin/coordinators` | Admin JWT | Lists faculty coordinators for the admin's campus. |
| `GET` | `/api/admin/scan-logs` | Admin JWT | Lists latest 100 QR `ScanEvent` records for the campus. |
| `GET` / `PUT` | `/api/admin/college-settings` | Admin JWT | Views or updates campus `name`, `logo_url`, `contact_email`, `share_reports`, `announcement`. |
| `GET` | `/api/admin/inquiries` | Admin JWT | Lists received and sent cross-college inquiries for the campus. |
| `PATCH` | `/api/admin/inquiries/{inquiry_id}/reply` | Admin JWT | Updates inquiry status and sends `admin_reply` notification. |

### 24.6 Super Admin, Faculty, Notifications, Chat & Legacy QR
| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/super-admin/stats` | Super Admin JWT | Network-wide counts (colleges, items, students, scans, inquiries). |
| `GET` / `POST` | `/api/super-admin/colleges` | Super Admin JWT | Lists or creates colleges. |
| `PUT` | `/api/super-admin/colleges/{campus_id}` | Super Admin JWT | Updates college attributes. |
| `PATCH` | `/api/super-admin/colleges/{campus_id}/toggle-status` | Super Admin JWT | Toggles `campus.is_active`. |
| `GET` / `POST` | `/api/super-admin/admins` | Super Admin JWT | Lists or creates `college_admin` / `super_admin` accounts. |
| `PUT` | `/api/super-admin/admins/{admin_id}` | Super Admin JWT | Updates admin role, campus assignment, or password. |
| `GET` / `GET /{id}` | `/api/faculty`, `/api/faculty/{coordinator_id}` | Public | Lists/searches (`campus_id`, `department`, `q`) or retrieves coordinator profile. |
| `POST` / `PUT` / `DELETE` | `/api/faculty`, `/api/faculty/{coordinator_id}` | Admin JWT | Creates, updates, or deletes coordinators (campus-scoped for `college_admin`). |
| `GET` | `/api/notifications`, `/api/notifications/unread-count` | Public | Lists notifications or unread count (optional `?recipient=...`). |
| `PUT` | `/api/notifications/{id}/read`, `/api/notifications/read-all` | Public | Marks one or all notifications as read. |
| `POST` | `/api/chat` | Public | Queries multilingual TF-IDF chatbot KB (`message`, `language`, `history`). |
| `GET` / `POST` / `DELETE` | `/api/my-items`, `/api/my-items/{id}` | Public (by `owner_contact`) | Legacy pre-registration endpoints (`RegisteredItem`). |
| `POST` | `/api/my-items/{id}/report-lost` | Public (by `owner_contact`) | Legacy lost conversion endpoint. |
| `GET` / `POST` | `/api/qr/{code}.png`, `/api/public/tag/{code}`, `/api/public/tag/{code}/contact` | Public | Legacy QR image and owner-relay endpoints. |

---

## 25. Authentication and Security

1. **Password Hashing:** All `Admin` and `User` passwords are salted and hashed with `bcrypt` (`bcrypt.gensalt()` / `bcrypt.hashpw`).
2. **JWT Bearer Tokens:** Signed using `HS256` (`python-jose`) and `settings.SECRET_KEY`:
   - Admin tokens expire in `ACCESS_TOKEN_EXPIRE_MINUTES` (`1440` minutes / 24 hours) and carry `sub` (username) and `role` (`college_admin` or `super_admin`).
   - Student tokens expire in 7 days and carry `sub` (stringified `user.id`), `email`, and `role: "student"`.
3. **Zero-PII Public Boundary:** Public schemas (`ItemPublic`, `PublicItemScan`, `RegisteredItemPublic`) exclude `contact_name`, `contact_email_or_phone`, `email`, `mobile`, and `user_id`. Even in cross-college admin match views (`format_admin_item`), items from external campuses mask contact info as `"Protected by Cross-College Privacy"`.
4. **Multi-Tenant Isolation:** Every `college_admin` endpoint checks `current_admin.role != "super_admin"` and enforces `campus_id == current_admin.campus_id`, returning HTTP `403 Forbidden` on cross-campus mutations or reads.
5. **Upload Sanitization:** `save_and_compress_image` enforces extension (`jpg`, `jpeg`, `png`, `webp`) and size (`<= 5 MB`) checks, then decodes and re-encodes pixels via Pillow to WebP, stripping EXIF/GPS metadata and neutralizing embedded payloads.
6. **Rate Limiting & Bot Mitigation:** `slowapi` enforces `120/minute` globally; scan endpoints enforce `10/minute` per IP via `check_scan_rate_limit`; forms include a hidden `website` honeypot; handover OTP verification locks after `wrong_code_attempts >= 5`.
7. **HTTP Security Headers & HTTPS:** Middleware injects `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: strict-origin-when-cross-origin`, and `X-XSS-Protection: 1; mode=block`, plus `Strict-Transport-Security` and `http://` -> `https://` 301 redirect when `ENVIRONMENT=production`.

---

## 26. AI/ML Implementation

Khojbeen.ai implements a **deterministic, CPU-friendly, multi-modal retrieval pipeline** across three backend modules (`matcher.py`, `semantic_matcher.py`, `image_matcher.py`) plus a **TF-IDF Knowledge-Base Assistant** (`chatbot.py`).

> **Implementation Note:** Both `semantic_matcher.py` and `image_matcher.py` include optional lazy-import hooks for `sentence_transformers` (`paraphrase-multilingual-MiniLM-L12-v2` and `clip-ViT-B-32`). Because `sentence-transformers` and `torch` are **not** in `backend/requirements.txt`, the standard deployment executes the built-in lightweight vectorizers described below.

### 26.1 Hybrid Text Similarity (`compute_item_text_score`)
1. **Lexical & Synonym TF-IDF Score (`tfidf_score`)**:
   - `clean_text()` lowercases input, applies 13 regex rules in `SYNONYM_MAP` (e.g., mapping `water flask`, `sipper`, `thermos`, `milton` -> `bottle`; `spectacles`, `specs`, `sunglasses` -> `glasses`; `earbuds`, `airpods`, `headphones` -> `earphones`), strips punctuation while keeping Unicode/Indic scripts, and removes `STOP_WORDS`.
   - `compute_tfidf_similarity()` computes `0.4 * cosine_similarity(TfidfVectorizer([clean1, clean2])) + 0.6 * overlap_coefficient`.
   - Title, description, and combined strings are evaluated: `tfidf_score = max(0.6 * title_sim + 0.4 * desc_sim, full_sim)`.
2. **Cross-Lingual Dense Semantic Vector (`semantic_score`)**:
   - `normalize_multilingual_tokens()` maps over 60 Hindi (Devanagari), Hinglish (romanized Hindi), and English tokens (`HINGLISH_HINDI_ENGLISH_MAP`) into canonical tokens (e.g., `"काला"` / `"kala"` -> `"black"`, `"बोतल"` / `"botal"` -> `"water_bottle"`, `"चश्मा"` / `"chashma"` -> `"glasses"`).
   - `extract_dense_semantic_vector()` builds an L2-normalized **128-dimensional** vector: indices `0–63` accumulate concept hashes (weight `2.0` for canonical concepts, `1.0` otherwise), and indices `64–127` accumulate character 3-gram subword hashes (weight `0.5`). Vectors are precomputed and stored in `items.text_embedding`.
   - Cosine similarity yields `semantic_score`.
3. **Blended Text Score**:
   $$\text{text\_score} = \text{clip}\big(0.4 \times \text{tfidf\_score} + 0.6 \times \text{semantic\_score},\; 0,\; 1\big)$$

### 26.2 Perceptual Visual Similarity (`image_matcher.py`)
- `extract_perceptual_feature_vector()` produces an L2-normalized **128-dimensional** image descriptor stored in `items.image_embedding`:
  - **64 dims:** 3D RGB color histogram (`4 × 4 × 4` bins on a `64 × 64` resized RGB image).
  - **64 dims:** Spatial luminance grid (`8 × 8` grayscale pixel values).
- `compute_image_similarity()` computes cosine similarity (`0.0–1.0`) when both items have images.

### 26.3 Composite Match Scoring (`calculate_match`)
- **Category Score (`cat_score`)**: `1.0` if identical category (case-insensitive), else `0.0`.
- **Location Score (`loc_score`)**: `1.0` for exact location match; `0.5` if both belong to the same `LOCATION_ZONES` group (`Study Zone`, `Academic Zone`, `Central Zone`, `Recreation Zone`); `0.0` otherwise.
- **Date Score (`date_score`)**: `1.0` if found `0–1` days after lost; linear decay `1.0 - (delta_days - 1) / 13.0` over days `2–14`; `0.5` if `delta_days == -1`; `0.0` otherwise.
- **Composite Formula**:
  $$\text{meta\_composite} = 100 \times (0.50 \cdot \text{text\_score} + 0.20 \cdot \text{cat\_score} + 0.15 \cdot \text{loc\_score} + 0.15 \cdot \text{date\_score})$$
  - If both items have visual embeddings:
    $$\text{final\_score} = 0.60 \times \text{meta\_composite} + 0.40 \times (\text{image\_sim} \times 100)$$
  - Otherwise: $\text{final\_score} = \text{meta\_composite}$.
- **Thresholds & Labels**:
  - Match creation (`items.py`): Top 6 candidates with `score >= 25.0` are saved to `matches`; `score >= 40.0` flips item status to `matched`; `score >= 65.0` (`MATCH_NOTIFICATION_THRESHOLD`) triggers in-app and email alerts.
  - Labels: `calculate_match` uses `High` (`>=70`), `Medium` (`40–69.9`), `Low` (`<40`); Admin Matches UI uses verdicts `Strong` (`>=80`), `Possible` (`50–79.9`), `Weak` (`<50`).

### 26.4 Conversational Chatbot (`chatbot.py`)
- Pre-vectorizes 20 `KNOWLEDGE_BASE` topics using `TfidfVectorizer` (`min_df=1`).
- Detects language via Unicode block regexes (`ur`, `bn`, `ta`, `te`, `gu`, `pa`, `hi`) and a Hinglish keyword list, applies intent priority rules + cosine similarity, and returns structured replies with follow-up suggestions.

---

## 27. Third-Party Integrations

| Service / Library | Integration File | Purpose | Fallback / Configuration Behavior |
| :--- | :--- | :--- | :--- |
| **Cloudflare Turnstile** | `backend/app/services/turnstile.py`, `frontend/src/components/Turnstile.jsx` | Server-side anti-bot verification via `siteverify` API | Passes automatically with test keys/tokens or when `ENVIRONMENT=development`. Frontend currently uses test token silently. |
| **SMTP Email Server** | `backend/app/services/notifications.py` | Background HTML/plain emails on matches, QR scans, and password resets | Logs `[Mock SMTP / Config Empty]` safely if `SMTP_HOST` / `SMTP_USER` are unset. |
| **Fast2SMS / Twilio** | `backend/app/services/sms.py` | SMS alerts to registered student mobiles on QR tag scans | Uses `FAST2SMS_API_KEY` or `TWILIO_*` env vars via `urllib.request`; logs `[Mock SMS]` if unconfigured. |
| **Web Speech API** | `frontend/src/components/ChatAssistant.jsx` | Browser speech-to-text microphone input in 9 Indian locales | Shows browser-unsupported alert if `SpeechRecognition` is unavailable. |
| **Plausible Analytics** | `frontend/src/lib/analytics.js` | Privacy-first pageviews & events gated by cookie consent | Calls `window.plausible` if loaded; logs to console otherwise. |
| **Google Fonts & Unsplash** | `frontend/index.html`, `backend/app/seed.py` | Inter, Plus Jakarta Sans, Noto Sans Indic/Urdu fonts; demo campus/faculty avatars | System font fallbacks defined in `tailwind.config.js`. |

---

## 28. Folder and Project Structure

```text
Khojbeen.ai/
├── README.md                          # Master technical & academic documentation
├── package.json                       # Root workspace scripts (concurrently dev/build/lint)
├── Dockerfile                         # Multi-stage unified container (Node 20 + Python 3.11)
├── docker-compose.yml                 # Docker Compose service mapping port 8000 & volumes
├── start-dev.bat                      # Windows 1-click launcher for backend + frontend
├── test_chatbot_kb.py                 # 39-query multilingual chatbot KB verification script
├── test_full_web.py                   # Live HTTP end-to-end integration test script
├── audit_translations.py              # Locale JSON key parity checker across 9 languages
├── sync_locales.py / sync_*.py        # Helper synchronization scripts
├── files/                             # Project planning & spec docs (prd.md, architecture.md, etc.)
├── backend/
│   ├── Dockerfile                     # Standalone backend container
│   ├── Procfile                       # Process command for Render / Railway
│   ├── requirements.txt               # Python dependencies
│   ├── pytest.ini                     # Pytest configuration
│   ├── .env.example                   # Backend environment variable template
│   ├── generate_assets.py             # Generates favicon.ico, apple-touch-icon.png, og-image.png
│   ├── test_multilingual_semantic.py  # Cross-lingual Hindi/Hinglish/English similarity demo
│   ├── app/
│   │   ├── main.py                    # FastAPI app, middleware, router registration, SPA mount
│   │   ├── config.py                  # Pydantic Settings & scoring/SMTP configuration
│   │   ├── db.py                      # SQLAlchemy engine, SessionLocal, run_migrations()
│   │   ├── models.py                  # 12 SQLAlchemy ORM models
│   │   ├── schemas.py                 # Pydantic request/response contracts & validators
│   │   ├── seed.py                    # Startup auto-seeder (3 campuses, 5 admins, 4 students, 24 items)
│   │   ├── routers/
│   │   │   ├── admin.py               # College Admin dashboard, matches, claims, inquiries, settings
│   │   │   ├── auth.py                # Admin JWT login & role dependency guards
│   │   │   ├── campuses.py            # Public & admin campus listing/creation
│   │   │   ├── chat.py                # Chatbot REST endpoint
│   │   │   ├── claims.py              # Public ownership claim submission
│   │   │   ├── faculty.py             # Public directory & admin CRUD for coordinators
│   │   │   ├── items.py               # Lost/found CRUD, paginated search, cross-college inquiries
│   │   │   ├── matches.py             # On-demand ranked item matches
│   │   │   ├── notifications.py       # In-app notifications & unread counts
│   │   │   ├── qr_tags.py             # Legacy /api/my-items & /api/public/tag routes
│   │   │   ├── students.py            # Student auth, Tag My Item, QR scan 3-opt flow, handover OTP
│   │   │   └── super_admin.py         # Global stats, college & admin management
│   │   └── services/
│   │       ├── chatbot.py             # TF-IDF 20-topic multilingual assistant
│   │       ├── image_matcher.py       # Perceptual 128-dim RGB + spatial image feature extractor
│   │       ├── images.py              # Pillow WebP compression & thumbnail generator
│   │       ├── matcher.py             # Hybrid multi-factor matching & scoring engine
│   │       ├── notifications.py       # DB notifications & background SMTP mailer
│   │       ├── semantic_matcher.py    # Multilingual Hinglish/Hindi/English dense vectorizer
│   │       ├── sms.py                 # Fast2SMS & Twilio SMS gateway service
│   │       └── turnstile.py           # Cloudflare Turnstile server verification
│   └── tests/
│       ├── test_admin_matches.py      # Super/College admin match scoping & verdict tests
│       ├── test_api.py                # Health, privacy, auth, QR tagging, federation & chat tests
│       ├── test_chatbot_kb.py         # Pytest suite for 34 EN/HI/Hinglish KB queries
│       ├── test_finder_response_and_handover.py # Option A/B/C & 4-digit handover OTP tests
│       └── test_matcher.py            # Synonym normalization, bottle match & date decay unit tests
└── frontend/
    ├── package.json                   # React 19, Vite 8, Tailwind 3, i18next, html5-qrcode
    ├── vite.config.js                 # Dev server (:5173) & proxy (/api, /uploads -> :8000)
    ├── tailwind.config.js             # Brand tokens, dark mode ('class'), Noto font stacks
    ├── Dockerfile & nginx.conf        # Nginx container & reverse proxy config
    ├── vercel.json                    # Vercel SPA rewrite rules
    ├── .env.example                   # Public frontend env vars
    ├── index.html                     # Root HTML with pre-render theme script & Google Fonts
    ├── public/                        # Favicons, logos, mascot images, robots.txt, sitemap.xml
    └── src/
        ├── App.jsx & main.jsx         # Router, MainLayout shell, i18n bootstrap
        ├── index.css                  # Tailwind directives, CSS variables, glass-panel, scrollbars
        ├── data/faqs.js               # Categorized FAQ dataset
        ├── i18n/
        │   ├── index.js               # 9-language config + automatic Urdu RTL switching
        │   └── locales/*.json         # en, hi, bn, ta, te, mr, gu, pa, ur translation files
        ├── lib/
        │   ├── api.js                 # Centralized REST client & ApiError parser
        │   ├── validators.js          # Client-side form validation & category/location constants
        │   └── analytics.js           # Consent-gated Plausible analytics wrapper
        ├── components/                # Navbar, Sidebar, Footer, ChatAssistant, SearchMascot,
        │                              # CameraCaptureModal, MatchReviewModal, ItemCard, MatchCard,
        │                              # ScoreBadge, StatusBadge, CampusSelector, NotificationBell,
        │                              # LanguageSwitcher, ThemeToggle, LandingSplash, CookieBanner,
        │                              # FormField, ScrollProgressBar, SEO, Toast, Turnstile
        └── pages/                     # Home, ReportLost, ReportFound, Search, ScanQR, ItemDetail,
                                       # ItemTagPublic, ClaimForm, FacultyCoordinators, FAQ,
                                       # StudentLogin, StudentDashboard, MyItems, AdminLogin,
                                       # AdminDashboard, SuperAdminDashboard, Privacy, Terms, NotFound
```

---

## 29. Installation and Setup Guide

### Prerequisites
- **Python:** `3.11+`
- **Node.js & npm:** `Node 20+` and `npm`
- **Git** (optional, for cloning)

### Step-by-Step Local Setup

1. **Install Root Tooling (Optional, for unified `npm run dev`)**:
   ```powershell
   npm install
   ```

2. **Backend Setup**:
   ```powershell
   cd backend
   python -m venv venv
   venv\Scripts\activate
   pip install -r requirements.txt
   copy .env.example .env
   ```
   *(Optional)* Seed or reset the SQLite database manually (note: `main.py` also executes `ensure_seed_data()` automatically on startup if tables are empty):
   ```powershell
   python -m app.seed
   ```

3. **Frontend Setup**:
   ```powershell
   cd ..\frontend
   npm install
   copy .env.example .env
   ```

---

## 30. Environment Variables Configuration

### Backend (`backend/.env`)

| Variable | Default / Example | Required | Description |
| :--- | :--- | :--- | :--- |
| `SECRET_KEY` | `dev-super-secret-key-...` | **Yes (Prod)** | Secret key for HS256 JWT signing (min 32 chars in production). |
| `ADMIN_USERNAME` | `admin` | Optional | Legacy admin username reference in config. |
| `ADMIN_PASSWORD_HASH` | `$2b$12$...` | Optional | Bcrypt password hash reference in config. |
| `TURNSTILE_SECRET` | `1x0000000000000000000000000000000AA` | Optional | Cloudflare Turnstile secret key (default is Cloudflare's always-pass test key). |
| `DB_URL` | `sqlite:///./khojbeen.db` | Yes | SQLAlchemy connection string (use `postgresql://...` in production). |
| `FRONTEND_URL` | `http://localhost:5173` | Yes | Allowed CORS origin and base URL embedded inside QR codes and emails. |
| `ENVIRONMENT` | `development` | Yes | `development` or `production` (enables HTTPS redirect & HSTS in production). |
| `UPLOAD_DIR` | `backend/uploads` | Optional | Filesystem path for uploaded WebP images and thumbnails. |
| `TEXT_WEIGHT` / `IMAGE_WEIGHT` | `0.6` / `0.4` | Optional | Weight split between metadata/text composite and visual similarity. |
| `TFIDF_TEXT_WEIGHT` / `SEMANTIC_TEXT_WEIGHT` | `0.4` / `0.6` | Optional | Weight split within text similarity scoring. |
| `MATCH_NOTIFICATION_THRESHOLD` | `65.0` | Optional | Minimum percentage score (`0–100`) to trigger match notifications. |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD`, `SMTP_FROM`, `SMTP_TLS` | `""`, `587`, `""`, `""`, `noreply@khojbeen.ai`, `True` | Optional | SMTP settings for background email alerts. |
| `FAST2SMS_API_KEY` | `""` | Optional | Indian SMS gateway key (`backend/app/services/sms.py`). |
| `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_PHONE_NUMBER` | `""` | Optional | Twilio SMS gateway credentials (`backend/app/services/sms.py`). |

### Frontend (`frontend/.env`)

| Variable | Default / Example | Description |
| :--- | :--- | :--- |
| `VITE_API_URL` | `http://localhost:8000` (or empty `""` when proxied/same-origin) | Base URL for backend REST requests in `frontend/src/lib/api.js`. |
| `VITE_TURNSTILE_SITE_KEY` | `1x00000000000000000000AA` | Public Cloudflare Turnstile site key. |

---

## 31. How to Run the Project

### Option A: Windows 1-Click Batch Script
```powershell
.\start-dev.bat
```
Starts FastAPI (`http://localhost:8000`) and Vite (`http://localhost:5173`) in separate terminal windows.

### Option B: Unified Root Script (`concurrently`)
```powershell
npm run dev
```

### Option C: Manual Two-Terminal Run
- **Terminal 1 (Backend):**
  ```powershell
  cd backend
  venv\Scripts\activate
  uvicorn app.main:app --reload --port 8000
  ```
- **Terminal 2 (Frontend):**
  ```powershell
  cd frontend
  npm run dev
  ```

### Access URLs & Seeded Evaluation Accounts
- **Frontend App:** `http://localhost:5173`
- **Swagger API Docs:** `http://localhost:8000/docs`
- **Health Check:** `http://localhost:8000/api/health`

**Seeded Demo Accounts (`backend/app/seed.py`):**

| Role | Identifier / Username | Password | Campus Scope |
| :--- | :--- | :--- | :--- |
| **Super Admin** | `superadmin` | `SuperAdmin@12345` | All Campuses (`/super-admin`) |
| **College Admin 1** | `campus_admin1` | `Admin@12345` | Jagran Main Campus (Kanpur) (`/admin`) |
| **College Admin 2** | `campus_admin2` | `Admin@12345` | Jagran City Campus (Civil Lines) (`/admin`) |
| **College Admin 3** | `campus_admin3` | `Admin@12345` | Jagran Institute of Management (`/admin`) |
| **Legacy Admin** | `admin` | `admin123` | Jagran Main Campus (`/admin`) |
| **Student 1** | `aarav.sharma@campus.edu` | `Student@12345` | Jagran Main Campus (`/dashboard`) |
| **Student 2** | `priya.v@campus.edu` | `Student@12345` | Jagran Main Campus (`/dashboard`) |
| **Student 3** | `student.city@jagran.edu` | `Student@12345` | Jagran City Campus (`/dashboard`) |
| **Student 4** | `student.jim@jagran.edu` | `Student@12345` | JIM South City (`/dashboard`) |

---

## 32. Deployment Process

1. **Unified Full-Stack Container (`Dockerfile` & `docker-compose.yml`)**:
   - Stage 1 (`node:20-alpine`) builds `frontend/dist`.
   - Stage 2 (`python:3.11-slim`) installs `backend/requirements.txt`, copies `backend/` and `frontend/dist`, creates upload directories, and runs:
     ```bash
     uvicorn app.main:app --host 0.0.0.0 --port ${PORT:-8000}
     ```
   - `main.py` automatically serves `/assets` and SPA routes from `frontend/dist` alongside `/api/*` and `/uploads/*`.
   - Run locally with Docker Compose (persists `./backend/uploads` and `./backend/khojbeen.db`):
     ```bash
     docker compose up --build -d
     ```
2. **Split Cloud Deployment (Render/Railway + Vercel/Nginx)**:
   - **Backend (`backend/Dockerfile` or `backend/Procfile`):** Deploy to Render/Railway using `uvicorn app.main:app --host 0.0.0.0 --port $PORT`. Configure `ENVIRONMENT=production`, a strong `SECRET_KEY`, PostgreSQL `DB_URL`, and `FRONTEND_URL`.
   - **Frontend (`frontend/vercel.json` or `frontend/Dockerfile` + `nginx.conf`):** Deploy `frontend/` to Vercel (with `vercel.json` SPA rewrites and `VITE_API_URL` set to the backend HTTPS URL) or via the Nginx image (`nginx.conf` proxies `/api/` and `/uploads/` to `http://backend:8000`).

---

## 33. Testing and Validation

### Verification Observed in Current Workspace
- **Frontend Production Build (`npm --prefix frontend run build`):** Executed and passed (`exit code 0`, Vite `v8.3.2`, `1992` modules transformed in `4.26s`, generating `dist/index.html`, `dist/assets/index-*.css`, and `dist/assets/index-*.js` with a standard Vite bundle-size notice on the `1,340.35 kB` JS chunk).

### Existing Automated Test Suites in Repository
*(The following test suites exist in the codebase; backend Python test execution in this OneDrive workspace timed out during collection and was not completed in this documentation pass, so their pass/fail status is **Not Verified in This Session**.)*

| Test File | Scope & Coverage | Command |
| :--- | :--- | :--- |
| `backend/tests/test_api.py` | Health check, item creation & zero-PII checks, admin auth/dashboard, multilingual chat, faculty CRUD, notifications, legacy QR flow, student `Tag My Item` lifecycle, and multi-campus scoping/cross-college inquiries. | `backend\venv\Scripts\pytest.exe backend\tests -v` |
| `backend/tests/test_matcher.py` | Synonym normalization, bottle similarity, weighted composite match calculation, category mismatch, and 14-day date decay. | `backend\venv\Scripts\pytest.exe backend\tests\test_matcher.py -v` |
| `backend/tests/test_admin_matches.py` | Super Admin global match access, `college_admin` campus isolation, match detail verdict (`Strong`), and item match lookup. | `backend\venv\Scripts\pytest.exe backend\tests\test_admin_matches.py -v` |
| `backend/tests/test_finder_response_and_handover.py` | Public scan zero-PII verification, Finder Options A/B/C validation, claim approval 4-digit OTP generation, wrong-code rejection, and successful handover recovery. | `backend\venv\Scripts\pytest.exe backend\tests\test_finder_response_and_handover.py -v` |
| `backend/tests/test_chatbot_kb.py` | 34 English, Hindi, and Hinglish knowledge-base intent tests. | `backend\venv\Scripts\pytest.exe backend\tests\test_chatbot_kb.py -v` |
| `test_chatbot_kb.py` (root) | Standalone 39-query EN/HI/Hinglish KB evaluation script. | `python test_chatbot_kb.py` |
| `backend/test_multilingual_semantic.py` | 12 cross-lingual Hinglish/Hindi/English semantic similarity checks. | `python backend\test_multilingual_semantic.py` |
| `test_full_web.py` | 18 live HTTP end-to-end checks against `http://localhost:5173`. | `python test_full_web.py` |
| `audit_translations.py` | Translation key parity check across all 9 `frontend/src/i18n/locales/*.json` files. | `python audit_translations.py` |

---

## 34. Limitations of the Project

1. **Lightweight Fallback AI Models in Default Dependencies:** `sentence-transformers` and `torch` are not listed in `backend/requirements.txt`, so default deployments use deterministic concept/3-gram hashing and `64+64` RGB/luminance perceptual histograms rather than deep transformer/CLIP neural embeddings.
2. **Chatbot Knowledge Base Partial Language Answers:** While UI localization spans 9 languages (`en`, `hi`, `bn`, `ta`, `te`, `mr`, `gu`, `pa`, `ur`), `KNOWLEDGE_BASE` replies in `chatbot.py` are authored in `en`, `hi`, and `hinglish` (other detected languages fall back to `hinglish`/`en`).
3. **Simulated Turnstile Frontend Widget:** `frontend/src/components/Turnstile.jsx` returns Cloudflare's dummy test token (`1x00000000000000000000AA`) rather than rendering the live Cloudflare Turnstile challenge script.
4. **Placeholder Password Reset & Incomplete Disabled-Student Login Check:** `/api/students/forgot-password` generates a `?reset=mock_token` URL without a persisted reset-token table, and `student_login` does not yet block accounts where `User.is_disabled == True`.
5. **Unauthenticated Notification Endpoints & In-Memory Scan Limiter:** `/api/notifications*` endpoints do not enforce JWT authentication, and `scan_rate_limits` in `students.py` is stored in-memory per process (not shared across multiple Uvicorn workers).
6. **Partially Wired Claim Secret-Question & Receipt Fields:** `Claim` model and `AdminMatchPair` support `secret_question`, `claimant_answer`, and `proof_image`, but `ClaimForm.jsx` and `POST /api/claims` currently submit only `claimant_name`, `claimant_contact`, and `proof_text`.
7. **Static Home Counters & Single-Chunk Frontend Bundle:** `Home.jsx` displays static demo counters (`24+`, `23+`, `18+`, `96%`) rather than live database totals, and `vite build` emits a chunk-size warning (`1,340.35 kB`) because routes are eagerly imported in `App.jsx`.

---

## 35. Future Enhancements

1. **Full Deep Semantic & Visual Embeddings (Production ML):** Package `sentence-transformers` (`paraphrase-multilingual-MiniLM-L12-v2` and `clip-ViT-B-32`) with pgvector/FAISS indexing for large multi-university item catalogs.
2. **Complete 9-Language Chatbot KB & Live Turnstile Widget:** Expand `KNOWLEDGE_BASE` responses natively into Bengali, Tamil, Telugu, Marathi, Gujarati, Punjabi, and Urdu, and mount the live Cloudflare Turnstile widget using `VITE_TURNSTILE_SITE_KEY`.
3. **Tokenized Password Reset & Authenticated Notifications:** Add expiring cryptographic reset tokens, check `User.is_disabled` during student login, protect `/api/notifications` with JWT auth, and back rate limiters with Redis.
4. **Secret-Question & Receipt Proof Upload in Claims:** Wire `secret_question`, `claimant_answer`, and `proof_image` upload into `ClaimForm.jsx` and `POST /api/claims`.
5. **Route-Level Code Splitting & Live Home Telemetry:** Use `React.lazy()` / `Suspense` in `App.jsx` to reduce initial JS bundle size and fetch live campus recovery statistics for `Home.jsx`.
6. **BLE / RFID Tagging & Automated Escalation:** Integrate campus smart-card/NFC scanning and automated archival policies for unclaimed items.

---

## 36. Expected Outcomes

1. **Higher Item Recovery Rates:** Automated synonym-aware, cross-lingual, and visual matching surfaces relevant matches immediately, reducing unresolved lost reports.
2. **Proactive Student Adoption:** Pre-emptive QR smart tagging shifts campus behavior from reactive reporting to preventive asset protection.
3. **Zero Public Privacy Incidents:** Eliminating public contact details on lost/found listings and QR stickers protects student safety while preserving fast owner notification.
4. **Reduced Administrative Overhead:** College Admins resolve claims faster using explainable match breakdowns, keyword highlighting, and OTP-verified handovers.
5. **Scalable Multi-Campus Governance:** Institutions can onboard new campuses via Super Admin controls without code modifications, maintaining tenant isolation alongside opt-in federated search.

---

## 37. Conclusion

**Khojbeen.ai 2.0** demonstrates a complete, production-structured approach to solving multi-campus lost-and-found management. By combining a decoupled **React 19 + Vite + Tailwind** frontend with a **FastAPI + SQLAlchemy** backend, the project unifies hybrid NLP/perceptual matching, pre-emptive QR smart tagging, a privacy-safe 3-option finder portal, 4-digit OTP handover verification, 9-language accessibility (with Urdu RTL), and strict multi-tenant campus isolation. Every core user journey—from pre-tagging a belonging and scanning a QR code to federated cross-campus inquiry and verified desk handover—is implemented and inspectable in the repository, establishing a strong foundation for institutional deployment and future AI/infrastructure scaling.

---

## 38. References and Resources

- **FastAPI Documentation:** https://fastapi.tiangolo.com/
- **SQLAlchemy 2.0 ORM Documentation:** https://docs.sqlalchemy.org/en/20/
- **Pydantic v2 & Pydantic Settings:** https://docs.pydantic.dev/latest/
- **scikit-learn (`TfidfVectorizer` & `cosine_similarity`):** https://scikit-learn.org/stable/modules/feature_extraction.html
- **Pillow (Python Imaging Library) WebP & Resampling:** https://pillow.readthedocs.io/en/stable/
- **React 19 & React Router v7 Documentation:** https://react.dev/ | https://reactrouter.com/
- **Vite Build Tool:** https://vite.dev/
- **Tailwind CSS v3:** https://tailwindcss.com/docs
- **i18next & react-i18next:** https://www.i18next.com/ | https://react.i18next.com/
- **html5-qrcode & qrcode.react:** https://github.com/mebjas/html5-qrcode | https://github.com/zpao/qrcode.react
- **Cloudflare Turnstile Docs:** https://developers.cloudflare.com/turnstile/
- **Internal Project Specifications:** [files/prd.md](files/prd.md), [files/architecture.md](files/architecture.md), [files/phases.md](files/phases.md)
