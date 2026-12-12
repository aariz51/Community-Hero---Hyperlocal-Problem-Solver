# CivicPulse - Report. Verify. Resolve. Together.

**Vibe2Ship Hackathon (CodingNinjas x Google for Developers)**  
**Problem Statement 2 - Community Hero: Hyperlocal Problem Solver**  
**Team:** Aariz Rasheed

**Live app:** https://civicpulse-vibe2ship.web.app  
**Demo video:** https://youtu.be/4MNCGwz2ZZg  
**GitHub repository:** https://github.com/aariz51/Community-Hero---Hyperlocal-Problem-Solver

---

## 1. Executive Summary

CivicPulse is an AI-powered civic issue reporting platform that turns one citizen photo into a verified, routed, and trackable municipal report.

Instead of asking citizens to identify the department, write a complaint, judge severity, or check if someone already reported the same problem, CivicPulse runs a six-tool Gemini-powered Civic Agent:

1. It inspects the photo and rejects non-civic spam.
2. It categorizes the issue and rates severity.
3. It captures and reverse-geocodes location.
4. It detects nearby duplicate reports.
5. It routes the issue to the right department with an SLA.
6. It drafts the official complaint and predicts escalation risk.

The platform then closes the loop with before/after AI verification: when someone claims a fix is complete, Gemini Vision compares the original issue photo with the after-photo before the status becomes **Verified Fixed**.

The result is not just a complaint form. CivicPulse is a complete report-to-resolution workflow for citizens, communities, and local authorities.

---

## 2. Problem Statement

Local civic issues are common, but the reporting loop is broken.

Citizens often see potholes, water leaks, broken streetlights, garbage, drainage issues, or fallen trees, but they do not know which department owns the issue, what details to include, or whether someone else already reported it. Municipal teams receive unstructured reports, duplicate complaints, inconsistent severity labels, and little trustworthy evidence that a marked fix was actually completed.

This creates four failures:

| Failure | What happens today | Why it matters |
|---|---|---|
| High reporting friction | Citizens must write descriptions, choose categories, and identify departments manually. | Many issues are never reported. |
| Duplicate reports | Multiple citizens report the same issue separately. | Authorities waste time triaging repeated complaints. |
| Poor prioritization | Reports arrive without consistent severity, location, or risk signals. | Dangerous issues may wait behind lower-impact ones. |
| Weak closure | Issues can be marked resolved without independent verification. | The same problems reappear, and trust drops. |

CivicPulse addresses these failures by making reporting photo-first, AI-assisted, duplicate-aware, department-routed, and community-verified.

---

## 3. Solution Overview

CivicPulse provides three connected experiences:

1. **Citizen reporting:** a citizen signs in with Google, uploads or captures a photo, and runs the Civic Agent. The agent prepares a complete report from the image and location.
2. **Community visibility:** reports appear on a live Google Map with category filters, status filters, and heatmap-style hotspots.
3. **Authority workflow:** officials can view a dashboard, triage by severity and escalation risk, move issues through the status lifecycle, and require AI before/after verification before final closure.

The lifecycle is:

```text
Reported -> Acknowledged -> In Progress -> Resolved -> Verified Fixed
```

The final status is intentionally not just "Resolved." CivicPulse requires evidence that the fix happened.

---

## 4. Key Features

