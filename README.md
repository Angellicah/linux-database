# Linux-database
Linux, PostgreSQL, Data Engineering Project

OVERVIEW
This repository documents the completion of a Linux and PostgreSQL data engineering assignment. The project demonstrates practical skills in Linux administration, database setup, data ingestion, secure file transfer, and technical documentation using GitHub.


TOOLS USED:

-Linux (Ubuntu Server)

-PostgreSQL

-DBeaver

-GitHub

-Mockaroo

-Gitbash


THE ASSIGNMENT COVERED:

-Linux command-line operations

-PostgreSQL database administration

-Schema creation and data loading

-Secure file transfer using SCP

-GitHub project documentation

DATABASE SETUP:

Create a PostgreSQL database, create a staging schema, and load sample data generated from Mockaroo.


-Created database: angellicahm

-Created schema: staging

-Imported Mockaroo dataset into PostgreSQL


Sample Data Generation

A custom dataset was generated using Mockaroo and exported in CSV format.

DATASET:

Smart Waste Collection Monitoring System


Sample fields included:

record_id

bin_id

location

fill_level_percent

waste_type

collection_status

collector_name

vehicle_id

estimated_weight_kg

Data Loading


Imported the CSV dataset into PostgreSQL using DBeaver's Import Data functionality.

Validation

Verified successful import using SQL queries:


SELECT 

FROM staging.waste_data

LIMIT 10;


SELECT COUNT(*)

FROM staging.waste_data;


(Database SetUp  Screenshots)

<img width="1600" height="563" alt="f079813f-7c85-41e1-8b0f-b585f3fccadb" src="https://github.com/user-attachments/assets/66c27a64-414a-486c-9cbc-1d99bf02d588" />

<img width="1600" height="852" alt="d392a122-67ad-4713-b90f-0de2a305aeb1" src="https://github.com/user-attachments/assets/21364bb8-497e-4411-9b61-516be897518e" />


SQL USED:

CREATE SCHEMA staging;

CREATE TABLE staging.waste_data (

    bin_id TEXT,
    location TEXT,
    fill_level_percent INT,
    waste_type TEXT,
    collection_status TEXT,
    estimated_weight_kg INT
);

<img width="1600" height="864" alt="ed133d78-73c1-40f0-8fbb-aef5a7afc13e" src="https://github.com/user-attachments/assets/c9545d57-1f79-49bb-8726-480b028943d5" />



LINUX COMMANDS USED:

NAVIGATION

pwd

ls

ls -la

cd ~

cd /



FILE AND DIRECTORY MANAGEMENT

mkdir assignment_work

cd assignment_work

touch file1.txt

cp file1.txt file2.txt

mv file2.txt renamed_file.txt

rm renamed_file.txt



FILE VIEWING

cat file1.txt

head file1.txt

tail file1.txt



PERMISSIONS

ls -l


(Linux Commands Screenshots)
<img width="1600" height="150" alt="ec9d609e-7217-4d71-928b-c163a45850c0" src="https://github.com/user-attachments/assets/cd33862a-694d-4cbf-917e-069f6c8938d9" />
<img width="1542" height="156" alt="c57657dd-b331-4a2d-841f-4062a231306d" src="https://github.com/user-attachments/assets/92698545-5e0b-4b38-ae7c-f544b989f202" />
<img width="1560" height="61" alt="cbf92438-d941-4557-8820-fd19d8bf97f6" src="https://github.com/user-attachments/assets/6da0eac7-ee97-4682-befb-6435e1b021d8" />
<img width="1542" height="156" alt="c57657dd-b331-4a2d-841f-4062a231306d" src="https://github.com/user-attachments/assets/98a2bbbb-34d4-4b3f-814e-2f0f5e51d1c7" />
<img width="1481" height="74" alt="c2f22cfc-4a35-42dd-a115-56bed72eebc3" src="https://github.com/user-attachments/assets/74bf49a5-d308-41ac-8465-45b375595572" />
<img width="1581" height="60" alt="970306c7-3816-4548-bbf2-ee6ced7defc6" src="https://github.com/user-attachments/assets/19fff8f4-696d-4e41-a865-f28bc4ea5897" />
<img width="1491" height="100" alt="19542af0-21e2-4e5e-a82d-bf6e5a33dfa1" src="https://github.com/user-attachments/assets/72508f9c-cfb8-4940-b671-b60d5a4bdb3f" />
<img width="1507" height="52" alt="92aaa1c3-179d-4a2e-b591-493dea67cf5f" src="https://github.com/user-attachments/assets/6292b6e8-277f-4651-b2fb-51d78423b0ff" />
<img width="1589" height="127" alt="50f7de5c-dcec-40a7-8a4c-af97ed0e02b3" src="https://github.com/user-attachments/assets/27976bcd-e04d-4fad-b03b-f69346f751eb" />


SCP FILE TRANSFER:

Server-Local:

scp root@159.65.222.96:/tmp/assignment_work/testfile.txt .

Local-Server:

scp testfile.txt root@159.65.222.96:/tmp/assignment_work/

(SCP Transfer Evidence)

<img width="1595" height="54" alt="e4a435c5-605b-4e87-ad5d-df647566897f" src="https://github.com/user-attachments/assets/1e4f88a3-60bc-4d04-bf7e-5d61f12e4271" />
<img width="1529" height="52" alt="2f155847-6496-4ef6-a82b-350f96308a23" src="https://github.com/user-attachments/assets/ffd4ff21-b4f5-4b89-b157-a214bfb354b5" />
<img width="1529" height="52" alt="2f155847-6496-4ef6-a82b-350f96308a23" src="https://github.com/user-attachments/assets/7ed3d63b-a0ea-41b8-b024-36eded5b53e4" />


PROJECT STRUCTURE

linux-database-assignment/
│
├── README.md
│
├── screenshots/
│   ├── linux_commands/
│   ├── database_setup/
│   └── scp_transfer/
│
├── sql/
│   └── staging_schema.sql
│
└── docs/
    └── assignment_notes.md


KEY SKILLS

-Linux command-line proficiency

-File and directory management

-User permissions management

-PostgreSQL database administration

-Schema creation and management

-CSV data ingestion

-Data validation using SQL

-Secure file transfer using SCP

-GitHub project documentation



📌 KEY LEARNING OUTCOMES

-Linux file system navigation

-File permissions and management

-PostgreSQL schema creation

-Data ingestion into staging layer

-Secure file transfer using SCP

AUTHOR :
Angellicah Wairimu

Data Science | Data Engineer
