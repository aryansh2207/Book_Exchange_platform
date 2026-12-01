# Software Requirements Specification (SRS)

## Book Exchange Platform

**Prepared by:** Aryan Sharma\
**University:** GLA University, Greater Noida\
**Programme:** B.Tech -- Computer Science & Engineering\
**Class:** NB \| **Class Roll No.:** 12\
**University Roll / Enrollment No.:** 22515000032\
**Academic Year:** 2026--27\
**Version:** 1.0 \| **Date:** 1 December 2026

> **Implementation scope:** The supplied project brief describes a
> full-stack Book Exchange Platform. The current demonstration discussed
> for this project is a static frontend prototype using HTML, CSS and
> JavaScript. Requirements for a backend, database, accounts and real
> multi-user workflows are target requirements; do not treat them as
> implemented unless they exist in the submitted code.

## 1. Introduction

### 1.1 Purpose

This SRS defines the functional and non-functional requirements of the
Book Exchange Platform. It is intended to guide development, testing and
future enhancement of the project.

### 1.2 Scope

The platform is a peer-to-peer campus marketplace where students can
list textbooks as **Free**, **Exchange** or **Sale** offers. Other
students can browse, search and filter listings, send requests, and
complete an exchange. After completion, the parties may rate one
another. Administrators can moderate listings, resolve disputes and view
platform statistics.

The static prototype demonstrates selected interface interactions.
Persistent storage, authentication, server-side request processing and
administrator operations require further implementation.

### 1.3 Intended Audience

-   Student developer
-   Faculty/project evaluator
-   Testers
-   Future contributors

### 1.4 Definitions

  Term       Meaning
  ---------- --------------------------------------------------
  Student    User who lists or requests a book
  Admin      User who moderates listings and handles disputes
  Listing    A book offer marked Free, Exchange or Sale
  Request    A student's expression of interest in a listing
  Handover   Transfer of the book between students
  API        Application Programming Interface
  SRS        Software Requirements Specification

### 1.5 Source Basis

This document is based on the supplied project brief, **"#09 --- Book
Exchange Platform"**, and project details shared for the student
demonstration.

## 2. Overall Description

### 2.1 Product Perspective

The intended full system has three layers:

1.  **Database:** Stores books, students, exchange requests and ratings.
2.  **API:** Provides operations for books, requests, completion and
    ratings.
3.  **Frontend:** Displays book listings, filters, request forms, user
    listings and ratings.

The current static prototype may use sample JavaScript data in a browser
and does not require a live API or database.

### 2.2 User Classes

**Student** - Create book listings. - Browse available books. - Search
and filter listings. - Send exchange or purchase requests with a
message. - View sent and received requests. - Manage own listings. -
Rate the other party after a completed exchange.

**Admin** - Moderate listings. - Resolve disputes. - View platform
statistics.

Admin functions are part of the target system and may not be present in
the static prototype.

### 2.3 Operating Environment

**Current prototype:** Modern web browser, HTML, CSS and JavaScript;
local project files can be opened in a browser.

**Target full system:** Browser frontend, backend API and database. The
exact backend framework, database engine and hosting provider are
implementation decisions unless separately specified.

### 2.4 Constraints

-   The interface should be simple and understandable.
-   A student cannot request their own listing.
-   A book can have only one active accepted request.
-   A rating is allowed only after a request is completed.
-   An incomplete listing expires after 90 days.
-   In a full system, these rules must be validated on the server.
    Browser-only code cannot reliably enforce them across users.

### 2.5 Assumptions

-   Users are college students with access to a web browser.
-   Students provide the book information in listings.
-   A real deployment requires persistent storage and user identity
    management.
-   Handover is arranged between students unless additional logistics
    features are developed.

## 3. Functional Requirements

Requirement IDs are provided for reference during development and
testing.

### 3.1 Book Listings

-   **FR-01:** The system shall allow a student to create a book
    listing.
-   **FR-02:** A listing shall include title, author, subject, condition
    and listing type.
-   **FR-03:** The system shall support Free, Exchange and Sale listing
    types.
-   **FR-04:** A Sale listing shall include an asking price.
-   **FR-05:** A student shall be able to view active, completed and
    expired own listings.
-   **FR-06:** A listing shall expire after 90 days if it has not been
    completed.

