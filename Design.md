## Android Application
#### Page 1. Need a facebook login page.

#### Page 2. Need a page which authenticate the email address and mobile number. 

##### Field Details
Email Address (Textfield)

Mobile Number (Textfield)

#### Page 3. Need a page for catching the otp from mobile.  

##### Field Details
OTP (Text field)

Email Successfully authenticated. with tick sign (Label)

Prefered Language (Dropdown - English, Malayalam, Tamil, Bangali, Hindi)

#### Page 4. Need a page for filling the personal information.
##### Field Details
Name (Text field)

Gender (Checkbox - Male, Female)

Date of birth (textfield)

Current residential address (Textarea)

Residential Area (Dropdown - Kakkanad, Vazhakkala, Infopark Phase 1, Infopark Phase 2, Chembumukku, Vallathol, HMT Junction, Medical College, Edachira)

Prefered working hours (Dropdown - Anytime, Only Daytime, Only Evening)

Preffered working days (Dropdown - All Days, Mon - Fri,  Sat-Sun)

Health issues (Multiselect - Nothing, Dust Allergies, Sunburn, Acrophobia)

Need Travel Facility (Boolean)

Know Driving (Boolean)

Your Experiance (Multiselect - Waste Picker, General Labourer, Furniture Removal, Meat Processing, Construction Works, Delivery Driver, Painting)

labour experiance  (textfield)

#### Page 5: Job Calendar (Menu 1)
Shows the job calendar which contains shows the job approved dates (red colour), Free dates (green/no colour), blocked dates(gray colour). While the user selecting a date (red) it shows all details about the contract which created. Also by clicking the green button it is redirecting to the apply job screen and able to apply job.

#### Page 6: Apply Job (Menu 2)

List shows contractor name. Contract rules, date range, bid price, life

While selecting an item it redirected to a page which shows following details

##### Field Details

Contractor Name(Textfield/label)

Date range (two textfields/label)

Applicable Rules (all the rules are plotted in textfield/label)

bid price (Changable slider from the actual rate only possible +-10%)

#### Page 7: Accept Job (Menu 3)
Shows the contractor name, Rating, Bid amount. Also first it shows the member details in a list view. It shows the following list of information.
##### Field Details
Contractor Name(Textfield/label)

Date range (two textfields/label)

Applicable Rules (all the rules are plotted in textfield/label)

bid price (Changable slider from the actual rate only possible +-10%)

#### Page 8: Rate Job (Menu 4)
Shows the finished jobs and labour can rate the Contractors
##### Field Details

Contractor Name(Textfield/label)

Worked Days(Textfield/label)

Labour Rating(Star kind of attribute)

#### Page 9: Compliments (Menu 5)
##### Field Details
Category (Dropdown - Application Issue, Owner Issue, Other)

Details (Textarea)

#### Page 10. About Us (Menu 6)

Details about us

## Owner website
#### Page 1. Login with facebook (Also same page contains a register button).

#### Page 2. A page which contains a button called 'Create New Contract'.

#### Page 3. Create Contract Page
Contains following set of fields.
##### Field Details
Contract Name (Textfield)

Publish Date (Textfield)

From Date (Date field)

To Date (Date field)

No of Resources (Textfield)

Wage (Labour per day) (Textfield)

Below of that there it shows a drag and drop box (Right side it shows the rules which added and leftside it shows the available rules)

#### Available Rules
##### Bid


Bid +- percentage(Textfield).

##### Offer validity

Validty ends before (Textfield)


##### Labour Rating

##### Language

##### Experiance

##### Overtime

##### Job Level

##### Transportation

##### Availabilty


#### Page 4: Contract Employees

There is a button in each contract called 'View Labours'. The result page contains the following tabs

##### Requested Labours

##### Suggestions

##### Applied Labours

##### Approved Labours



## Rest Server