| Feature | Description | Why it matters |
|---|---|---|
| Photo-first reporting | A citizen submits a photo; the agent extracts the report details. | Reduces reporting friction. |
| Gemini Vision validation | The image is checked for genuine civic relevance before submission. | Reduces spam and irrelevant reports. |
| Structured AI output | Gemini returns category, severity, description, confidence, and verification data as JSON. | Keeps the UI and database consistent. |
| Location and reverse geocoding | Browser GPS is converted into a readable address. | Authorities see a usable location, not only coordinates. |
| Duplicate detection | Same-category open reports within 60 meters are treated as duplicates and become verifications/upvotes. | Keeps the municipal queue clean. |
| Department routing | Each category maps to a responsible department and SLA. | Converts a citizen report into an actionable workflow item. |
| Complaint drafting | Gemini drafts a respectful official complaint signed with the user's Google account name. | Helps any citizen file a usable complaint. |
| Escalation prediction | Gemini estimates risk from 0-100 and explains why the issue may worsen. | Helps authorities prioritize harm, not just timestamp. |
| Live issue map | Google Maps shows category-colored report markers and a heatmap toggle. | Makes community problems visible. |
| Authority dashboard | Dashboard shows totals, open reports, resolution rate, verified fixes, triage queue, categories, and hotspots. | Supports operational decision-making. |
| AI fix verification | Gemini compares before/after photos before final closure. | Prevents false resolution. |
| Ask CivicPulse | A Gemini function-calling assistant answers questions about reports, stats, and can open the report flow. | Adds conversational and voice access. |
| Gamification | Citizens earn points and badges for reporting and verifying. | Encourages repeated community participation. |

---

## 5. User Flow

1. The citizen opens CivicPulse and signs in with Google.
2. The citizen taps **Report** and takes or uploads a photo of a civic issue.
3. CivicPulse explains why location is needed and asks for GPS permission.
4. The six-tool Civic Agent runs on screen:
   - Perceive
   - Locate
   - Dedupe
   - Route
   - Draft
   - Predict
5. The user reviews the generated category, severity, description, address, routed department, SLA, risk explanation, and complaint letter.
6. If a nearby duplicate exists, the user is prompted to verify/upvote the existing report instead of creating another one.
7. If it is new, the user submits the report.
8. The report appears in Firestore, the live map, the user's reports, and the authority dashboard.
9. An authority or resolver advances the status through the workflow.
10. When a fix is claimed, a citizen uploads an after-photo.
11. Gemini Vision compares before and after photos.
12. Only a genuine fix becomes **Verified Fixed**.

---

## 6. AI Workflow

The core of CivicPulse is a six-tool Civic Agent built around Gemini 2.5 Flash and deterministic app tools.

| Step | Tool | Input | Output | Implementation detail |
|---|---|---|---|---|
| 1 | Perceive | Uploaded image | `isCivicIssue`, `isGenuine`, category, severity, description, confidence | `/api/classify` calls Gemini 2.5 Flash Vision with a structured JSON schema. |
| 2 | Locate | Browser GPS coordinates | Human-readable address | `/api/geocode` reverse-geocodes latitude/longitude. |
| 3 | Dedupe | Current report category and coordinates | Existing report or no duplicate | Same category, open status, within 60 meters. |
| 4 | Route | Category | Department and SLA | Local routing table maps categories to departments. |
| 5 | Draft | Report fields and reporter name | Formal complaint letter | `/api/draft` uses Gemini 2.5 Flash. |
| 6 | Predict | Category, severity, address, description | `willWorsen`, `riskScore`, `reason` | `/api/predict` uses Gemini reasoning with structured JSON. |

Additional AI capabilities:

| Capability | Description |
|---|---|
| Fix verification | `/api/verify` sends before/after photos to Gemini Vision and returns `resolved`, `confidence`, and `note`. |
| Conversational assistant | `/api/agent` uses Gemini function calling with `find_issues`, `get_stats`, and `start_report`. |
| Voice interface | Browser speech recognition captures questions; speech synthesis reads responses. |

This is agentic because the app does not only ask Gemini for text. It orchestrates multiple tools, validates outputs, acts on tool results, changes the UI path for duplicates, writes to Firestore, and uses function calling to answer questions from live report data.

---

## 7. System Architecture

