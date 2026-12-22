# Study Library Management Platform

## Overview

A subscription-based web application that helps local study libraries replace paper registers and repetitive manual work. In the first release, an owner uses the app to manage one library: its floors, halls or zones, seats, shifts, student enquiries and records, enrollment plans, fees, payments, attendance, and operational reports. Students can submit enrollment requests by scanning a library QR code, but the first release does not include student accounts or a student portal. The product should be quick and straightforward to use on a computer, with a clean, modern interface.

The product is intended for study-space businesses that provide seats and study shifts rather than lending books. Keep the design capable of expanding to multiple branches and student-facing access later, without building those features into the first release.

## Problem to Solve

Library owners often rely on registers and manual processes to track who occupies each seat, which shifts are available, when fees are due, what students have paid, and who attended. The app should centralize these records, make current availability and outstanding work easy to see, and automate routine tracking and reminders where practical.

## Users and Roles

### Owner (first release)

- One owner account manages one library location.
- The owner manages the physical layout, shifts, students, enquiries, plans, seat and locker assignments, fees, payments, attendance, notices, and reports.
- The owner can add students manually or review requests submitted through the library's QR registration form.

### Students (limited first-release interaction)

- Students may submit an enrollment request through a public QR-linked form.
- Students do not sign in or access a portal in the first release.
- Student accounts, self-service records, and push notifications are later possibilities.

### Staff (later)

- The first release has one owner account and no staff accounts.
- Later, an owner may invite staff and grant permissions for areas such as student records, seats, payments, attendance, or reports.

## Goals

1. Replace paper-based tracking of students, seat assignments, shifts, fees, payments, and attendance with one reliable system.
2. Let an owner quickly see occupied and available seats by floor, zone, and shift, and assign a seat without creating conflicting allocations.
3. Make upcoming and overdue fees, payment history, and attendance visible and actionable.
4. Provide practical analytics that help an owner compare library activity across time periods.
5. Keep common owner tasks clear and fast on a desktop-sized screen.

## First-Release Scope

### Library Layout and Availability

- Manage one library location.
- Organize the location into floors; divide each floor into halls or zones.
- Create seats within the layout and view whether they are available or assigned.
- Filter or inspect seat availability by floor, zone, and shift.
- Support custom shifts, such as morning, evening, night, or full day. Owners can define shift hours.
- Allow different students to use the same seat in different shifts, while preventing overlapping assignments for the same seat and time.
- Keep a student's seat assignment active until the owner changes it. A past-due fee does not automatically remove or change the assignment.

### Students and Enrollment

- Add student records manually.
- Provide a QR-linked registration form for prospective students.
- The QR form collects first name, last name, mobile number, email address, and address fields: house/building, street/locality, city or town, state, and postal code.
- ID type, ID number, ID document upload, and photo/selfie upload are optional.
- Students do not select a plan, seat, or locker in the request form; the owner makes these decisions.
- On opening a QR request, the owner can:
  1. Continue to seat assignment and enrollment.
  2. Save the person as a **Prospective Student** for follow-up.
  3. Reject the request.
- Prospective Student records support notes and follow-up reminders.
- The owner can view student details and enrollment status.

### Plans, Enrollment, and Renewal

- Owners can create reusable plans with a name, price, and duration (for example, one month or one day).
- During enrollment, the owner selects a plan, assigns a seat and shift, and may optionally assign an available locker.
- Enrollment records include plan start and end date/time. A plan's duration should help determine its end date/time; exact rules for partial days and time zones remain to be defined.
- The owner can renew an enrollment. During renewal, the owner can apply a penalty when needed.
- The owner may change a seat or shift assignment; assignments do not change automatically because a fee is overdue.

### Lockers

- Owners can create and manage lockers and see their availability.
- Locker assignment is optional when assigning a seat.
- Locker availability and assignment should follow the same general management pattern as seats.

### Fees and Payments

- Record the plan fee, discount, paid amount, and total amount due for an enrollment.
- Record payments, including amount, date, and payment method (for example, cash or UPI).
- Support partial payments and retain payment history.
- Show upcoming and overdue due dates in distinct, easy-to-find views or statuses.
- Notify the owner about upcoming or expired fee due dates within the app.
- An overdue fee does not automatically cancel enrollment, release a seat, or block attendance; the owner decides what action to take.
- Exact due-date calculation, installment rules, and penalty calculation remain open decisions.

### Attendance

- Students can scan a QR code displayed at the library to mark attendance.
- Owners can review attendance and correct a record when necessary.
- Attendance should be available for daily reporting.
- The exact QR security approach, check-in rules, and correction audit history remain to be designed.

### Messaging and Notifications

- The app provides editable message templates for personal communications, such as an individual fee reminder.
- For a personal message, the owner can use a button to open the student's WhatsApp chat with a prepared custom message, then review and send it in WhatsApp.
- The app does not automatically send these WhatsApp messages in the first release.
- General notices to all students need a first-release delivery method decision. A student portal or push notifications are not included in the first release; push notifications may be added with a future student-facing app or web experience.
- Message delivery status and message history requirements remain open decisions.

