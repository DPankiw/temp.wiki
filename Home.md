***
# 1. Instance tables
One record in each table for ea***
# 1. Instance tables
One record in each table for each instance (organization/ school).

`Instance` is the main table. Schools that are not using SchoolCloud any longer aren't deleted, their "Active" column is set to false.

<details>
<summary>Instance settings tables</summary>

There is one general instance settings table (`InstanceSetting`) and a number of specific settings tables -- named "InstanceSetting" + ... 

* Application
* Billing
* Email
* Enrolment
* HomeSchooling
* Label
* Parent
* PASI
* ProgramPlan
* Schedule
* Student
* Teacher
* User

</details>

<details>
<summary>Sampling of the other tables that have (or can have, as sometimes it's optional) InstanceIDs</summary>

* `ApplicationStatus`\^
* `AssessmentType`\^
* `AuditRecord`
* `AverageQueue`\*
* `CommentBank`^
* `ContactInfo`
* `ContactType`^
* `CoreAlert`
* `CourseInfo`
* `DocumentCategory`^
* `EmailQueue`*
* `Family`
* `FileStatus`^
* `FileType`^
* `Indicator`^
* `IndicatorType`^
* `InstanceStatistic`
* `Location`
* `LogEntry`
* `MarkInfoStatus`^
* `MarkInfoType`^
* `NoteType`^
* `Organization`
* `OrganizationType`
* `PASIUpdateQueue`
* `PaymentType`
* `PhysicalRoom`
* `Referral`
* `ReferralType`
* `ScheduleSetting`
* `SearchIndexQueue`*
* `SectionDate`
* `SectionInfo`
* `SpecificOutcome`
* `StudentRecordDocument`
* `TransportationType`
* `UserProfile`


\^setup/code tables  
\*queue tables ([see](https://github.com/DPankiw/temp/wiki#17-queue-tables))

</details>

***

# 2. Hard-coded data

A couple of examples of Hard-coded data:

Codes for Authorities and Schools are in `Model\DBClasses\Instance\Instance.cs`
 
Non-school days are in `\Model\Extensions\DateTimeExtensions.cs` 

* `HolidayAllSchools` (array of datetimes)
* `Holidays` (dictionary – instanceId & (its) array of datetimes)

***

# 3. Users

## 3.1 Tables

`AspNetUsers` & `UserProfile`  
`AspNetRoles` holds all User roles, disciplines  
`AspNetUserRoles` for `AspNetUsers`-`Roles`  

## 3.2 Roles
These roles aren't available for editing in SchoolCloud, but determine  which button users are shown on the User page:  
| id           | name          |
| ------------:|---------------|
| 40           | Parent        |
| 41           | Student       |
| 1084         | Organization  |

&nbsp;

Most are check/set to allow, but two are check/set to disallow/restrict:
| id           | name                        |
| ------------:|-----------------------------|
| 25           | Only Sees Assigned Students |
| 1099         | Cannot See Student Notes    |


Note that just giving the Admin role, doesn’t give access to all parts of SchoolCloud (doesn't override every other setting (so not a "super user")).


# 4. Special table fields

A couple of special table fields are used in some tables to allow for soft deletion and/or hiding or records.
<details>
<summary>Tables with soft deleted records (have IsDeleted column)...</summary>

* `CourseEnrolmentInfo`
* `CourseSection`
* `CourseSectionPhysicalRoom`
* `CredentialRequirementExemptionInfo`
* `EnrolmentUser`
* `EvaluatedMarkInfo`
* `ExamInfo`
* `ExamMarkInfo`
* `ExamSittingInfo`
* `File`
* `ReferralUserProfile`
* `ResponsibleSchool`
* `RoomUser`
* `SectionInfo`
* `StudentExternalCredentialInfo`
* `StudentSchoolEnrolment`

</details>
<details>
<summary>Tables with records that can be hidden (have Invisible column)...</summary>

* `CourseEnrolmentInfo`
* `EvaluatedMarkInfo`
* `Referral`
* `SectionInfo`
* `StudentInfo`
* `StudentRecordDocument`
* `StudentSchoolEnrolment`

</details>




# 5. Students

Main table: `StudentInfo`

Student IDs:  
* Internal Student ID - not shown in SchoolCloud - unique across all Instances 
    * `StudentInfo.Id` & foreign keys are `StudentInfoId`

* External Student ID - unique per Instance - shown in SchoolCloud
    * `Child.StudentIdExternal`
&nbsp;
ASN is the Alberta Student Number ([see](https://learnerregistry.ae.alberta.ca/))

&nbsp;

Student Names: (Alias/IsPreferred, Legal)
* `StudentName` (`.IsPreferred`) & `StudentIdentificationInfo`

    * legal name is where `StudentName.Id = StudentIdentificationInfo.StudentNameId`
	

Phone Number(s): (Preferred & Type)
* `StudentPhoneNumber` (`.IsPreferred`) & `PhoneNumber` & `PhoneType` (Home / Mobile)


Student Address(es): (Preferred & Type)
* `StudentAddress` (`.IsPreferred`) & `Address` & `AddressType `(Mailing / Delivery / Physical)

&nbsp;

Additional Notes:

Finding our/internal studentID from SchoolCloud page
using Dev Tools, search for "parentID"

Applications are also stored in `StudentInfo`, so to exclude them:
`StudentInfo.StateProvinceId <> 'isApplication'`

To get the instanceID for a student: Child --> Family



# 6. Child, Family, FamilyMember tables

## 6.1 Child
<details>
<summary>Other Child tables</summary>

* `ChildCareSubsidyType`
* `ChildCountry`
* `ChildCulture`
* `ChildEmergencyContact`
* `ChildHomeSchooling`
* `ChildMedical`
* `ChildMedicalBehavior`
* `ChildMedicalConcern`
* `ChildParentPriority`
* `ChildTransportation`
* `ChildTransportationMedicalType`
* `ChildWelfareType`

</details>

&nbsp;


## 6.2 Family

`Id` = internal Id = unique across all Intances  
`FamilyIdExternal` = unique per Instance

<details>
<summary>Other Family tables</summary>

* `FamilyEnrolment`
* `FamilyIncomeType`

</details>

&nbsp;

## 6.3 FamilyMember

Parent/Guardians have `.ParentGuardianNum <> 0`

Relationship noted by `.RelationshipId` (`Relationship` table)

Note: Parents/Guardians set up here are not the same as Parent User accounts - but they are (can be) linked

* the link is `FamilyMember.UserProfileId = UserProfile.Id`

<details>
<summary>Other FamilyMember tables</summary>

* `FamilyMemberApplication`
* `FamilyMemberCitizenship`
* `FamilyMemberCulture`

</details>


# 7. Contacts

`ContactInfo` & `ContactType`

<details>
<summary>ContactType table</summary>

| Id  | Code              |
| --:|-------------------|
| 1  | Tutor             |
| 2  | Subscription      |
| 3  | Volunteer         |
| 4  | Transportation    |
| 5  | Organization      |
| 6  | Day Home Provider |
| 7  | Location          |
| 8  | Individual        |
| 9  | Church*           |

*instance specific

</details>


<details>
<summary>ContactInfo is linked to from...</summary>

      
| Table                  | Column                           |
| -----------------------|----------------------------------|
| ChildEmergencyContact  | ContactInfoId                    |
| ChildTransportation    | DaycareContactInfoId             |
| ChildTransportation    | DaycareDropoffContactInfoId      |
| ChildTransportation    | DaycarePickupContactInfoId       |
| ChildTransportation    | DropoffContactInfoId             |
| ChildTransportation    | PickupContactInfoId              |
| ContactRole            | ContactInfoId                    |
| ContactTimeSpent       | ContactInfoId                    |
| EnrolmentHomeSchooling | ContactInfoId                    |
| EnrolmentHomeSchooling | PreviousSchoolBoardContactInfoId |
| FamilyMember           | ContactInfoId                    |
| InstanceSetting        | ContactInfoId                    |
| Location               | PreferredContactInfoId           |
| Physician              | ContactInfoId                    |
| Referral               | PrimaryContactInfoId             |
| Referral               | SecondaryContactInfoId           |
| UserProfile            | ContactInfoId                    |

</details>



# 8. Tables by (or related to) School Year

## 8.1 School Year Terms

`SectionTerm` & `ScheduleSetting` & `SectionDate`


### 8.1.1 SectionTerm
Holds types of "Terms" (schoolyear time chunks/periods) that don't change

<details>
<summary>SectionTerm records</summary>

| Id | Code       |
| --:|------------|
| 1  | Semester1  |
| 2  | Semester2  |
| 3  | Quarter1   |
| 4  | Quarter2   |
| 5  | Quarter3   |
| 6  | Quarter4   |
| 7  | FullYear   |
| 8  | Summer     |
| 9  | Continuous |
| 48 | Trimester1 |
| 49 | Trimester2 |
| 50 | Trimester3 |

</details>


### 8.1.2 ScheduleSetting
Holds current schoolyear only, by instanceId and school's different schedules if they differ (eg Elementary, Junior High, High School)

`.CurrentSectionTermId`   
3 comma delimited TermIds (x,y,z) -- normally:   
x = TermId for fullyear (7)   
y = TermId for current semester (sem1, sem2 --> ids: 1,2)    
z = TermId for current quarter (q1, q2, q3, q4 --> ids: 3,4,5,6)

z is also used in:  
`.DefaultSectionTermId`  
`.CurrentReportCardTermId`   



### 8.1.3 SectionDate
Holds start and end dates for Terms - by instance and schoolyear & SectionTermId  
These are (can be) set in SchoolCloud: Under Admin > Settings > Section Term 





## 8.2 School Enrolments

`StudentSchoolEnrolment` – created yearly (or for length of time student is at the school during schoolyear - with some exceptions)

`HeadStartEnrolment` - see https://github.com/kmichetti/CFIS/wiki/Tips,-Hotkeys,-Commands,-Etc.#naming-convention-notes

`ExtendedSchoolEnrolmentInfo` - a few additional fields


Note: Applications are also stored in `StudentSchoolEnrolment`, so to exclude them:
`StudentSchoolEnrolment.StateProvinceId <> 'isApplication'`


## 8.3 Applications / Registrations

Not every school uses SchoolCloud for these – see `InstanceSetting.UseApplications`

Wording used ("Application", "Registration", other):
`InstanceSettingApplication` `.Label`, `.ApplicationLabel`


Application process details (which can vary between instances):

* New application(s) (generated by school – individually or batch job) or by Parents (who have SchoolCloud accounts or anonymously) are created

* School accepts application (here fields that are different on application can be chosen to overwrite student record(s))

* PDF of application is created

* A new Student Enrolment is created -- and enrolment syncs to PASI


Note: Applications are also stored in `StudentInfo` and `StudentSchoolEnrolment`, so to target them:
`StudentSchoolEnrolment.StateProvinceId = 'isApplication'`
`StudentInfo.StateProvinceId = 'isApplication'`


## 8.4 Sections – Courses

Tables:   
`SectionInfo`   
`CourseSection`    
	`CourseSectionSchedule`    
	`CourseSectionTeacher`    
`CourseInfo`   
`CourseEnrolmentInfo`   
`CourseEnrolmentStatus`   
`StudentSchoolEnrolment`    

insert diagram??



## 8.5 Attendance

Tables:   
`AttendanceDay`  
`AttendanceRoom`  
`AttendancePeriod`  
`StudentAttendance`  
`AttendanceStatus`  



insert diagram??




## 8.6 Report Cards

Based on various templates

A good place to start debugging report card issues is:
\Website\Views\Teacher\ReportCard\DisplayTemplates\ReportCardModel.cshtml


# 9. Notes

Tables:  
`Note`  
`NoteStudent`  
`NoteType`  
`NoteUserProfile`  


insert diagram??



# 10. Files

Tables:  
`File`    
`StudentRecordDocument`*      
`FileType`    
`DocumentCategory`    

*used if syncing with PASI

&nbsp;

Storage locations for files:  
server: \\Sis2\c$\SchoolCloud\Files\Production  
local: C:\SchoolCloud\Files\LocalDev  

* If file attached to student record (`File.ChildId is not null`),
then in subfolder named as ChildId

* If file attached to student enrolment (  `File.StudentSchoolEnrolmentId is not null`),
then in subfolder ChildId; in subfolder named as  StudentSchoolEnrolment.RefId

* User Profile Signature file 
(`File.UserProfileId is not null and File.Filename like '%signature%'`), then in folder "UserProfile"; in subfolder named as UserProfileId

&nbsp;


For student applications, files attached work the same way, but use the Ids from `Child` and `StudentSchoolEnrolment` tables where `.StateProvinceId = 'isApplication'`


insert diagram??





# 11. Audit and Log tables

Log tables: `LogEntry` & `LogOccurrence`
<details>
<summary>SQL files in Solution...</summary>

* SC_After Hour Queries.sql
* SC_CommonQueries.sql

</details>

Audit tables: `AuditRecord` & `AuditRecordProperty`
<details>
<summary>SQL files in Solution...</summary>

* SC_CommonQueries.sql
* SC_Marks.sql
* SC_UncommonQueries.sql

</details>


In SchoolCloud, history can be viewed...

* in its entirety: Admin -> History
by student: 

* Student-specific: Student page > Records (top tab) > History (side tab)

* Record-specific: any row that shows a pencil icon





                                                               
# 12. Queue tables

Tables that are queues for various processes

* `AverageQueue`
* `EmailQueue`
* `IDCardQueue`
* `PASIUpdateQueue`
* `SearchIndexQueue`

Useful SQL queries for these tables can be found in (+=link to my section on this?)



# 13. Sql queries in solution

<details>
<summary>In Model\SQL\ folder</summary>

* Find Values.sql
* SC_After Hour Queries.sql
* SC_Application.sql
* SC_Attendance.sql
* SC_Billing.sql
* SC_CommonQueries.sql
* SC_File.sql
* SC_Marks.sql
* SC_Student & School Enrolment.sql
* SC_UncommonQueries.sql

</details>


# 14. Solr

Basics – Solr is a search server built on top of Apache Lucene, an open source, Java-based, information retrieval library. It is designed to drive powerful document retrieval applications. 

Solr indexes/files are built that denormalize the SchoolCloud database.

Solr Admin - a Web interface that provides online access to many Solr configuration options and features.
Overview of the Solr Admin UI
https://solr.apache.org/guide/6_6/overview-of-the-solr-admin-ui.html

<details>
<summary>List of SchoolCloud's Solr Cores</summary>

1) attendance
2) audit
3) budget
4) course
5) courseenrolment
6) evaluatedmark
7) file
8) note
9) organization
10) referral
11) schoolenrolment
12) searchable
13) student
14) user
15) useractivity
16) workitem

