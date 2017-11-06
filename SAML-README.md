## SP (Service Provider)

Please provide us with the following:

### General
* Confirm SP Technical Contact(s) if needed
* Do you have SP instances (ie DEV, QA and LIVE)
* Are you using SAML1 (with backchannel) or SAML2 (without backchannel)
* Please provide Metadata urls/files or confirm you are part of the UK Federation Metadata
* We require a WAYF-less SAML initiation URL so we can link direct to SAML SSO. 
* We also expect to use SP Initiated SSO.
* Are we moving from a different SSO tech to SAML2?
    * If so will any user personalisation be lost if we are changing uids - ie from email to username?
* Does SP support multiple certs. (As IdP v3 uses different certs for signing and encryption, as does any rollover/migration process). 
* What is the required timeline to this work?

### Users and AuthN
* What attribute do you require as the UID/Net Id?
* How do you deal with a user's UID changing? (ie an email address or principleName changing?)
* How are users managed (Created/Updated/Suspended/Removed) in the system?
   * Is this done Manually, through a Batch Import or Automatically through SSO?
   * Is this the same across different types of users (ie how are Admin Users created?)
* Do you provide an Non-SSO route in for ad hoc/external users if required, and how is this managed? 

### AuthZ

* Is AuthZ (Authorisation (ie access to the application is restricted to certain groups) needed?
* Are there admin users that have extra permissions? How are they set?
* Can Admin users login direct or still require to go through SSO?
* What attributes are needed?
* Will unauthorised users see a relevant Access Denied message?

### SSOut/Logout Issues 
* What logout options are supported?
* After a SP logout can you redirect to a custom logout URL on our IdP?

## IdP (Identity Provider)

UoS will:

* Provide IdP named Contacts and webteam email address.
* Provide IdP DEV, QA and LIVE instances and metadata urls.
* Provide Attribute Names for released Attributes.
* Confirm with Product Owner if chosen UID is the correct attribute to use based on multiplicity of records and links to UoS data.
    * users have multiple usernames based on either Staff Appointments or Student Registrations
    * users have the same email address across Appointments and Registrations. 
    * is there a link between this SP and other SPs requiring that the uid is the same in all SPs?
* Check that the Product Owner has followed correct Data Protection Policies (ie a Data Sharing Agreement) with any Attribute/Data release/export by consulting with either the Product Owner or UoS Information Security Team.
* Help with providing any test accounts
* Confirm timings with product owner and SP
* Does service owner want any non-live SP configured against either idP dev or QA? QA can be logged in by all UoS staff whereas dev requires users to be setup individually.