### Analytics and Reports

Provide graphical reports for:

- **Seat occupancy:** occupied and vacant capacity, with floor, zone, and shift context where useful.
- **Fees:** amounts collected, outstanding, overdue, and due soon.
- **Attendance:** daily attendance and patterns such as repeated absences.
- **Enquiries:** new Prospective Students and follow-ups due.

Allow owners to compare a selected period with another period, using options such as last week, month, three months, and year. Reports should be downloadable as PDF. Exact definitions of these periods and comparison rules remain to be specified.

## Account Subscription and Device Access

- The product is subscription-based.
- New accounts receive a free 30-day trial.
- An account can be used on up to three devices at a time (concurrent-device interpretation, as currently understood).
- 3 devices could be webapp for computers , android app for mobile and tablet.
- Subscription prices, billing frequency, trial conversion, grace periods, and behavior after subscription expiry are open decisions.

## Later Features (Not in First Release)

- Student accounts or a student portal to view seat/shift assignments, due dates, payment history, and attendance.
- Push notifications to students for general notices or personalized reminders.
- Multiple branches or library locations under one owner.
- Staff accounts, invitations, and granular permissions.
- Additional interface languages; start with English.
- CSV import to register students in bulk. Required columns and import validation rules will be decided later.
- More complete automated or integrated bulk messaging, if desired.

## Product Qualities

- **Simple and fast:** owners should be able to complete frequent tasks quickly, especially on a computer.
- **Reliable records:** student, payment, assignment, and attendance data must be stored consistently and protected from accidental loss.
- **Clear availability:** vacant and occupied seats and lockers should be easy to distinguish.
- **Modern interface:** use a clean, uncluttered visual design.
- **English first:** support English in the initial release, with room for additional languages later.
- **Privacy-conscious:** ID numbers, document uploads, contact details, and photos are sensitive; access and retention rules need to be defined before implementation.

## Core Owner Workflows

### Enroll a Student from a QR Request

1. A prospective student scans the library's registration QR code and submits the form.
2. The owner sees the request and opens it.
3. The owner chooses to continue to enrollment, save the person as a Prospective Student, or reject the request.
4. If continuing to enrollment, the owner selects a plan and shift, assigns an available seat, optionally assigns a locker, and confirms the fee and dates.
5. The student becomes an enrolled student record managed by the owner.

### Enroll a Student Manually

1. The owner creates a student record using the same core student details.
2. The owner selects a plan and shift, assigns a seat, optionally assigns a locker, and records fee and enrollment dates.
3. The app updates availability and the student's fee schedule.

### Record a Payment and Follow Up

1. The owner opens a student's record and records a full or partial payment, including date and payment method.
2. The app updates the amount paid, remaining amount due, and payment history.
3. The owner sees due-soon or overdue status and can open a prepared personal WhatsApp reminder.
4. The owner reviews and sends the message in WhatsApp.

### Mark and Review Attendance

1. The student scans the library's attendance QR code.
2. The app records the attendance event.
3. The owner can review and correct attendance records.

## Success Criteria

1. An owner can create floors, zones, seats, shifts, lockers, and reusable plans for one library.
2. An owner can see availability by floor, zone, and shift and assign a seat without overlapping an existing assignment.
3. An owner can add a student manually or process a QR request through enrollment, Prospective Student follow-up, or rejection.
4. An owner can assign an optional locker and record plan dates, fee, discount, partial or full payments, and payment method.
5. Overdue fees are clearly identified, while seat assignments remain unchanged until the owner changes them.
6. Students can submit QR registration requests and scan the attendance QR code without needing a student account in the first release.
7. An owner can review and correct attendance and see daily attendance reports.
8. The owner can open a prepared WhatsApp message for an individual student and send it manually.
9. The owner can view the four defined analytics areas, compare supported time periods, and download a PDF report.
10. The first release is English-language, owner-only, and limited to one library location, with a 30-day trial and a three-device concurrent-use limit.

## Open Decisions

- What is the final product name?
- What is the first-release method for general notices to all students?
- How are fee due dates derived from plan dates, and how are renewals, partial payments, and penalties calculated?
- Can a student hold multiple concurrent plans, seats, or shifts at the same library?
- What rules prevent or allow an attendance check-in (valid hours, repeated scans, late arrival, manual entry)?
- What information is mandatory on manual enrollment versus optional QR registration?
- How are uploaded ID files and photos stored, who can access them, and when are they deleted?
- What are the analytics period boundaries and comparison behavior?
- What subscription price, billing interval, trial-end behavior, and post-expiry access rules apply?
- Does the three-device limit mean three simultaneous active sessions, and how can the owner revoke a device?
- What data should CSV import include, and what export formats are needed?
