# Requirements
## Functional Requirements
* Victims should be able to report an incidence through sending sms alert to the system
* The organization should be able to get a notification of the report sent by the victim
* The organization should be able to open a new case for the victim
* The organization should be able to update the case as it proceeds
## Non-Functional Requirements:
* The system should be highly available. This is required because the victims should be able to report the incidences anytime
* The case and report information should be highly secure and only accessible to a few
## Extended Requirements:
* Analytics; e.g., how many times an incidence happens, age, etc
* Our service should also be extensible to other organizations.
# System APIs
create_reportURL(phone_number, victim_name=None,  perpetrator=None, location=None, age=None, info)
## Parameters:
* phone_number(string): The phone number used.
* victim_name (string): The victim’s names.
* perpetrator_name (string): The perpetrator’s names.
* location (string): The location
* age (string): Victim’s age
Info: any other information


# Database Design
* A few observations about the nature of the data we will store:
* We need to store thousands of records and some files.
* There are high relationships between records.
* Our services might be both is write and read-heavy.
## Database Schema:
We would need five tables for storing:
### reports
* info varchar
* report_date DateTime
* case_opened boolean
* incidences
* peritraumatic_fear boolean
* Injury boolean
* rape_type var
* memory_of_rape boolean
* perpetrator_intimate_partner boolean
* perpetrator_a_stranger boolean
* prior_rape_history boolean
* history_of_previous_rape boolean
### Cases
* victim [ForeignKey, Victim]
* perpetrator [ForeignKey, Perpetrator, on_delete=models.CASCADE, null=False)
* incidence [ForeignKey, Incidence]
* reported_case [ForeignKey, Report]
* date DateTime
* location varchar
* reported_to varchar
* case_no varchar
* lawyer  varchar
* police_station varchar
* court  varchar
### victims
* first_name varchar
* last_name varchar
* middle_name varchar
* location varchar
* date_of_birth date
### perpetrators
* first_name varchar
* last_name varchar
* middle_name varchar
* location varchar
* national_id_number varchar
We need to use relationships between objects – an SQL would be a better choice
# Basic System Design and Algorithm
The problem we are solving here is, how to save the reported incidences and cases.
We’ll explore the following solutions:
* Capture the reported incidence
* Capture the incidences from the investigators
* Capture the Cases from the lawyers
* Capture the reported incidence
The incidence will be captured by sending an SMS to a provided API. The API will capture all the info, the date. The information can be broken down into name and location. We'll be using Africa's talking service for the SMS.
The notifications when a message is sent to our shortcode will immediately be saved to our application. The notifications will be sent to the callback URL so we can set on our application for the given product. We will set our application’s callback URLs from the dashboard.

### Notifications are POST requests
Notifications will be sent as POST requests and we can read the data sent from the form fields of the request. This is the basic algorithm

// **still working on it**

### Capture the incidences from the investigators
The investigators should get a notification when a new incidence has been reported. They should be able to log into the system and add information on the incidence they have investigated. This will be through the web application. The incidence information should include general information as well as files, audios and other materials.
### Capture the Cases from the lawyers
The paralegals should get a notification when a new incidence has been captured. They should be able to log into the system, open a new case for the incidence and add information on the case as it happens. This will be through the web application. The case information should include general information.
