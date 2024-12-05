# E-Halal Project Documentation

## **December 4, 2024**

### 1. **Installed AdminLTE v3.2.0**

Ran the following command to install AdminLTE and all necessary dependencies:

```bash
npm install admin-lte@^3.2.0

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
10 `pdfmake`
Many other dependencies were installed for UI components, data tables, and charts.

## **December 5, 2024**
### 1. **Database Design**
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

## **2. Foreign Key Relationships**
Added foreign keys between tables to ensure referential integrity:
```sql
ALTER TABLE `candidates` ADD FOREIGN KEY (`partylist_id`) REFERENCES `partylists` (`id`);
ALTER TABLE `voters` ADD FOREIGN KEY (`course_id`) REFERENCES `courses` (`id`);
ALTER TABLE `votes` ADD FOREIGN KEY (`voters_id`) REFERENCES `voters` (`id`);
ALTER TABLE `votes` ADD FOREIGN KEY (`candidate_id`) REFERENCES `candidates` (`id`);
ALTER TABLE `votes` ADD FOREIGN KEY (`position_id`) REFERENCES `positions` (`id`);
ALTER TABLE `candidates` ADD FOREIGN KEY (`position_id`) REFERENCES `positions` (`id`);
```

## Entity Relationship Diagram (ERD)
Created the ERD for the project:
![E-Halal BTECHenyo ERD](https://drive.google.com/u/0/drive-viewer/AKGpihZUUSD_b1YsTpPJIcj6NAZ1Gs6awZHbM9OQLgtRdQVno2NcTgP_gzsGy6thNGJ2lpLlbBZiOssuYk1kZ13Nh8OC0S_-aUFbbQk=s1600-rw-v1)