</details>


In SchoolCloud Admin there are batch jobs to rebuild them.


Running Admin > rebuild indexes on/against...

* Production website in browser --> adds/updates SIS2 indexes/documents with connected site’s data.

* Running Solution and simulating production --> adds/updates your local indexes/documents with the connected clients data.

* Running Solution against local DB --> adds/updates your local indexes/documents with your local DB data.


https://github.com/kmichetti/CFIS/wiki/Development-Notes#using-solr-admin-to-delete-indices

https://github.com/kmichetti/CFIS/wiki/Development-Notes#solr-query-syntax




# 15. PASI (Alberta Education's Provincial Approach to Student Information)

## 15.1 Basic Information
The primary objective of the Provincial Approach to Student Information (PASI) system is to securely share Student information with those stakeholders who need it. 

More info in SC help (https://schoolcloud.ca/Help) - mostly under Student tab, but some in FAQ as well.

PASI Wiki: ( https://extranet.education.alberta.ca/pasidevnet/Docs/Business/start.html )

Validation Rules (for Error codes, etc): ( https://extranet.education.alberta.ca/pasidevnet/Docs/Business/validation_rules.html )


<details>
<summary>Tables that have "IncludeInSynchronization"</summary>

* `CourseEnrolmentInfo`
* `CourseInfo`
* `EvaluatedMarkInfo`
* `SectionInfo`
* `StudentInfo`
* `StudentRecordDocument`
* `StudentSchoolEnrolment`

</details>




## 15.2 PASIprep

Tool used by schools, normally only when they don’t have a PASI-enabled SIS, but some SchoolCloud users still check it (and edit in there??)

<https://extranet.education.alberta.ca/pasidevnet/Docs/Business/pasiprep.html>






ch instance (organization/ school).

`Instance` is the main table. Schools that are not using SchoolCloud any longer aren't deleted, their "Active" column is set to false.

<details>
<summary>Instance settings tables</summary>

There is one general instance settings table (`InstanceSetting`) and a number of specific settings tables -- named "InstanceSetting" + ... 

* Application
* Billing
* Email
* Enrolment
* HomeSchooling
* Label
* Parent
* PASI
* ProgramPlan
* Schedule
* Student
* Teacher
* User

</details>

<details>
<summary>Sampling of the other tables that have (or can have, as sometimes it's optional) InstanceIDs</summary>

* `ApplicationStatus`\^
* `AssessmentType`\^
* `AuditRecord`
* `AverageQueue`\*
* `CommentBank`^
* `ContactInfo`
* `ContactType`^
* `CoreAlert`
* `CourseInfo`
* `DocumentCategory`^
* `EmailQueue`*
* `Family`
* `FileStatus`^
* `FileType`^
* `Indicator`^
* `IndicatorType`^
* `InstanceStatistic`
* `Location`
* `LogEntry`
* `MarkInfoStatus`^
* `MarkInfoType`^
* `NoteType`^
* `Organization`
* `OrganizationType`
* `PASIUpdateQueue`
* `PaymentType`
* `PhysicalRoom`
* `Referral`
* `ReferralType`
* `ScheduleSetting`
* `SearchIndexQueue`*
* `SectionDate`
* `SectionInfo`
* `SpecificOutcome`
* `StudentRecordDocument`
* `TransportationType`
* `UserProfile`


\^setup/code tables  
\*queue tables ([see](https://github.com/DPankiw/temp/wiki#17-queue-tables))

</details>

***

# 2. Hard-coded data

A couple of examples of Hard-coded data:

Codes for Authorities and Schools are in `Model\DBClasses\Instance\Instance.cs`
 
Non-school days are in `\Model\Extensions\DateTimeExtensions.cs` 

* `HolidayAllSchools` (array of datetimes)
* `Holidays` (dictionary – instanceId & (its) array of datetimes)

***

# 3. Users

## 3.1 Tables

`AspNetUsers` & `UserProfile`  
`AspNetRoles` holds all User roles, disciplines  
`AspNetUserRoles` for `AspNetUsers`-`Roles`  

## 3.2 Roles
These roles aren't available for editing in SchoolCloud, but determine  which button users are shown on the User page:  
| id           | name          |
| ------------:|---------------|
| 40           | Parent        |
| 41           | Student       |
| 1084         | Organization  |

&nbsp;

Most are check/set to allow, but two are check/set to disallow/restrict:
| id           | name                        |
| ------------:|-----------------------------|
| 25           | Only Sees Assigned Students |
| 1099         | Cannot See Student Notes    |


Note that just giving the Admin role, doesn’t give access to all parts of SchoolCloud (doesn't override every other setting (so not a "super user")).


# 4. Special table fields

A couple of special table fields are used in some tables to allow for soft deletion and/or hiding or records.
<details>
<summary>Tables with soft deleted records (have IsDeleted column)...</summary>

* `CourseEnrolmentInfo`
* `CourseSection`
* `CourseSectionPhysicalRoom`
* `CredentialRequirementExemptionInfo`
* `EnrolmentUser`
* `EvaluatedMarkInfo`
* `ExamInfo`
* `ExamMarkInfo`
* `ExamSittingInfo`
* `File`
* `ReferralUserProfile`
* `ResponsibleSchool`
* `RoomUser`
* `SectionInfo`
* `StudentExternalCredentialInfo`
* `StudentSchoolEnrolment`

</details>
<details>
<summary>Tables with records that can be hidden (have Invisible column)...</summary>

* `CourseEnrolmentInfo`
* `EvaluatedMarkInfo`
* `Referral`
* `SectionInfo`
* `StudentInfo`
* `StudentRecordDocument`
* `StudentSchoolEnrolment`

</details>




# 5. Students

Main table: `StudentInfo`

Student IDs:  
* Internal Student ID - not shown in SchoolCloud - unique across all Instances 
    * `StudentInfo.Id` & foreign keys are `StudentInfoId`

* External Student ID - unique per Instance - shown in SchoolCloud
    * `Child.StudentIdExternal`
&nbsp;
ASN is the Alberta Student Number ([see](https://learnerregistry.ae.alberta.ca/))

&nbsp;

Student Names: (Alias/IsPreferred, Legal)
* `StudentName` (`.IsPreferred`) & `StudentIdentificationInfo`

    * legal name is where `StudentName.Id = StudentIdentificationInfo.StudentNameId`
	

Phone Number(s): (Preferred & Type)
* `StudentPhoneNumber` (`.IsPreferred`) & `PhoneNumber` & `PhoneType` (Home / Mobile)


Student Address(es): (Preferred & Type)
* `StudentAddress` (`.IsPreferred`) & `Address` & `AddressType `(Mailing / Delivery / Physical)

&nbsp;

Additional Notes:

Finding our/internal studentID from SchoolCloud page
using Dev Tools, search for "parentID"

Applications are also stored in `StudentInfo`, so to exclude them:
`StudentInfo.StateProvinceId <> 'isApplication'`

To get the instanceID for a student: Child --> Family



# 6. Child, Family, FamilyMember tables

## 6.1 Child
<details>
<summary>Other Child tables</summary>

* `ChildCareSubsidyType`
* `ChildCountry`
* `ChildCulture`
* `ChildEmergencyContact`
* `ChildHomeSchooling`
* `ChildMedical`
* `ChildMedicalBehavior`
* `ChildMedicalConcern`
* `ChildParentPriority`
* `ChildTransportation`
* `ChildTransportationMedicalType`
* `ChildWelfareType`

</details>

&nbsp;


## 6.2 Family

`Id` = internal Id = unique across all Intances  
`FamilyIdExternal` = unique per Instance

<details>
<summary>Other Family tables</summary>

* `FamilyEnrolment`
* `FamilyIncomeType`

</details>

&nbsp;

## 6.3 FamilyMember

Parent/Guardians have `.ParentGuardianNum <> 0`

Relationship noted by `.RelationshipId` (`Relationship` table)

Note: Parents/Guardians set up here are not the same as Parent User accounts - but they are (can be) linked

* the link is `FamilyMember.UserProfileId = UserProfile.Id`

<details>
<summary>Other FamilyMember tables</summary>

* `FamilyMemberApplication`
* `FamilyMemberCitizenship`
* `FamilyMemberCulture`

</details>


# 7. Contacts

`ContactInfo` & `ContactType`

<details>
<summary>ContactType table</summary>

| Id  | Code              |
| --:|-------------------|
| 1  | Tutor             |
| 2  | Subscription      |
| 3  | Volunteer         |
| 4  | Transportation    |
| 5  | Organization      |
| 6  | Day Home Provider |
| 7  | Location          |
| 8  | Individual        |
| 9  | Church*           |

*instance specific

</details>


<details>
<summary>ContactInfo is linked to from...</summary>

      
| Table                  | Column                           |
| -----------------------|----------------------------------|
| ChildEmergencyContact  | ContactInfoId                    |
| ChildTransportation    | DaycareContactInfoId             |
| ChildTransportation    | DaycareDropoffContactInfoId      |
| ChildTransportation    | DaycarePickupContactInfoId       |
| ChildTransportation    | DropoffContactInfoId             |
| ChildTransportation    | PickupContactInfoId              |
| ContactRole            | ContactInfoId                    |
| ContactTimeSpent       | ContactInfoId                    |
| EnrolmentHomeSchooling | ContactInfoId                    |
| EnrolmentHomeSchooling | PreviousSchoolBoardContactInfoId |
| FamilyMember           | ContactInfoId                    |
| InstanceSetting        | ContactInfoId                    |
| Location               | PreferredContactInfoId           |
| Physician              | ContactInfoId                    |
| Referral               | PrimaryContactInfoId             |
| Referral               | SecondaryContactInfoId           |
| UserProfile            | ContactInfoId                    |

</details>



# 8. Tables by (or related to) School Year

## 8.1 School Year Terms

`SectionTerm` & `ScheduleSetting` & `SectionDate`


### 8.1.1 SectionTerm
Holds types of "Terms" (schoolyear time chunks/periods) that don't change

<details>
<summary>SectionTerm records</summary>

| Id | Code       |
| --:|------------|
| 1  | Semester1  |
| 2  | Semester2  |
| 3  | Quarter1   |
| 4  | Quarter2   |
| 5  | Quarter3   |
| 6  | Quarter4   |
| 7  | FullYear   |
| 8  | Summer     |
| 9  | Continuous |
| 48 | Trimester1 |
| 49 | Trimester2 |
| 50 | Trimester3 |

</details>


### 8.1.2 ScheduleSetting
Holds current schoolyear only, by instanceId and school's different schedules if they differ (eg Elementary, Junior High, High School)

`.CurrentSectionTermId`   
3 comma delimited TermIds (x,y,z) -- normally:   
x = TermId for fullyear (7)   
y = TermId for current semester (sem1, sem2 --> ids: 1,2)    
z = TermId for current quarter (q1, q2, q3, q4 --> ids: 3,4,5,6)

z is also used in:  
`.DefaultSectionTermId`  
`.CurrentReportCardTermId`   



### 8.1.3 SectionDate
Holds start and end dates for Terms - by instance and schoolyear & SectionTermId  
These are (can be) set in SchoolCloud: Under Admin > Settings > Section Term 





## 8.2 School Enrolments

`StudentSchoolEnrolment` – created yearly (or for length of time student is at the school during schoolyear - with some exceptions)

`HeadStartEnrolment` - see https://github.com/kmichetti/CFIS/wiki/Tips,-Hotkeys,-Commands,-Etc.#naming-convention-notes

`ExtendedSchoolEnrolmentInfo` - a few additional fields


Note: Applications are also stored in `StudentSchoolEnrolment`, so to exclude them:
`StudentSchoolEnrolment.StateProvinceId <> 'isApplication'`


## 8.3 Applications / Registrations

Not every school uses SchoolCloud for these – see `InstanceSetting.UseApplications`

Wording used ("Application", "Registration", other):
`InstanceSettingApplication` `.Label`, `.ApplicationLabel`


Application process details (which can vary between instances):

* New application(s) (generated by school – individually or batch job) or by Parents (who have SchoolCloud accounts or anonymously) are created

* School accepts application (here fields that are different on application can be chosen to overwrite student record(s))

* PDF of application is created

* A new Student Enrolment is created -- and enrolment syncs to PASI


Note: Applications are also stored in `StudentInfo` and `StudentSchoolEnrolment`, so to target them:
`StudentSchoolEnrolment.StateProvinceId = 'isApplication'`
`StudentInfo.StateProvinceId = 'isApplication'`


## 8.4 Sections – Courses

Tables:   
`SectionInfo`   
`CourseSection`    
	`CourseSectionSchedule`    
	`CourseSectionTeacher`    
`CourseInfo`   
`CourseEnrolmentInfo`   
`CourseEnrolmentStatus`   
`StudentSchoolEnrolment`    

insert diagram??



## 8.5 Attendance

Tables:   
`AttendanceDay`  
`AttendanceRoom`  
`AttendancePeriod`  
`StudentAttendance`  
`AttendanceStatus`  



insert diagram??




## 8.6 Report Cards

Based on various templates

A good place to start debugging report card issues is:
\Website\Views\Teacher\ReportCard\DisplayTemplates\ReportCardModel.cshtml


# 9. Notes

Tables:  
`Note`  
`NoteStudent`  
`NoteType`  
`NoteUserProfile`  


insert diagram??



# 10. Files

Tables:  
`File`    
`StudentRecordDocument`*      
`FileType`    
`DocumentCategory`    

*used if syncing with PASI

&nbsp;

Storage locations for files:  
server: \\Sis2\c$\SchoolCloud\Files\Production  
local: C:\SchoolCloud\Files\LocalDev  

* If file attached to student record (`File.ChildId is not null`),
then in subfolder named as ChildId

* If file attached to student enrolment (  `File.StudentSchoolEnrolmentId is not null`),
then in subfolder ChildId; in subfolder named as  StudentSchoolEnrolment.RefId

* User Profile Signature file 
(`File.UserProfileId is not null and File.Filename like '%signature%'`), then in folder "UserProfile"; in subfolder named as UserProfileId

&nbsp;


For student applications, files attached work the same way, but use the Ids from `Child` and `StudentSchoolEnrolment` tables where `.StateProvinceId = 'isApplication'`


insert diagram??





# 11. Audit and Log tables

Log tables: `LogEntry` & `LogOccurrence`
<details>
<summary>SQL files in Solution...</summary>

* SC_After Hour Queries.sql
* SC_CommonQueries.sql

</details>

Audit tables: `AuditRecord` & `AuditRecordProperty`
<details>
<summary>SQL files in Solution...</summary>

* SC_CommonQueries.sql
* SC_Marks.sql
* SC_UncommonQueries.sql

</details>


In SchoolCloud, history can be viewed...

* in its entirety: Admin -> History
by student: 

* Student-specific: Student page > Records (top tab) > History (side tab)

* Record-specific: any row that shows a pencil icon





                                                               
# 12. Queue tables

Tables that are queues for various processes

* `AverageQueue`
* `EmailQueue`
* `IDCardQueue`
* `PASIUpdateQueue`
* `SearchIndexQueue`

Useful SQL queries for these tables can be found in (+=link to my section on this?)



# 13. Sql queries in solution

<details>
<summary>In Model\SQL\ folder</summary>

* Find Values.sql
* SC_After Hour Queries.sql
* SC_Application.sql
* SC_Attendance.sql
* SC_Billing.sql
* SC_CommonQueries.sql
* SC_File.sql
* SC_Marks.sql
* SC_Student & School Enrolment.sql
* SC_UncommonQueries.sql

</details>


# 14. Solr

Basics – Solr is a search server built on top of Apache Lucene, an open source, Java-based, information retrieval library. It is designed to drive powerful document retrieval applications. 

Solr indexes/files are built that denormalize the SchoolCloud database.

Solr Admin - a Web interface that provides online access to many Solr configuration options and features.
Overview of the Solr Admin UI
https://solr.apache.org/guide/6_6/overview-of-the-solr-admin-ui.html

<details>
<summary>List of SchoolCloud's Solr Cores</summary>

1) attendance
2) audit
3) budget
4) course
5) courseenrolment
6) evaluatedmark
7) file
8) note
9) organization
10) referral
11) schoolenrolment
12) searchable
13) student
14) user
15) useractivity
16) workitem