```mermaid
flowchart LR
  Citizen["Citizen / Authority User"] --> Browser["React + Vite SPA"]
  Browser --> Auth["Firebase Auth - Google Sign-In"]
  Browser --> Maps["Google Maps JavaScript API"]
  Browser --> Firestore["Cloud Firestore"]
  Browser --> API["/api/** HTTPS Function"]
  API --> Gemini["Gemini 2.5 Flash"]
  API --> Geocode["Google Geocoding API"]
  Firestore --> Browser
  API --> Firestore
  Hosting["Firebase Hosting"] --> Browser

  subgraph GoogleCloud["Google Cloud / Firebase"]
    Hosting
    Auth
    Firestore
    API
    Gemini
    Geocode
    Maps
  end
```

### Architecture summary

The frontend is a React + Vite single-page app deployed on Firebase Hosting. Firebase Hosting rewrites `/api/**` requests to a Firebase Functions v2 HTTPS function. Functions v2 runs on Cloud Run infrastructure, so the backend is server-side, scalable, and keeps `GEMINI_API_KEY` out of the browser.

Cloud Firestore stores realtime report and user data. The live map, report detail pages, dashboard, and assistant all subscribe to the same report data, so updates appear immediately across the app.

---

## 8. Technical Stack

| Layer | Technology |
|---|---|
| Frontend | React 18, Vite, React Router |
| AI SDK | `@google/genai` |
| AI model | Gemini 2.5 Flash |
| Backend | Node.js, Express, Firebase Functions v2 HTTPS |
| Hosting | Firebase Hosting |
| Database | Cloud Firestore |
| Authentication | Firebase Authentication with Google provider |
| Maps | Google Maps JavaScript API, Google Geocoding API |
| Media handling | Browser FileReader + canvas compression to JPEG |
| Realtime updates | Firestore `onSnapshot` subscriptions |

---

## 9. API Design

| Endpoint | Method | Purpose | Main response |
|---|---|---|---|
| `/api/classify` | POST | Analyze an uploaded image and classify civic issue validity, type, severity, and description. | `isCivicIssue`, `isGenuine`, `category`, `severity`, `description`, `confidence` |
| `/api/draft` | POST | Draft a formal municipal complaint letter. | `letter` |
| `/api/predict` | POST | Predict escalation risk and explain why the issue may worsen. | `willWorsen`, `riskScore`, `reason` |
| `/api/verify` | POST | Compare before/after photos and decide whether the issue is genuinely fixed. | `resolved`, `confidence`, `note` |
| `/api/geocode` | GET | Convert latitude/longitude into a readable address. | `address` |
| `/api/agent` | POST | Run the conversational CivicPulse assistant with function calling. | `reply`, optional `action` |

All Gemini calls are made server-side. The browser never receives the Gemini API key.

---

## 10. Database Design

### `reports` collection

| Field | Purpose |
|---|---|
| `userId`, `userName` | Reporter identity from Firebase Auth. |
| `photoUrl` | Compressed before-photo data URL for the prototype. |
| `category` | Civic category such as Pothole, Streetlight, Drainage, or Garbage/Waste. |
| `severity` | Low, Medium, High, or Critical. |
| `description` | Gemini-generated actionable description. |
| `confidence` | Gemini classification confidence. |
| `address` | Human-readable location. |
| `geo` | Latitude/longitude used for map display and duplicate detection. |
| `department` | Routed municipal department. |
| `sla` | Expected response SLA in days. |
| `complaintLetter` | AI-drafted formal complaint. |
| `escalationRisk` | 0-100 risk score. |
| `escalationReason` | Gemini explanation for risk score. |
| `status` | Current lifecycle status. |
| `votes`, `voterIds` | Community verification/upvote data. |
| `duplicateOf` | Placeholder for duplicate linkage. |
| `statusHistory` | Timeline of report status changes. |
| `afterPhotoUrl` | Claimed fix photo. |
| `verifyNote`, `verifyConfidence` | Gemini fix-verification result. |
| `createdAt` | Firestore server timestamp. |

### `users` collection

| Field | Purpose |
|---|---|
| `name`, `email`, `photoURL` | Google profile data. |
| `points` | Gamification points. |
| `badges` | Earned civic badges. |
| `reportCount` | Number of submitted reports. |

