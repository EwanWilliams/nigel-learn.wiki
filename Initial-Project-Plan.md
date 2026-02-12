## Roles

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