</details>


In SchoolCloud Admin there are batch jobs to rebuild them.


Running Admin > rebuild indexes on/against...

* Production website in browser --> adds/updates SIS2 indexes/documents with connected site’s data.

* Running Solution and simulating production --> adds/updates your local indexes/documents with the connected clients data.

* Running Solution against local DB --> adds/updates your local indexes/documents with your local DB data.


https://github.com/kmichetti/CFIS/wiki/Development-Notes#using-solr-admin-to-delete-indices 445454

https://github.com/kmichetti/CFIS/wiki/Development-Notes#solr-query-syntax




# 15. PASI (Alberta Education's Provincial Approach to Student Information)

## 15.1 Basic Information
The primary objective of the Provincial Approach to Student Information (PASI) system is to securely share Student information with those stakeholders who need it. 

More info in SC help (https://schoolcloud.ca/Help) - mostly under Student tab, but some in FAQ as well.

Welcome to the PASI Wiki : ( https://extranet.education.alberta.ca/pasidevnet/Docs/Business/start.html )

Validation Rules (for Error codes, etc) : ( https://extranet.education.alberta.ca/pasidevnet/Docs/Business/validation_rules.html )


<details>
<summary>Tables that have "IncludeInSynchronization"</summary>

* `CourseEnrolmentInfo`
* `CourseInfo`
* `EvaluatedMarkInfo`
* `SectionInfo`
* `StudentInfo`
* `StudentRecordDocument`
* `StudentSchoolEnrolment`

</details>




## 15.2 PASIprep

Tool used by schools, normally only when they don’t have a PASI-enabled SIS, but some SchoolCloud users still check it (and edit in there??)

<https://extranet.education.alberta.ca/pasidevnet/Docs/Business/pasiprep.html>






