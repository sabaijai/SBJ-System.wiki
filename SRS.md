{{>toc}}


h1. 2 OVERALL DESCRIPTION

h2.	2.1 Business Architecture

h3. 2.1.1 Business workflow

!SBJ-GCAP.png!

h3. 2.1.2 High-level workflow

!flowchart.png!

h2. 2.2. System Environment

h3. 2.2.1. System Use Case

!yuml.png!

h2. 2.3. Functional Requirements Specification

h3. 2.3.1. Register

|*Use Case Name*|##45 Register|
|*Actors*|Guest|
|*Description*|For the guest who wants to be registered to the customer for applying for loan|
|*Pre-Condition*||
|*Main Success scenario*|1. Press "Register".
2. Fill Mobile number.
3. Select "Request OTP".
4. Fill in OTP.
5. Fill password twice for confirming.
6. Press 'Register'.|
|*Post-Condition*|The account for this guest will be created.|
|*Extension*||
|\2.*User Story*|
|\2. #46 As a customer, I want to register with OTP verify via SMS or Email, so that I can have an account.|

h3. 2.3.2. Log in to the system

|*Use Case Name*|Log in to the system|
|*Actors*|All user|
|*Description*|For verifying a user to gain access to the system.|
|*Pre-Condition*|User must have a registered account.|
|*Main Success scenario*|1. User fill 'username' and 'password'.
2. Press "Log In".
3. The user is authenticated against the credentials.
4. If the authentication is successful, the default dashboard screen and the privileged menu is presented.|
|*Post-Condition*|The dashboard screen and the privileged menu are available to the user.|
|*Extension*||

h3. 2.3.3. Create a profile

|*Use Case Name*|##30 Create a profile|
|*Actors*|Customer, Marketing|
|*Description*|Create a customer profile.|
|*Pre-Condition*|User must be logged in to the system|
|*Main Success scenario*|1. Press "My Profile"
2. Fill in ID Card information
3. Fill in personal information.
4. fill in work information.
5. Fill in credit information.|
|*Post-Condition*|User have customer information on system|
|*Extension*||
|\2.*User Story*|
|\2. #31 As Marketing, I want to create a customer profile, so that I can use it for creating an application.
#47 As a Customer, I want to fill in profile like A wizard, so that I don't want to fill the whole of detail in one time. |

h3. 2.3.4. Create an application

|*Use Case Name*|##30 Create an application|
|*Actors*|Customer, Marketing|
|*Description*|Fill in the loan amount and select length, interest, monthly installment.|
|*Pre-Condition*|Customer must have a profile.|
|*Main Success scenario*|1. Fill in loan amount.
2. Select length and interest.
3. Press "Apply".|
|*Post-Condition*|Application is created.|
|*Extension*||
|\2.*User Story*|
|\2. #34 As Marketing, I want to create an application, so that I can use for applying for the loan.|

h3. 2.3.5. View Application

|*Use Case Name*|##35 View Application|
|*Actors*|Credit|
|*Description*|For credit review data and analyze credit information.|
|*Pre-Condition*|Customer must have a profile.|
|*Main Success scenario*|1. Select "View" on an application that wants to view.
2. Calculate credit score.|
|*Post-Condition*|Application status had changed to "Approved".|
|*Extension*||
|\2.*User Story*|
|\2.|

h3. 2.3.6. Search credit information

|*Use Case Name*|##36 Search credit information.|
|*Actors*|Credit|
|*Description*|User search customers to view customer credit information.|
|*Pre-Condition*|User must be logged in to the system and have privileges to view credit information.|
|*Main Success scenario*|1. User fill in required search criteria.
2. If matched to customer in database, the customer who was in our database is shown.
  2.1. User select customer to view history credit information.
  2.2. History credit information in our database is shown
  2.3. User select "view recent" on NCB.
3. Search and show customers from NCB.
4. User select view credit information from NCB.
5. Save and show current credit information from NCB.|
|*Post-Condition*|Application is created.|
|*Extension*||
|\2.*User Story*|
|\2. #37 As Credit Analysis, I want to search user’s credit information on NCB, so that I can view amount of loan, payment history.
#38 As Credit Analysis, I want to save user’s credit information, so that I can view again.|

h3. 2.3.7. Disburse

|*Use Case Name*|##39 Disburse.|
|*Actors*|Credit|
|*Description*|User Upload disburse file and convert to contract and customer and send it to Xero system.|
|*Pre-Condition*|User must be logged in to the system and have privileges to disburse.|
|*Main Success scenario*|1. User upload disburses file.
2. The system converts the file to account and customer and show us.
3. User reviews data and save to SBJ database.
4. User submits to send data to Xero system.
3. Search and show customers from NCB.
4. User select view credit information from NCB.
5. Save and show current credit information from NCB.|
|*Post-Condition*||
|*Extension*||
|\2.*User Story*|
|\2. #40 As Accounting, I want to import disburse excel file from GCAP, so that I can transform data to contract and customer, and transfer to Xero system.|

h3. 2.3.8. Generate billing

|*Use Case Name*|##41 Generate billing.|
|*Actors*|Credit|
|*Description*|Export billing data for upload to 2C2P for send to customer by SMS.|
|*Pre-Condition*||
|*Main Success scenario*|1. Upload file or get data from 2C2P API
2. System mapping between payment and contract.
3. User review matching data.
4. User save data to database, transfer data to Xero.
5. Export data as file for GCAP Factory.|
|*Post-Condition*||
|*Extension*||
|\2.*User Story*|
|\2. #42 As Operation, I want to export billing data file, so that I can upload to 2C2P for send billing via SMS.|

h3. 2.3.9. Receive Payment

|*Use Case Name*|##43 Receive Payment.|
|*Actors*|Accounting|
|*Description*|Import payment data from 2C2P export to XERO and export as file for GCAP Factory.|
|*Pre-Condition*|Customer make a payment at 2C2P.|
|*Main Success scenario*|1. Upload file or get data from 2C2P API
2. System mapping between payment and contract.
3. User review matching data.
4. User save data to database, transfer data to Xero.
5. Export data as file for GCAP Factory.|
|*Post-Condition*||
|*Extension*||
|\2.*User Story*|
|\2. #44 As Operation, I want to import payment file, so that I can save payment to database and export to Xero system.|