### 3.2 Browse and Search

-   **FR-07:** The system shall display available book listings.
-   **FR-08:** Users shall be able to search book listings.
-   **FR-09:** Users shall be able to filter by subject, condition,
    listing type and semester.
-   **FR-10:** The system shall provide a book detail view with an
    option to initiate a request.

### 3.3 Requests and Exchange

-   **FR-11:** A student shall be able to send a request for another
    student's listing.
-   **FR-12:** A request shall contain sender, book/listing reference,
    request type and message. A preferred exchange or purchase offer may
    also be included.
-   **FR-13:** The system shall prevent a student from requesting their
    own listing.
-   **FR-14:** A student shall be able to view requests sent and
    received.
-   **FR-15:** The listing owner shall be able to accept or reject a
    request.
-   **FR-16:** A book shall have no more than one active accepted
    request at a time; other requests remain pending as specified in the
    brief.
-   **FR-17:** The relevant participants shall be able to mark the
    handover as completed.

### 3.4 Ratings

-   **FR-18:** A student shall be able to rate the other party after a
    completed exchange.
-   **FR-19:** A rating shall be between 1 and 5 stars.
-   **FR-20:** The system shall reject ratings when the associated
    request is not completed.

### 3.5 Administration

-   **FR-21:** An admin shall be able to moderate listings.
-   **FR-22:** An admin shall be able to resolve reported disputes.
-   **FR-23:** An admin shall be able to view platform statistics.

### 3.6 Static Prototype Demonstration

Where present in the submitted frontend code, the prototype may
demonstrate: - **PD-01:** Display sample book cards. - **PD-02:** Search
sample listings. - **PD-03:** Filter sample listings by listing type. -
**PD-04:** Add a listing to in-memory page data. - **PD-05:** Display a
local confirmation message for a request action.

These actions do not imply permanent storage or communication with
another student.

## 4. External Interface Requirements

### 4.1 User Interface

The intended frontend should provide: - Home/catalogue page. - Search
and filter controls. - Book detail/listing information. - Request form
or request action. - Student's own listings. - Sent and received request
views. - Rating interface after completion. - Admin views for moderation
and statistics.

The interface should use readable text, clear labels, consistent spacing
and visible feedback.

### 4.2 API Interface

The supplied project brief identifies these API routes for the intended
full system:

  Method   Endpoint                   Purpose
  -------- -------------------------- -------------------------------------------
  POST     `/books`                   Create a book listing
  GET      `/books`                   Retrieve books with filter/search support
  POST     `/requests`                Create a request
  GET      `/requests`                Retrieve requests
  PATCH    `/requests/:id/accept`     Accept a request
  PATCH    `/requests/:id/reject`     Reject a request
  PATCH    `/requests/:id/complete`   Mark request completed
  POST     `/ratings`                 Submit a rating
  GET      `/students/:id/rating`     Retrieve student rating information

These routes are specified in the brief; their presence in a live
implementation must be verified separately.

### 4.3 Database Interface

The project brief identifies these data groups: - **Books:** subject,
condition, listing type and price. - **Students:** student records. -
**Exchange requests:** sender, book, type, message and status. -
**Ratings:** rater, ratee and request relationship.

The brief specifies a uniqueness rule on `(student_id, book_id)` for
requests.

### 4.4 Hardware Interface

No special hardware is required. A computer or mobile device with a
modern web browser is sufficient.

## 5. Data Requirements and Business Rules

### 5.1 Main Entities

  Entity             Example information
  ------------------ ----------------------------------------------------
  Student            student_id and student profile details
  Book               book_id, title, author, subject, condition
  Listing            owner, book, listing_type, price, semester, status
  Exchange Request   sender, book, type, message, status
  Rating             rater, ratee, request, score

The final database design may separate Book and Listing into different
tables depending on implementation.

### 5.2 Business Rules from the Project Brief

1.  A book can have only one active accepted request; other requests
    remain pending.
2.  A listing expires after 90 days if not completed.
3.  A rating can only be submitted after `request.status = completed`.
4.  A student cannot send a request for their own listing.

### 5.3 Seed Data Target

The project brief specifies a target dataset of: - 60 books across 8
subjects. - 40 students. - 50 requests with mixed statuses. - 30
ratings.