---

## 11. Google Technologies Used

| Google technology | How CivicPulse uses it |
|---|---|
| Gemini 2.5 Flash | Image classification, structured JSON, complaint drafting, escalation prediction, before/after verification, and function-calling assistant. |
| Google Maps JavaScript API | Interactive live issue map with category markers. |
| Google Geocoding API | Converts GPS coordinates into readable addresses through a server-side endpoint. |
| Firebase Authentication | Google Sign-In and reporter identity. |
| Cloud Firestore | Realtime database for reports, users, votes, statuses, and dashboard data. |
| Firebase Hosting | Public deployment of the React app. |
| Firebase Functions v2 / Cloud Run infrastructure | Secure `/api/**` backend for Gemini and geocoding requests. |
| Google AI Studio | Prompt prototyping during development. |

---

## 12. Security, Privacy, And Abuse Prevention

Security and privacy are central because CivicPulse handles photos, names, and precise locations.

Current safeguards:

1. Gemini API calls happen server-side through `/api/**`; the Gemini key is never exposed to the browser.
2. Google Sign-In is required to create reports, vote, and update reports.
3. The app shows a location rationale before requesting GPS permission.
4. Uploaded images are compressed client-side before API calls and storage.
5. Gemini Vision rejects selfies, memes, indoor photos, and unrelated images before submission.
6. Duplicate detection converts repeat reports into verifications/upvotes instead of noisy new records.

Prototype trade-off:

The current Firestore rules allow public reads and authenticated writes/updates for hackathon demo speed. For production, this should become role-based access control:

| Role | Permissions |
|---|---|
| Citizen | Create reports, verify/upvote, upload after-photo evidence. |
| Authority | Update status, assign department, mark work in progress/resolved. |
| Admin | Manage departments, SLAs, moderation, and abuse handling. |

Production hardening would also move images to Firebase Storage or Cloud Storage, add moderation queues for low-confidence AI results, restrict status transitions, and implement audit logs.

---

## 13. Product Design

CivicPulse is designed around low-friction civic participation:

1. **Photo-first:** the user does not begin with a long form.
2. **Transparent AI:** the six agent steps animate on screen so users can see what the system is doing.
3. **Editable results:** users can correct category, severity, and address before submission.
4. **Map-first visibility:** the community can see issues spatially instead of reading a list.
5. **Operational dashboard:** authorities get a triage queue sorted by severity and escalation risk.
6. **Closure evidence:** the final status requires a before/after verification check.
7. **Voice/chat access:** Ask CivicPulse supports users who prefer natural language.

### Screenshots to include before final submission

Add the following screenshots to the final Google Doc:

1. Landing page or app home with CivicPulse branding.
2. Report screen with uploaded civic issue photo.
3. Live six-step agent pipeline running.
4. Duplicate detection prompt.
5. Live issue map with markers and heatmap.
6. Authority dashboard with triage queue and stats.
7. Issue detail page showing before/after AI verification.
8. Ask CivicPulse conversational assistant.

---

## 14. Business And Impact

### Target users

| User | Need |
|---|---|
| Citizens | Fast, simple reporting with visible follow-up. |
| Municipal teams | Clean, deduplicated, prioritized issue queues. |
| Resident welfare associations and campuses | Lightweight local operations tracking. |
| Civic volunteers | Better transparency and evidence for community action. |

### Impact

CivicPulse can reduce reporting friction, improve municipal triage quality, reduce duplicate complaints, and increase trust by requiring evidence before final closure.

Impact metrics to track:

1. Number of reports submitted.
2. Duplicate reports prevented.
3. Average time from reported to resolved.
4. Percentage of fixes verified by AI.
5. Escalation-risk reduction over time.
6. Department SLA compliance.
7. Citizen participation and repeat reporting.

### Startup potential

