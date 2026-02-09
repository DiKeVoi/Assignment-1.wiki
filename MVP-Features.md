# 4. MVP Features

## 4.1 Purpose of the MVP

The Minimum Viable Product (MVP) of **Đi Ké Với!** aims to validate the feasibility and usefulness of a peer-to-peer, student-only ride-sharing solution within the VNU-HCM campus area. The primary goal of the MVP is to enable students to efficiently find, coordinate, and confirm shared rides for short and routine commutes, while minimizing development complexity.

Rather than providing a fully featured transportation platform, the MVP focuses on delivering a complete and usable ride-sharing flow that addresses the core pain points of overcrowded public transportation and high daily commuting costs for students.

---

## 4.2 MVP Scope Definition

### 4.2.1 In-scope Features

The MVP supports a single end-to-end ride-sharing cycle, including:

- Creating ride requests or ride offers  
- Matching users based on route and time  
- Communicating to coordinate ride details  
- Confirming ride agreements between users  

These features are sufficient to validate user demand and behavior within the target student community.

---

### 4.2.2 Out-of-scope Features

The following features are intentionally excluded from the MVP to maintain focus and reduce development effort:

- In-app payments or digital wallets  
- User ratings and review systems  
- Reporting systems  
- Live GPS tracking  
- Advanced notification systems  
- Administrative dashboards or moderation tools  

These features may be considered in later iterations once the core concept has been validated.

---

## 4.3 Core MVP Features

### 4.3.1 Ride Request & Ride Offer

This feature forms the foundation of the platform and enables transportation supply and demand to be represented digitally.

Students can create structured ride requests or ride offers by specifying pickup area, destination, departure time, and available seats. This allows users to clearly express their commuting needs or availability.

---

### 4.3.2 Route & Time Matching

This feature represents the core value proposition of the application and directly differentiates it from informal ride coordination methods.

The application suggests potential matches based on similar or nearby routes and overlapping departure times. When no exact match is available, users are shown partially overlapping or nearby routes.

---

### 4.3.3 In-App Communication

Effective communication is essential to transform a suggested match into a real-world shared ride.

Matched users can communicate through in-app text messaging to coordinate pickup details and discuss cost-sharing arrangements. Conversation history is retained to support continuity and clarity during coordination.

---

### 4.3.4 Basic User Profiles & Student Verification

This feature establishes a minimum level of trust and safety without introducing complex moderation mechanisms.

Users have basic profiles including name, university affiliation, and optional profile photo. Registration is restricted to verified student email domains to ensure a trusted, student-only environment.

---

### 4.3.5 Ride Confirmation

Ride confirmation provides closure to the matching process and ensures clarity and coordination between participants.

After communication, both users can mutually confirm the ride agreement, marking the ride as finalized and preventing duplicate or conflicting arrangements.

---

## 4.4 Foundational MVP Requirements

In addition to core features, the MVP includes foundational requirements necessary for system functionality and security:

- Student sign-up using university email verification  
- Secure login and logout  
- Basic account session management  

These features are considered enabling components rather than value-differentiating features.

---

## 4.5 Impact–Effort Matrix

**Impact–Effort Matrix reference:**  
[View Impact–Effort Matrix on Figma](https://www.figma.com/board/ADnxDe4VYV52vRKS6o3fVT/Impact-Effort-Matrix---Mobile-App-Development)

The features selected for the first release of **Đi Ké Với!** were prioritized using an Impact–Effort Matrix to ensure that the MVP delivers maximum user value while remaining feasible within limited development time. Features positioned in the high-impact quadrant were prioritized because they directly enable the core ride-sharing experience and address the primary pain points of student commuting.

---

### 4.5.1 Ride Request & Ride Offer

This feature is categorized as **high impact and medium effort**. It is essential because it allows users to explicitly express transportation demand and availability, forming the foundation of the platform. Without the ability to create ride requests and offers, no interaction between users is possible. The required development effort remains manageable, making it suitable for inclusion in the first release.

---

### 4.5.2 Route & Time Matching

Route and time matching is classified as **high impact and high effort**, but it remains critical for the MVP. This feature transforms raw ride requests and offers into meaningful connections by reducing manual searching and coordination effort. Without matching functionality, the platform would function merely as a notice board rather than a practical mobility solution.

---

### 4.5.3 In-App Communication

In-app communication falls into the **high impact and low effort** category. It enables users to coordinate pickup locations, departure times, and cost sharing, which are necessary steps to convert a suggested match into a real-world ride. Due to its strong value-to-effort ratio, this feature is critical for the MVP.

---

### 4.5.4 Basic User Profiles & Student Verification

This feature is considered **high impact and low effort**. While it does not directly enable ride sharing, it plays a crucial supporting role by establishing trust and safety within a peer-to-peer environment. Restricting access to verified students and displaying basic profile information increases user confidence, particularly for first-time users.

---

### 4.5.5 Ride Confirmation

Ride confirmation is categorized as **high impact and low effort**. It provides a clear conclusion to the ride-sharing flow by allowing both parties to mutually agree on the ride arrangement. This prevents duplicate matches and confusion, improving coordination and overall user experience.

---

### 4.5.6 Excluded Features (Post-MVP)

Features such as in-app payments, ratings and reviews, and live GPS tracking were assessed as **high effort relative to their immediate impact** on MVP validation. While valuable in later stages, these features are not essential for validating the core ride-sharing concept and were therefore deferred to future iterations.

---

## 4.6 MVP Feature Justification Summary

The selected MVP features collectively enable a complete and realistic ride-sharing experience for students while avoiding unnecessary complexity. By focusing on essential coordination, trust, and matching functionalities, the MVP allows early validation of user behavior and platform usefulness before expanding into advanced features.

---

## 4.7 Mapping MVP Features to Product Backlog (Scrum Alignment)

Each MVP feature will be translated into epics and product backlog items (PBIs) within the Scrum framework. These backlog items will be prioritized in the Product Backlog and selected during Sprint Planning to support incremental and iterative development.

This approach ensures transparency, adaptability, and continuous feedback throughout the development process.