These are target seed-data quantities from the brief, not a claim that
the static prototype stores these records.

## 6. Non-Functional Requirements

-   **NFR-01 Usability:** The interface should be easy for college
    students to understand.
-   **NFR-02 Performance:** Catalogue search and filters should respond
    without unnecessary delay for the expected project dataset.
-   **NFR-03 Reliability:** A full system should preserve listings and
    requests when users leave or close the browser.
-   **NFR-04 Data integrity:** The backend should validate ownership,
    request status changes and rating eligibility.
-   **NFR-05 Security:** A deployed system should authenticate users and
    restrict student/admin operations by role.
-   **NFR-06 Maintainability:** Code should use understandable names and
    a clear structure.
-   **NFR-07 Compatibility:** The frontend should work in commonly used
    modern browsers.
-   **NFR-08 Responsiveness:** The interface should remain usable on
    desktop and mobile screens.
-   **NFR-09 Privacy:** Student information should be protected and
    accessible only for legitimate platform purposes.

## 7. Use Case Summary

  -----------------------------------------------------------------------
  Use Case                Actor                   Description
  ----------------------- ----------------------- -----------------------
  UC-01 List a book       Student                 Enter book information
                                                  and publish a listing

  UC-02 Browse books      Student                 View available listings

  UC-03 Search/filter     Student                 Find books using search
                                                  and filters

  UC-04 Request a book    Student                 Send a message and
                                                  preferred offer

  UC-05 Manage requests   Student / Owner         View, accept or reject
                                                  requests

  UC-06 Complete exchange Participants            Mark handover completed

  UC-07 Rate user         Student                 Submit a 1--5 star
                                                  rating after completion

  UC-08 Moderate listings Admin                   Review and moderate
                                                  listings

  UC-09 Resolve dispute   Admin                   Review a reported issue

  UC-10 View statistics   Admin                   Review platform
                                                  activity
  -----------------------------------------------------------------------

### 7.1 Main Student Flow

1.  Student opens the platform.
2.  Student browses the catalogue.
3.  Student searches or applies filters.
4.  Student opens a suitable listing.
5.  Student sends a request with a message and preferred offer.
6.  Listing owner accepts or rejects the request.
7.  If accepted, students arrange the handover.
8.  After handover, the request is marked completed.
9.  The student can rate the other party.

The static prototype may demonstrate only browsing, search/filter,
adding a listing and request confirmation.

## 8. Acceptance Criteria

The intended full system meets its core requirements when: - Students
can create and view listings with required details. - Search and filters
return matching listings. - Students cannot request their own
listings. - Listing owners can accept or reject requests. - No book has
more than one active accepted request. - Incomplete listings expire
after 90 days. - Requests can be marked completed after handover. -
Ratings are 1--5 and allowed only after completion. - Admins can
moderate listings, resolve disputes and view statistics.

The static prototype should be evaluated only against the features
actually present in its submitted code.

## 9. Limitations and Future Enhancements

### 9.1 Current Prototype Limitations

-   Data may exist only in JavaScript memory and can be lost after
    refresh.
-   Student registration and login may not be implemented.
-   A request confirmation may be local and may not notify the owner.
-   Request acceptance, rejection and completion may not be connected to
    persistent records.
-   Ratings and admin functions may remain requirements rather than
    implemented features.
-   No live API or database is assumed for the static version.

### 9.2 Future Enhancements

-   Add a Python backend, for example Flask.
-   Add a database such as SQLite for development.
-   Implement student registration and login.
-   Store books, listings, requests and ratings permanently.
-   Implement request status management and server-side business-rule
    validation.
-   Add admin moderation and dispute resolution.
-   Add ratings after completed exchanges.
-   Improve search, validation and responsive design.

## 10. Conclusion

The Book Exchange Platform is intended to help college students reuse
textbooks by listing books for free sharing, exchange or sale. This SRS
records the expected behaviour of the full platform, including student
and admin roles, book listings, search and filtering, exchange requests,
handover completion and ratings.

The current static frontend prototype provides a starting point for
demonstrating the interface and basic browser interactions. Backend
services, persistent storage and multi-user workflows remain future
implementation work unless separately completed.

------------------------------------------------------------------------

**End of SRS**
