---
marp: true
theme: default
paginate: true
---

# Slide 1: Title Slide
- **Project Title:** Roomio: AI-Powered Property Rental System with Smart Search Capabilities
- **Submitted By:** [Aapka Naam / Team Members ke Naam]
- **Roll Number / PRN:** [Aapka Roll No.]
- **Guided By:** [Professor/Guide ka Naam]
- **College Ka Naam aur Logo**

---

# Slide 2: Table of Contents (Agenda)
- Introduction
- Problem Statement & Objectives
- Literature Survey & Research Gap
- Requirement Analysis
- System Design & Architecture
- Implementation & Technologies Used
- Testing & Maintenance
- Expected Results
- Conclusion

---

# Slide 3: Introduction (Chapter 1.1)
- **What is Roomio?** Roomio is a modern, full-stack web application that seamlessly connects tenants with property owners.
- **Key Highlights:** Features AI-based smart search, role-based access control, dynamic property image galleries, and a reliable rating/review system.

---

# Slide 4: Problem Statement (Chapter 1.2)
- Existing platforms lack intuitive, natural language search capabilities (e.g., "Suggest best PG under 5000 near main campus").
- Tenants struggle to find genuine property information quickly.
- Property owners lack a simplified, guided platform to list and manage multiple properties.

---

# Slide 5: Project Objectives & Scope (Chapter 1.3 & 1.4)
- **Objectives:**
  1. Develop a user-friendly platform for finding rooms/PGs/flats.
  2. Implement an AI text parsing algorithm for 'Smart Search'.
  3. Build an owner subscription model and property review system.
- **Scope limitation:** Currently relies on text-based AI parsing logic and local MySQL database. Online payments are simulated for functional demonstration.

---

# Slide 6: Literature Survey & Research Gap (Chapter 2)
- **Existing Solutions:** 99acres, MagicBricks, NoBroker.
- **Research Gap:** Most platforms depend entirely on strict drop-down filters. Roomio bridges this gap by parsing user's normal conversational prompts to automatically filter budget, location, and room type.

---

# Slide 7: Requirement Analysis (Chapter 3)
- **Functional Requirements:**
  - Role-based Authentication (Owner/Tenant).
  - Add, View, and Delete Properties.
  - Image Gallery Uploads.
  - Leave Ratings & Reviews.
- **Non-Functional Requirements:** Fast page load times, secure encrypted passwords (bcrypt), fully responsive UI (Bootstrap 5).
- **Environment Specs:** Node.js server, Express middleware, MySQL Relational Database.

---

# Slide 8: System Architecture Diagram (Chapter 4.1)
*(Insert Block Diagram Here)*
- **Front-End (Client):** EJS Views, Vanilla CSS, Bootstrap.
- **Middleware:** Express.js, Express-session.
- **Back-End Server:** Node.js Controllers & Routes.
- **Database:** MySQL.

---

# Slide 9: Database Design & Schema (Chapter 4.2)
*(Insert ER-Diagram Here)*
- **Core Entities:**
  1. Users (id, name, email, role)
  2. Properties (id, owner_id, location, price, room_type)
  3. Property_Images (Gallery mappings)
  4. Ratings (User reviews and scores)

---

# Slide 10: Use Case Diagram (Chapter 4.5)
*(Insert Use Case / DFD Image Here)*
- **Tenant Actor:** Search property via AI, View details, Leave 1-5 star review.
- **Owner Actor:** Register, Buy Subscription, Add Property with up to 5 images, Manage dashboard.

---

# Slide 11: Implementation Details (Chapter 5.1 & 5.2)
- **Tech Stack Chosen:**
  - **Backend:** Node.js, Express.js
  - **Frontend:** EJS (Embedded JavaScript Templates), Bootstrap 5
  - **Database:** MySQL2 plugin
  - **Other Tools:** Multer (for seamless multipart/form-data image uploads), bcryptjs (password hashing).

---

# Slide 12: Project Structuring & Testing (Chapter 5.3 & 5.4)
- **Architecture Standard:** MVC (Model, Views, Controllers) for distinct separation of UI logic from database queries.
- **Testing Techniques:** 
  - Backend validation and automated DB setup scripts (setup_db.js).
  - UI Testing and multi-device responsiveness checks.

---

# Slide 13: Expected Results & Discussion (Chapter 6)
*(Insert Screenshots Here)*
- **Screenshot 1:** Interactive Homepage showing the AI Search Bar.
- **Screenshot 2:** Detailed Property View with Bootstrap Image Carousel & Reviews section.
- **Discussion:** High performance delivery of search results and reliable multi-image saving.

---

# Slide 14: Conclusion (Chapter 7)
- **Conclusion:** Roomio successfully emerges as an advanced property management platform where AI smart search drastically enhances user experience over traditional platforms.
- **Future Enhancements:** Integration of a real payment gateway (Razorpay/Stripe) and an integrated chat system.

---

# Slide 15: Questions
- Thank You!
- Any Questions?
