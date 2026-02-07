**Photographer Portfolio & Booking Platform**
**Course: Web Development**
Project Type: Term Project Proposal
Team Members
Dhruvi Avaiya
Tisha Patel
Riya Thakkar
Ayushi Patel

**1. Project Summary:**
A responsive web application called the Photographer Portfolio & Booking Platform links clients looking for photography services with professional photographers. Clients can browse photographers, compare services, and make booking requests on the platform, which also lets photographers display categorised portfolios, manage service offerings, and control availability. By integrating a booking workflow with portfolio presentation, the system streamlines photographer-client interactions.

**2. Target Users and Goals:**
Photographers: Establish availability, specify services and costs, upload and maintain portfolios, and take booking requests.
Customers can view portfolios and prices, search photographers by category, and make online reservations.
Administrator: Oversee users, booking requests, and portfolios to guarantee data integrity and platform stability.

**3. User Stories**
1. When a photographer uploads photos and assigns categories, the photos show up in their public portfolio as long as they are logged in.
2.When a client searches for photographers, only photographers who fit their criteria are shown.
3.After a client chooses a service and a date, the booking request is saved and made available to the photographer.
4.Unavailable dates cannot be chosen when a client views the photographer's updated availability.
5.An administrator can manage users, portfolios, and bookings once they have logged in and accessed the dashboard,

**4. MVP Scope and Stretch Goals**
**MVP (Core Features)**
Role-based authentication (photographer, client, admin)
Photographer profiles with portfolio upload and categorization
Category-based filtering
Service and pricing management
Booking request system
Availability calendar
Admin dashboard
**Stretch Goals**
Online payment integration
Client reviews and ratings
Email notifications
Advanced filtering by location and price

**5. Data Model Plan**
**Tables
Users**
id (PK)
name
email
password
role
**Photographers**
id (PK)
user_id (FK)
bio
pricing_info
**Portfolios**
id (PK)
photographer_id (FK)
image_url
category
**Bookings**
id (PK)
client_id (FK)
photographer_id (FK)
service
date
location
status
**Availability**
id (PK)
photographer_id (FK)
date
is_available

**6. API Sketch
GET – Fetch Photographers by Category**
GET /api/photographers?category=wedding
Response
[
{
"id": 1,
"name": "Smith Doe",
"category": "Wedding",
"pricing": "$4000"
}]
**POST – Create Booking Request**
POST /api/bookings
{
  "client_id": 3,
  "photographer_id": 1,
  "service": "Wedding Photography",
  "date": "2026-05-20",
  "location": "New Jersey"
}

**7. Architecture and Data Flow**
React is used to build the frontend, which handles form processing, API communication, and UI rendering. The backend handles database access, business logic, and authentication using Node.js and Express. Persistent data is stored in MySQL. REST APIs receive requests from the frontend, process the data, and provide JSON answers.

**8. Timeline and Risks
Timeline**
Weeks 1–2: Research, requirements analysis, UI design
Weeks 3–4: Frontend development
Week 5: Backend APIs and database integration
Week 6: Testing, bug fixes, and deployment

**Risks and Mitigation**
Scope creep: Limit features to MVP requirements
Performance issues: Optimize image loading
Integration bugs: Test APIs independently
Time constraints: Divide tasks among team members
