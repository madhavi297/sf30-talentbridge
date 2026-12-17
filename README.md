# TalentBridge – Recruitment Management System

A Salesforce-based recruitment management application designed to streamline job openings, candidate management, applications, recruiter operations and hiring workflows.

## Project Overview

TalentBridge is a fictional Hyderabad-based staffing agency that connects IT professionals with client companies. This project focuses on developing a centralized recruitment management solution using Salesforce.

The implementation follows a structured, progressive approach, covering Salesforce administration, data modelling, automation, development, security and AI capabilities.

## Technology Stack

- Salesforce Platform
- Salesforce Developer Edition
- Salesforce Lightning Experience
- Apex
- SOQL
- Lightning Web Components (LWC)
- Salesforce Flow
- Git and GitHub

*Technologies will be incorporated as the project progresses.*

---

# Implementation & Learning Log

## Chapter 1 – Salesforce Environment & Business Foundation

### Unit 1.1 – Development Environment Setup

**Scope:**
- Created a Salesforce Developer Edition org.
- Configured organization details and regional settings.
- Explored Salesforce Lightning Experience and Setup.
- Identified the Salesforce edition and development environment.

**Key Learning:** Understanding the Salesforce development environment and navigating its administrative features.

### Unit 1.2 – Understanding the Business Domain

**Business Scenario:** TalentBridge recruitment operations.

**Scope:**
- Identified client companies as Accounts.
- Explored the standard Account object.
- Understood how Salesforce standard objects support CRM operations.

**Key Learning:** Mapping real-world business entities to Salesforce standard objects.

### Unit 1.3 – Initial Client Data Setup

**Scope:**
- Created Nimbus Software as a client Account.
- Created Orbit Fintech as a client Account.
- Added basic company information.

**Key Learning:** Creating and managing business records using Salesforce standard objects.

### Unit 1.4 – Development Documentation & Storage

**Scope:**
- Established a GitHub repository for project documentation.
- Started tracking implementation progress.
- Explored Salesforce data storage usage.

---

## Chapter 2 – Recruitment Data Model & Custom Objects

### Unit 2.1 – Creating the Job Opening Object

**What I worked on:**
- Created a custom object called Job Opening to manage job vacancies received from client companies.
- Set Job Title as the record name.
- Enabled Reports, Activities and Search.
- Created a custom tab to access Job Opening records.

**What I learned:** How to create a custom object in Salesforce and when to use custom objects for business requirements.

### Unit 2.2 – Creating Fields & Relationships

**What I worked on:**
- Created a Client field using a Lookup Relationship with the Account object.
- Created a Status picklist with Open, On Hold and Closed values.
- Set Open as the default status.
- Created a Min Experience field using the Number data type.

**Fields created:**

| Field | API Name | Data Type |
|---|---|---|
| Client | `Client__c` | Lookup(Account) |
| Status | `Status__c` | Picklist |
| Min Experience | `Min_Experience__c` | Number(2,1) |

**What I learned:** How Lookup Relationships connect custom objects with standard objects, and how field labels and API names are used in Salesforce.

### Unit 2.3 – Adding Job Records & Creating List Views

**What I worked on:**
- Added Salesforce Developer, QA Engineer and Java Lead job openings.
- Associated each job with its respective client Account.
- Updated job statuses and minimum experience requirements.
- Created an Open Jobs list view to display only open vacancies.
- Configured the list view columns to show Job Title, Client and Min Experience.
- Checked the related Job Openings under the Nimbus Software Account.

**What I learned:** How to create records, filter them using list views and view related records through Lookup Relationships.

### Key Concepts Practised
- Salesforce Custom Objects and Fields
- Lookup Relationships
- Picklist and Number Fields
- Field Labels and API Names
- List Views and Filters
- Account Related Lists

**Chapter Outcome:** Built the initial job management structure for TalentBridge to organize client job openings in Salesforce instead of tracking them through spreadsheets.

## Upcoming Chapters

- Chapter 2 – Recruitment Data Model & Custom Objects
- Chapter 3 – Relationships & Application Management
- Chapter 4 – Data Quality & Validation
- Chapter 5 – Salesforce Security & Access Control
- Chapter 6 – Business Process Automation
- Chapter 7 – Salesforce Development with Apex & SOQL
- Chapter 8 – Lightning Web Components
- Chapter 9 – Advanced Recruitment Workflows
- Chapter 10 – Testing, Integration & AI Capabilities

*Chapter contents will be updated as implementation progresses.*

---

## Project Objectives

- Build a functional recruitment management application.
- Apply Salesforce administration and development concepts.
- Implement scalable data models and business workflows.
- Practise secure Salesforce development.
- Maintain implementation documentation and practical code in GitHub.

## Repository Purpose

This repository documents the architecture, configuration, implementation decisions, practical exercises and source code developed throughout the TalentBridge project.
