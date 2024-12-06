# E-Halal Project Documentation

## **December 4, 2024**

1. **Installed AdminLTE v3.2.0**

Ran the following command to install AdminLTE and all necessary dependencies:

```bash
npm install admin-lte@^3.2.0
```
Along the installation of the Admin Framework, its dependencies to run were also installed. 
Dependencies Installed:
1. `@fortawesome/font-awesome-free`
2. `@lgaitan/pace-progress`
3. `@sweetalert2/theme-bootstrap-4`
4. `bootstrap`
5. `chart.js`
6. `datatables.net` and related packages
7. `dropzone`
8. `jquery`
9. `moment`
10. `pdfmake` and many other dependencies were installed for UI components, data tables, and charts.

## **December 5, 2024**
1. **Database Design**
Design and created the follow database tables on MySQL Database (phpmyadmin) for the System:

```sql
CREATE TABLE `admin` (
  `id` int PRIMARY KEY,
  `username` varchar(50),
  `password` varchar(60),
  `firstname` varchar(50),
  `lastname` varchar(50),
  `photo` varchar(150),
  `created_on` date,
  `role` varchar(20) DEFAULT 'officer',
  `gender` varchar(10)
);

CREATE TABLE `candidates` (
  `id` int PRIMARY KEY,
  `position_id` int,
  `firstname` varchar(30),
  `lastname` varchar(30),
  `partylist_id` int,
  `photo` varchar(150),
  `platform` text
);

CREATE TABLE `courses` (
  `id` int PRIMARY KEY,
  `description` varchar(255)
);

CREATE TABLE `election_history` (
  `id` int PRIMARY KEY,
  `election_name` varchar(255),
  `start_date` datetime,
  `end_date` datetime,
  `details_pdf` varchar(255),
  `results_pdf` varchar(255),
  `created_at` timestamp
);

CREATE TABLE `election_status` (
  `id` int PRIMARY KEY,
  `status` enum(on,off,paused,pending),
  `election_name` varchar(255),
  `start_time` datetime,
  `end_time` datetime
);

CREATE TABLE `logs` (
  `id` int PRIMARY KEY,
  `timestamp` timestamp,
  `username` varchar(255),
  `details` text,
  `role` varchar(50)
);

CREATE TABLE `partylists` (
  `id` int PRIMARY KEY,
  `name` varchar(255)
);

CREATE TABLE `positions` (
  `id` int PRIMARY KEY,
  `description` varchar(50),
  `max_vote` int,
  `priority` int
);

CREATE TABLE `voters` (
  `id` int PRIMARY KEY,
  `voters_id` varchar(15),
  `course_id` int,
  `password` varchar(60),
  `firstname` varchar(30),
  `lastname` varchar(30),
  `photo` varchar(150)
);

CREATE TABLE `votes` (
  `id` int PRIMARY KEY,
  `voters_id` int,
  `candidate_id` int,
  `position_id` int
);
```

**2. Foreign Key Relationships**
Added foreign keys between tables to ensure referential integrity:
```sql
ALTER TABLE `candidates` ADD FOREIGN KEY (`partylist_id`) REFERENCES `partylists` (`id`);
ALTER TABLE `voters` ADD FOREIGN KEY (`course_id`) REFERENCES `courses` (`id`);
ALTER TABLE `votes` ADD FOREIGN KEY (`voters_id`) REFERENCES `voters` (`id`);
ALTER TABLE `votes` ADD FOREIGN KEY (`candidate_id`) REFERENCES `candidates` (`id`);
ALTER TABLE `votes` ADD FOREIGN KEY (`position_id`) REFERENCES `positions` (`id`);
ALTER TABLE `candidates` ADD FOREIGN KEY (`position_id`) REFERENCES `positions` (`id`);
```

**3. Entity Relationship Diagram (ERD)**

Created the [ERD for E-Halal BTECHenyo](https://drive.google.com/u/0/drive-viewer/AKGpihZUUSD_b1YsTpPJIcj6NAZ1Gs6awZHbM9OQLgtRdQVno2NcTgP_gzsGy6thNGJ2lpLlbBZiOssuYk1kZ13Nh8OC0S_-aUFbbQk=s1600-rw-v1). 

## **December 6, 2024**
1. **Manually designed the Frontend Login Interface (Voters and Admin/Officer) based on Figma initial prototype design.**

```css
/* ========================================================== */
/* Login Page Design for Voters and Admin/Officers Interface  */
/* ========================================================== */


/* ========================================================== */
/* General Page Styling */
/* ========================================================== */
.login-page {
    background-color: #F1F1F1 !important;
}

.inner-body {
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100%;
    width: 100%;
    background-color: #fff;
    border-radius: 30px;
    transform: scale(95%);
}

/* ========================================================== */
/* Login Box Styling */
/* ========================================================== */
.login-box {
    min-width: 400px !important;
}

.login-box-msg {
    padding: 0 !important;
}

/* ========================================================== */
/* Card Styling */
/* ========================================================== */
.card, .card-body, .card-header {
    background: #fff !important;
    border: none !important;
    box-shadow: none !important;
}

.card-header a {
    font-weight: bold;
    color: #7D7D7D;
    letter-spacing: 2px;
    font-size: 36px;
}

.card-header img {
    width: 135px;
    height: 135px;
    margin-bottom: 10px;
}

.card-body {
    display: flex;
    flex-direction: column;
    justify-content: center;
    justify-items: center;
}

.card-body button {
    width: 100%;
    text-align: center;
    border-radius: 50px;
}

/* ========================================================== */
/* Input Fields Styling */
/* ========================================================== */
.username:focus, .username:active,
.password:focus, .password:active {
    border-color: #239746 !important;
}

.username::placeholder, .password::placeholder {
    font-size: 13px !important;
    color: #7C7C7C !important;
}

.input-group-text {
    background-color: #ffffff !important;
}

/* ========================================================== */
/* Text Styling */
/* ========================================================== */
.text-smaller {
    color: #8C8C8C;
    text-align: center;
    font-size: 12.5px;
    font-style: light;
    font-weight: 300;
    line-height: normal;
    letter-spacing: 0.5px;
}

/* ========================================================== */
/* Lined Text Styling */
/* ========================================================== */
.lined {
    overflow: hidden;
    text-align: center;
}

.lined::before,
.lined::after {
    background-color: #D4D4D4;
    content: "";
    display: inline-block;
    height: 1px;
    position: relative;
    vertical-align: middle;
    width: 35%;
}

.lined::before {
    right: 0.5em;
    margin-left: -50%;
}

.lined::after {
    left: 0.5em;
    margin-right: -50%;
}

/* ========================================================== */
/* Forgot Password Link Styling */
/* ========================================================== */
.forgot-password {
    display: block;
    text-align: right;
    margin-top: 10px;
    text-decoration: underline;
    color: #239746;
}

.forgot-password:hover,
.forgot-password:active {
    color: #17632e !important;
}

/* ========================================================== */
/* Buttons Styling */
/* ========================================================== */
.signin-btn {
    background-color: #FFF !important;
    color: #239746 !important;
    transition: all ease 0.2s !important;
}

.signin-btn:hover {
    background-color: #239746 !important;
    color: #FFF !important;
    border-color: #239746 !important;
}

```

2. **Fixed file pointers on headers and footers (for voters' and admins' login interfaces.)**