#### Add User
Method : /labour/adduser
Type : POST
Fields (parameter):
```java
//User Object
private String username;//an  identifier
private String emailAddress;
private String mobileNumber;
private String mobileOTP;
private Boolean emailVerified;
private String preferredLanguage;
private String gender;
private String currentResidentialAddress;
private String residentialArea;
private String preferredWorkingHours;
private String preferredWorkingDays;
private String healthIssues;
private Boolean needTravelfacility;
private Boolean knowDriving;
private String experianceIn;
private String labourExperiance;
private Date dateOfbirth;
private Integer additionType;//just steps
private Date createdDate;
private Date updatedDate;
private Double rating;//shows rating out of 10
private Long noOfRatedPerson;//show the count
private String userType;//Owner or Labour
private Long totalJobsApplied;//only for labours
private Long totalJobsPublished;//only for owners
```

#### Get Calendar
Method : /labour/calendar/{username}
Type : POST
Fields (Returning List):
```java
/****Labour calendar (just a dto)*****/
private User requestedUser;
private Date calendarDate;
private Character jobStatus;
private Job job;
private Date validDate;
private Date requestedBy;
private Character requestedStatus;
```

#### Applied Jobs
Method : /labour/appliedcontracts/{username}
Type : POST
Fields (Returning List):
```java
private User appliedUser;
private Date appliedDate;
private Date validDate;
private Contract appliedContract;
private Character requestedBy;
private Character requestedStatus;
```

#### Contractor Details
Method : /labour/showcontractor/{username}
Type : GET
Fields (return object):
```java
//User Object
private String username;//an  identifier
private String emailAddress;
private String mobileNumber;
private String mobileOTP;
private Boolean emailVerified;
private String preferredLanguage;
private String gender;
private String currentResidentialAddress;
private String residentialArea;
private String preferredWorkingHours;
private String preferredWorkingDays;
private String healthIssues;
private Boolean needTravelfacility;
private Boolean knowDriving;
private String experianceIn;
private String labourExperiance;
private Date dateOfbirth;
private Integer additionType;//just steps
private Date createdDate;
private Date updatedDate;
private Double rating;//shows rating out of 10
private Long noOfRatedPerson;//show the count
private String userType;//Owner or Labour
private Long totalJobsApplied;//only for labours
private Long totalJobsPublished;//only for owners
```

#### Requested Jobs
Method : /labour/requestedcontracts/{username}
Type : GET
Fields (Returning List):
```java
private User appliedUser;
private Date appliedDate;
private Date validDate;
private Contract appliedContract;
private Character requestedBy;
private Character requestedStatus;
```

#### Applied Jobs
Method : /labour/suggestedcontracts/{username}
Type : GET
Fields (Returning List):
```java
private User appliedUser;
private Date appliedDate;
private Date validDate;
private Contract appliedContract;
private Character requestedBy;
private Character requestedStatus;
```

#### Rate Contract
Method : /labour/ratecontract
Type : POST
Fields (request object):
```java
private Double rating;
private Contract contract;
private User labour;
```

#### List Contract
Method : /labour/listratecontract/{username}
Type : GET
Fields (returning list):
```java
private Double rating;
private Contract contract;
private User labour;
```

#### Add Complients
Method : /labour/addcomplients
Type : POST
Fields (returning list):
```java
private String complientType;
private String complientDetail;
private User labour;
```

#### Add Complients
Method : /labour/addContract
Type : POST
Fields (returning list):
```java
private User contractOwner;
private String contractName;
private Date publishedDate;
private Date fromDate;
private Date toDate;
private Long noOfResources;
private Double wage;//Labour per day
private Boolean enabledBid;
private Double bidPercentage;
private Boolean eanbledOfferValidty;
private Date offerValidDate;
private Boolean enabledLabourRating;
private Double labourRating;
private Boolean enabledPreferredLanguage;
private String preferredLanguage;
private Double contractRating;
```

## Rule Manager

## Aggreement Manager