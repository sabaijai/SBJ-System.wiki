# Table of contents
<!--ts-->
   [1. INTRODUCTION](#1-INTRODUCTION)
   
   [1.1. Purpose](#11-Purpose)
   
   <!--[1.2. Scope of Project](#ScopeofProject)
   
   <!--[1.3. Glossary](#)

   <!--[1.4. Overview of the Document](#)-->

   [2. OVERALL DESCRIPTION](#2-OVERALL-DESCRIPTION)

   [2.1. System Environment](#21-System-Environment)

   [2.1.1. System Use Case](#211-System-Use-Case)
   
   [2.1.2. Beauty Use Case](#)

   [2.2. Functional Requirements Specification](#)

   [2.2.1. Register](#221-Register)

   [2.2.2. Log in to the system](#222-Log-in-to-the-system)

   [2.2.3. Create a profile](#223-Create-a-profile)

   [2.2.4. Create an application](#224-create-an-application)

   [2.2.5. View Application](#225-view-applaction)
   
<!--te-->

# 1. INTRODUCTION
## 1.1. Purpose
# 2. OVERALL DESCRIPTION
## 2.1. System Environment
### 2.1.1 System Use Case
![](https://github.com/sabaijai/SBJ-System/blob/master/images/system-usecase.png)

### 2.1.2 Beauty Use Case
![](https://github.com/sabaijai/SBJ-System/blob/master/images/beauty-usecase.png)


## 2.2. Functional Requirements Specification
### 2.2.1. Register

| **Use Case Name** | Register |
|---|---|
| **Actors**| Guest |
| **Description** | For guest who wants to register to the customer for applying for loan |
| **Pre-Condition**| |
| **Main Success scenario**| 1. Press "Register".<br>2. Fill _Mobile number_.<br>3. Select "Request OTP".<br>4. Fill in _OTP_.<br>5. Fill _password_ twice for confirming.<br>6. Press 'Register'.|
| **Post-Condition** | The account for this guest will be created. |
| **Extension** |  |

### 2.2.2. Log in to the system

| **Use Case Name** | Log in to the system|
|---|---|
| **Actors**| All user |
| **Description** | For authenticating a user to access the system. |
| **Pre-Condition**| User must have a registered account. |
| **Main Success scenario**| 1. Fill 'mobile number'.<br> 2. Fill 'password'.<br> 3. Press "Log In". |
| **Post-Condition** | User can access to the system. |
| **Extension** |  |

### 2.2.3. Create a profile

| **Use Case Name** | Create a profile|
|---|---|
| **Actors**| Customer, Marketing |
| **Description** | Create customer profile. |
| **Pre-Condition**| User must be logged in to the system already. |
| **Main Success scenario**| 1. Press "My Profile"<br> 2. Fill in ID Card information<br> 3. Fill in personal information.<br> 4. fill in work information.<br> 5. Fill in credit information. |
| **Post-Condition** | User have customer information on system|
| **Extension** |  |

### 2.2.4. Create an application

| **Use Case Name** | Create an application |
|---|---|
| **Actors**| Customer, Marketing |
| **Description** | Fill in the loan amount and select length, interest, monthly instalment |
| **Pre-Condition**| Customer must have a profile|
| **Main Success scenario**| 1. Fill in loan amount.<br> 2. Select length and interest.<br> 3. Press "Apply". |
| **Post-Condition** | Application is created. |
| **Extension** |  |

### 2.2.5. View Application

| **Use Case Name** | View Application |
|---|---|
| **Actors**| Credit |
| **Description** | For credit review data and analyse credit information  |
| **Pre-Condition**| |
| **Main Success scenario**| 1. Select "View" on an application that wants to view.<BR> 2. Calculate credit score.<br>|
| **Post-Condition** | Application status had changed to "Approved" |
| **Extension** |  |

### 2.2.x. 

| **Use Case Name** | |
|---|---|
| **Actors**| |
| **Description** | |
| **Pre-Condition**| |
| **Main Success scenario**| |
| **Post-Condition** | |
| **Extension** |  |