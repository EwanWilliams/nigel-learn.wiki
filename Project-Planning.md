# Overview

Roles
* Ewan - Project lead and Backend lead
* Kacey - Frontend lead, student experience (simulation)
* Callum - Testing lead, module creation tools
* Tim - Documentation lead, teacher classroom management

## Preliminary Tech Stack

* React - Frontend framework
* Express - Backend framework
* Node.js - Server-side environment
* MongoDB - DB system
* Tailwind - CSS framework
* Vite - Build tool
* Cypress - Testing

## Requirements

We want to create an interactive learning environment based around a simulated banking app. Students will read a scenario brief, be presented with an initial state of the bank app, be given mail each week such as payslips or bills and then a questionnaire at the end of the module.

### Student Experience Requirements (the sim)
* Scenario brief with intro of concept
* Interacting with a simulated banking app
* Simulated current, savings and credit account (joint account stretch)
* Include budgeting features
* Wallet: cards and security info
* Time element, weekly functionality, weekly outgoings
* Each week receive new mail
* Short recap at end of module, quiz

### Teacher Requirements
* Set up a classroom, number of students
* Classroom code and 3 digit hex code for students
* Teacher to have hex code list for each student
* Database stored for hex code and mark after completion
* Downloadable marks with corresponding hex code

### Module Creation Requirements
* create and edit brief
* initial bank app state set up
* weekly mail
* recap questions
* store the module in an practical format like json or xml

---

# Classroom Mechanics

This feature allows a teacher to create a classroom for the Industrial Consulting Sim without collecting or storing personal student data. Students are identified using anonymous codes so the system is appropriate for ages 11–16 and supports data-minimisation (GDPR-friendly).

## Classroom creation flow (teacher perspective)

1. Teacher selects learning module (e.g., Industrial Consulting Sim)
2. Teacher enters number of students (e.g., 28)
3. System creates a classroom record and generates:
    - **Classroom code** (shared with the class to join)
    - **Student codes**: one 3-digit hex code per student
4. The teacher sees a table of student hex codes and can optionally type student “display names”
    - Display names are stored **locally in the teacher’s browser only**, not in MongoDB
5. Students join using classroom code + hex code
6. When students complete the module, a mark is stored against (classroom + hex code)
7. Teachers can download a CSV of marks: hex_code, mark, completion_date.

## Classroom code design
Format 
* 6–8 characters, uppercase letters + digits
* Avoid confusing characters: O/0 and I/1
* Example: **N7K9QF**
* Allowed characters: ABCDEFGHJKLMNPQRSTUVWXYZ23456789
Generation

* Randomly generate a code (length 6 recommended)
* Check MongoDB for uniqueness using a unique index on classroomCode
* If collision occurs (rare), regenerate

Why it’s readable
* Short enough to write on a whiteboard
* Uppercase only
* Excludes ambiguous characters

## Student identification (3-digit hex codes)
* A hexadecimal number represented by 3 characters: 000 → FFF (4096 possible values)
* Example codes: 03F, A12, 7C9

Why it’s anonymous
* It does not contain personal data.
* It is only meaningful inside a specific classroom

Uniqueness rule
* Student hex codes must be **unique within a classroom**
* They do not need to be unique globally (two different classrooms can both have 03F)

Generation approach
* Generate N unique numbers from 0–4095, convert to hex, pad to 3 chars
* Reject classroom creation if `numStudents > 100` (practical safeguard)

## Data storage (high level)
* Important privacy decision
1. Student names are never stored in MongoDB.
2. If teacher wants names displayed, store mapping locally:
    * localStorage key: `names_<classroomCode>`
    * value: `{ "03F": "Alex", "A12": "Sam" }`
3.  Download marks
* Provide a CSV export endpoint returning rows like:
* `studentHex, score, completedAt`

---

# User Flow Diagrams

We have created flowcharts to describe the UX journey from both the student and teacher perspective.

## Student UX Flow
<img width="850" height="812" alt="nigel-learn-student-flow" src="https://github.com/user-attachments/assets/0d79d19b-2879-41b7-889f-da05cc3a8205" />

## Teacher UX Flow
<img width="672" height="912" alt="nigel-learn-teacher-flow" src="https://github.com/user-attachments/assets/8869ec1f-0554-43fc-9687-caf98995c795" />

---

# Testing Plan

This project will be tested thoroughly during the development cycle. This is to ensure that the project remains reliable and maintainable. Validating functionality before implementation makes sure that new features integrate without breaking existing features.

## End-to-End Testing

End-to-End testing will be used for this project for a number of reasons:
* User-oriented approach, confirms that the application works from the user’s perspective
* Detects issues with UI behaviour that other testing may miss
* Provides clear feedback on if the application behaves as expected

## Cypress

Cypress is a front-end testing tool built for modern web applications. The official documentation can be found [here](https://docs.cypress.io/app/get-started/why-cypress). We are using Cypress to test our project because:
* It simulated real user interaction in a browser environment
* Provides evidence such as a report and live run-throughs
* Cypress can be effectively integrated into a React web application, making it applicable to this project

## Coverage Report

The breadth of the testing will be monitored through the use of a coverage report. This provides an accurate depiction of how much of each section of code is tested using Cypress.

## Breakdown

The tests themselves will be split into sections for each individual webpage. By testing each functionality separately, but testing the components within them together, it will allow for a complete overview of the user experience while remaining organised and easily accessible.