CivicPulse could begin as a community/campus/RWA reporting system, then expand into municipal pilots. The wedge is not only complaint collection; it is verified closure, routing, and prioritization.

---

## 15. Challenges Faced

1. **Keeping AI output structured:** Gemini responses needed JSON schemas so the UI could reliably consume classification, prediction, and verification results.
2. **Balancing automation with user control:** the agent generates report data, but users can still edit category, severity, and address before submission.
3. **Avoiding duplicate reports:** the product needed geospatial logic so community energy becomes verification, not noise.
4. **Protecting API keys:** Gemini requests had to move server-side through Firebase Functions v2.
5. **Making "resolved" trustworthy:** a status button alone is not enough, so before/after image verification became part of the workflow.

---

## 16. Trade-offs And Limitations

| Trade-off | Current choice | Production improvement |
|---|---|---|
| Image storage | Compressed image data URL in Firestore for prototype speed. | Use Cloud Storage with signed URLs and retention policies. |
| Permissions | Authenticated users can update reports in prototype. | Add authority roles and strict status-transition rules. |
| Duplicate radius | Same category within 60 meters. | Add image similarity, road segment matching, and manual merge controls. |
| AI verification | Gemini before/after comparison. | Add confidence thresholds, human review for uncertain cases, and audit trails. |
| Analytics | Client-side dashboard aggregation. | Move large-scale analytics to Cloud Functions, BigQuery, or scheduled jobs. |
| Municipal integration | In-app routing table. | Integrate with official ticketing systems and department APIs. |

---

## 17. Lessons Learned

1. Civic reporting is not solved by a form; the hard part is the full loop from evidence to verified closure.
2. AI is most useful here when paired with deterministic tools: maps, geolocation, dedupe logic, routing tables, and Firestore state.
3. Showing the agent pipeline builds user trust because users can see each step complete.
4. Structured JSON makes Gemini outputs safer for production UI flows.
5. Community verification can convert citizens from complaint submitters into quality-control participants.

---

## 18. Future Scope

1. Role-based authority accounts and admin dashboards.
2. Firebase Storage or Cloud Storage for production image handling.
3. Push/email/WhatsApp notifications for status changes.
4. Multilingual complaint drafting and assistant responses.
5. Integration with municipal ticketing APIs.
6. BigQuery analytics for city-level hotspot trends.
7. Vertex AI evaluation pipeline for model-quality monitoring.
8. Image similarity for stronger duplicate detection.
9. Offline-first reporting for low-connectivity areas.
10. Ward-level SLA reports and public accountability dashboards.

---

## 19. References

1. Live app: https://civicpulse-vibe2ship.web.app
2. Demo video: https://youtu.be/4MNCGwz2ZZg
3. GitHub repository: https://github.com/aariz51/Community-Hero---Hyperlocal-Problem-Solver
4. Gemini API: https://ai.google.dev/gemini-api/docs
5. Firebase Authentication: https://firebase.google.com/docs/auth
6. Cloud Firestore: https://firebase.google.com/docs/firestore
7. Firebase Hosting: https://firebase.google.com/docs/hosting
8. Google Maps JavaScript API: https://developers.google.com/maps/documentation/javascript
9. Google Geocoding API: https://developers.google.com/maps/documentation/geocoding

---

## 20. Conclusion

CivicPulse is a practical, Google-native approach to the civic reporting problem. It uses Gemini not as a generic chatbot, but as part of a multi-step civic workflow: perceive, locate, deduplicate, route, draft, predict, and verify.

The strongest idea is the verified closure loop. By requiring before/after AI verification, CivicPulse addresses the trust gap that many reporting systems leave unresolved. Citizens get a low-friction way to report issues, authorities get cleaner and better-prioritized data, and communities get visible proof that local problems are actually fixed.

CivicPulse deserves finals consideration because it combines a real civic pain point, strong Google technology integration, a working end-to-end product, and an AI workflow that directly improves reporting quality, prioritization, and accountability.

