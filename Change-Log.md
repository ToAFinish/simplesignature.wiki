# 4.0.x APPEXCHANGE VERSION

# 3.12
7/25/2017

* Adds multiple dates and contacts to a request

# 3.13
7/25/2017

* Global "getContactList" method
* Adds all relevant fields into the cloning function Update to Permission Set to include all Signature fields
* Attachment creation in future code

# 3.14
8/14/2017

* pi - new VF component, simpler custom forms, fix multiple signature record creation on same form

# 3.15
10/5/2017

* Dual signature
* Scheduled signature deletions
* Dynamic Options

# 3.18
10/23/2017

* Quote Fixes
* Dynamic Lookups

# 3.20
11/2/2017

* save value functionality added to regular and email signature pages
* fix of duplicates

# 3.21
11/17/2017

* Adds Save and New, and Cancel buttons

# 3.24
11/27/2017

* Partner without existing sig record

# 3.25
12/1/2017

* Added CCs from Org-Wide Email addresses starting with "SignatureComplete"

# 3.28
12/21/2017

* Default values for input fields

# 3.29
1/3/2018

* Send Email from Apex option, Process custom option

# 3.34
1/17/2018

* Standalone Fields Multiple Attachments Email from non-Contacts

# 3.37
1/23/2018

* Report fix, CC and BCC options
* Not Accepted status

# 3.41
2/21/2018

* Save and New SF1 button fix
* Ability to turn off Save and New

# 3.45
3/20/2018

* New Language parameter
* New DefaultFilterField parameter
* New DefaultFilterValue parameter

# 3.46
3/21/2018

* new parameters: fieldhidelabel, fieldreadonly 
* update parameter: defaultvalue to accept labels
* new fields: FieldSet__c and Language__c

# 3.47
3/26/2018

* New parameter: statusdefault
* New parameter: destinationPage
* New parameter: retURL

# 3.50
4/11/2018

* New options in the configure page
* Fix email to bounced address

# 3.56
5/1/2018

* New "ParameterField" parameter for formulas

# 3.59
5/9/2018

* Field Updates custom setting functionality
* New hideBlanks parameter

# 3.60
5/11/2018

* NULL value fix for default value custom settings

# 3.61
5/13/2018

* New version of Field Updates with SaveValues class
* Values of "No" will now show up in fieldset
* Fixed for European Dates

# 3.62
5/14/2018

* New ForceOverwrite field
* Hiding "No" value parameters passed in
* Fix of Setup Page License Creation
* rUrl Fix for external websites

# 3.63
5/17/2018

* Language no longer forcing standard values
* Multiple Signature records visible to VF pages

# 3.64
5/22/2018

* Field Value object
* Cancel working with parent object errors

# 3.65
6/8/2018

* New CC Record Owner's Role Hierarchy
* Fix for multiple parent lookups

# 3.66
7/7/2018

* Attach PDF to Contact if Contact not Parent
* Remove disabling button on email signature
* Files Support
* In-form requests
* Dynamic field filters and population.

# 3.69
7/9/2018

* Print Signature field set update
* Fixed deprecated fileuploads
* Restrict batch signature runs on insert with synchronous option turned on. 
* Turned off restrictions on requests with no email.
* Support for multiple signatures in code (SignatureIDs__c and Signature__c fields)

# 3.70
8/6/2018

* Phone Verification
* Expanded lookup search to words inside a phrases

# 3.71
8/24/2018

* New Lightning Component

# 3.76
10/5/2018

* Quotes Support
* Phone Verification Usage

# 3.85
10/22/2018

* Signature Publishing via Email

# 3.86
10/23/2018

* Unified Signature Page for Sites

# 3.87
10/29/2018

* New multiple PDF fix
* Update Clicked and Viewed fields if blank and status matches

# 3.88
10/30/2018

* Allow regular Signature page to update Clicked status
* Removed need for Chatter

# 3.89 (to 3.89.11)
12/7/2018 -> 2/26/2019

* Custom EmbeddedSignature page allowed: [see on public site:](https://github.com/ToAFinish/simplesignature/blob/master/pages/CustomEmbeddedSignature)
* Security: Signature Passwords enforced if provided in the Signature Password field
* Security: Signature status enforced on signature requests, not allowing a signature if already signed
* Security: Expiration Date enforced on signature requests if Expiration Date populated
* Licensing update, internal changes.
* Support for allowrequest=2, hiding the signature button and pad	in Classic
* Support for allowrequest=2, hiding the signature button and pad	in Lightning
* Fix for two signatures not displaying signatures correctly on PDF and embedded page
* Stop sometimes emailing from Apex when option not selected
* Bug Fix: Missing Emailed field in Signature trigger
* Bug Fix: attachment being included from a File on the AttachmentID field	
* AttachmentId, Attachment2Id, Attachment3Id, Attachment4Id, Attachment5Id variables populated for Files 
* Bug Fix: Cancel button return when validation error is triggered
* Signature Publisher support for some sandboxes
* Bug Fix: Lightning Component redirection fix
* Filters for Lookup fields on Lightning Forms
* Cancel button fix for Lightning	
* Support for parent objects with same prefix	(case sensitive)

# 3.91 (to 3.91.7)
3/1/2019 -> 4/3/2019

* Permanent fix for object lookups (case sensitive issue)
* Test Coverage increase
* Bug Fix: Lightning Component field display 
* Lightning Component support hideBlanks matching VisualForce version
* Call Email Signature Publisher Option for More than Guest Users	

# 3.92
4/5/2019

* Embeddable PDF in Canvas for Signature Pages	

# 3.93 (to 3.93.1)
4/9/2019

* Embeddable PDF in Canvas for Signature Pages (dynamic)
* Removal of Quotes as a requirement	
* System Debug messaged for failed inserts of files and attachments	

# 3.94
4/10/2019

* Quote Header Fix
* sDocsType parameter enablement for Lightning

# 3.95
4/19/2019

* Removal of older signature forms (pre-VF component)
* Signature Experiences, first release

# 3.96
4/26/2019

* Dynamic Update of Opportunity and Quote Line Items to the Signature IF fields exist

# 3.97 (to 3.97.17)
4/26/2019 -> 5/15/2019

* Contact populated from Primary Opportunity Contact Role if it exists
* quotetemplateid parameter support for the Lightning Signature Form

# 3.98 (to 3.98.3)
5/10/2019 -> 7/16/2019

* Signature Experiences Import/Export
* Error handling when IP website not in Remote Sites

# 3.99
6/3/2019

* Test Classes for Import/Export Experiences
* api6.ipify.org for Sites
* New Tab Names
* Default Parameters from Configuration

# 3.100 (to 3.100.12)
6/7/2019 -> 9/16/2019

* Unified Parameters
* Lead Creation Duplicate Fix
* embedded code instead of static resource

# 3.101 (to 3.101.4)
6/24/2019 -> 8/1/2019

* Signature Security Augmentation
* Statistics
* Expanded parameters for Request page (contactField, pdftemplate, templateName, statusdefault, destinationPage, rUrl, retURL, emailpdf, attachpdf, attachpdftoparent, requestedform, requestedPDFName, deleteSignatureAfter, dateRange, multistep)
* Unified parameters
* Security Updates
* Fix DateTime Field Issues

# 3.102
8/2/2019

> Intended for early adopters.

* Changes on Multi-Contact signatures with Steps
* User Signatures
* BETA of Signature on PDF

# 3.109
8/11/2019

* Tweaks to Multi-Steps
* New FieldList field for longer forms

# 3.114
8/14/2019

* Email Error Reporting Improvements
* Send Email Error Reporting
* Checking Email Limits

# 3.116
8/21/2019

* Step Automation: email templates, updates, final PDF
* Print Signature Improvements
* Lead Creation Status Blank	


# 3.117 MAJOR VERSION (to 3.117.8)
8/21/2019 -> 9/12/2019

* ParentLookup Field Updates
* Step processing allows Signatures
* Fix for some iPad alignment

# 3.119 (to 3.119.9)
8/27/2019 -> 9/30/2019

* Removed CSRF requirement
* Attachment ID population on requests

# 3.120 (to 3.120.2)
10/1/2019 -> 10/8/2019

* Attachment ID field Populated and Attachment of Preview
* CSRF Fixes
* Quote Template Generation Restored
* Code Review Updates
* Lightning User Signature page Error Handling

# 3.121 (to 3.121.16)
10/14/2019 -> 11/6/2019

* IP Address Info
* Step Status Timestamps and more

# 3.122
11/7/2019

* Lightning Popup Fix
* New "Other Email(s)" option
* New Send From Org Wide Email option

# 3.123
11/11/2019

* Send From Org Wide Email Name

# 3.124
11/22/2019

* Usage Statistics
* Fix for blank signature
* Fix for Print feature

# 3.125 (to 3.125.9)
11/25/2019 - 1/8/2020

* New Custom Labels
* Email Stats to Production
* Surface Flow Errors
* Dynamic Name field for Lookups
* Permission Set tweak for Platform users
* Second signature javascript update

# 3.126 (to 3.126.21)
1/9/2020 to 2/19/2020

* LWC Signature Forms, Release 1
* SignatureHandler duplicate fields SOQL Query fix
* Fix for PDF Template not overwriting with default
* Null error handling on import of experience IDs
* Signature Publisher fix for multiple step processes
* Android fix when returning from Signature in new Mobile App
* Security updates

# 3.127
3/3/2020

* Removed Chatter Requirement for install
* Lightning and LWC Form Updates
* Send Email Template field

# 3.128 (to 3.128.4)
3/9/2020 to 3/17/2020

* New Lightning-first Documentation
* First release of Flow plugin
* Attach file to Contact when not Parent object	
* Update to Signature linking based on Email

# 3.129 (to 3.129.1)
3/19/2020 to 4/4/2020

* Security Updates and improvements

# 3.130 (to 3.130.6)
4/8/2020 to 4/24/2020

* Community Support for Files
* Attachment PDFs embedded on Signature forms
* new "showattachmentid" parameter to embed existing PDFs (static resources or attachments)	
* Email + Lastname + Firstname linking for Contacts and Leads

# 3.131 (to 3.131.1)
4/21/2020 to 4/30/2020

* Static Attachments for Signature Requests made easier with new field and "staticattachmentids" parameter	
* Apex Class Sharing Updates
* Security Scan False Positive Notations

# 3.132 MAJOR RELEASE (to 3.132.21)
4/30/2020 to 9/17/2020

* Multiple Security Updates
* Fix for duplicate emails on signature completion
* Fix for multi-signature feature not working in some situations
* EmbedPDF option fix for Classic forms

# 3.134 (UNRELEASED) (to 3.134.23)
6/16/2020 to 7/23/2020

* Google Docs integration
* Fix for sDocs to document-level merge
* Integrated Templates and Process system
* Full sDocs Template Integration
* Flow Signature updates

# 3.135 (UNRELEASED) (to 3.135.1)
7/24/2020 to 7/27/2020

* New Configuration Page, all Lightning
* Additional Custom Labels in Lightning Components
* New "eSignatureAgreement" Custom Label
* New "fieldheader" parameter, allowing sub-headers in form
* "Is Field Reference?" parameter change to allow multiple fields to populate, along with hard-coded values

# 3.136 (UNRELEASED) (to 3.137.8)
7/30/2020 to 8/28/2020

* Globalization of several parameters to allow custom copies of BasicSignaturePDF and printSignature pages

# 3.138 (to 3.138.17)
9/1/2020 to 9/28/2020

* Security Scan Fixes
* Site Guest User Security restrictions
* New Site Signature Connected App
* New Google Template Merge field filters
* New options in the Signature Report
* Expire feature parameter
* Visual Loading indicators
* Improvements for Mobile PDF on sign page

# 3.139 (to 3.139.11) INTERNAL (PRE 4.0)
9/30/2020 to 10/19/2020

* Security Scan Fixes
* GA of Send Signature Requests from Org-Wide Emails

# 4.0 MAJOR RELEASE (to 4.0.34)
10/17/2020 to 1/28/2021

* Locking down some Paid features (previously honor system)
* New version of Implementation Guide
* New Simple Signature 2.0 Connected App link
* Automatic Contact Population on Opportunities with a Primary Contact Role (in Lightning)
* Improved error handling
* Professional Edition fixes
* LW component lookup fixes for automatic lookups when using defaultfilterfield_ and defaultfiltervalue_ parameters
* Fix for defaultfilterfield_ and defaultfiltervalue_ parameters in the Experiences
* Template error fix when set to the wrong object

# 4.1 LIMITED RELEASE (to 4.1.5)
1/12/2021 to 2/3/2021

* Expanded configuration warnings
* Earliest Signature Date field, not allowing signature until given date
* Expanded support for PDF embeds in Signature Forms in Flows

# 4.2 MAJOR RELEASE (to 4.2.3)
2/4/2021 to 2/10/2021

* API versioning updates
* Twitter page deprecation
* Install Script for Cleanup

# 4.3 MAJOR RELEASE (to 4.3.21)
2/11/2021 to 4/21/2021

* Automated Security Scan improvements
* NEW Simple Signature NonAdmin permission set for non-admin users of the app
* Mobile document generation updates for SFDC Spring '21 updates
* Batch signature processing always if turned on (asynchronous processing only if batch off)
* Professional Hosted Edition Embedded PDF upgrades
* Professional Hosted Edition enabled field default values function (Firstname, Lastname, Email, Title)
* NEW "preauthorized" parameter for skipping electronic signature confirmation in certain cases
* New Checkboxes for True/False parameters in Experience Configuration
* New Picklists for API fieldnames in Experience Configuration
* Experience Configuration fixes for parameters with multiple API field names as values

 # 4.5 MAJOR RELEASE (to 4.5.2)
5/10/2021 to 5/20/2021

* New Labels for page and form custom verbiage
* Pre-cached Form Elements for decreased VF page load time
* Skip PDF Attachment field for Email Template PDF options

# 4.11 LIMITED RELEASE (to 4.11.17)
6/8/2021 to 2/8/2022

* New FormType parameters for unique Legal Text and Signature URLs between ExperienceIds
* New hideblankfields parameter, similar to hideblanks, but allowing specific fields only
* New submission type parameter, enabling multiple signature methods
> * Topaz submission type, integration with Topaz signature pads (www.topazsystems.com)
> * None submission type, allowing for submission of form without a signature
> * Typed submission type, allowing for automated script from a typed name
> * Paper submission type, allowing for "wet" or "ink" signatures on paper and upload of document signed
* New experienceId and parentId parameters for hard-coding Signature Pages
* New ability to preview Google Doc in Lightning component before signing
* Multiple bug fixes and performance improvements
* Automated default settings on install
* Changed "Use Files instead of Attachments" to default ON except in Legacy mode
* Changed "Email Requested Signature with PDF Attachment" to default ON except in Legacy mode
* Changed "Process Signatures In Page (Synchronously)" to default OFF except in Legacy mode
* Changed "Create Lead on Save" to default OFF except in Legacy mode
* New version of the Implementation Guide

# 4.12 MAJOR RELEASE (to 4.12.49)
8/10/2021 to 5/2/2022

* Consolidation of tabs in the Configure page
* New "Email Templates" tab in the Configure page, with WYSIWYG email editor for Custom templates
* New "Signature Request" email template to be set as default for requesting email
* New version of the Implementation Guide
* Support for User Signatures in Visualforce PDFs
* Misc. Bug Fixes
* Re-authorization options in the configure page if the environment has changed
* Required fields on the fieldset

# 4.13 MAJOR RELEASE (to 4.13.15) + 4.14.x and 4.15.x
11/26/2021 to 2/1/2022

* Option to Regenerate PDFs for each Signature Step
* New RequiredUploads parameter for requiring files to be uploaded when signing (BETA)
* Translation feature to enable label lengthening and translation into multiple languages (BETA)
* Required field improvements
* Digital Fingerprint fix in Lightning Component 
* Misc. Bug fixes

# 4.16 MAJOR RELEASE (to 4.16.115) LAST VERSION FOR PROFESSIONAL EDITION
1/24/2022 to 2/19/2025

* Upload warning for files over 2MBs
* New AutoAgree parameter for automatically agreeing to e-Signature
* New SubmitButton parameter for changing the Submit button name
* Google Docs Related List Sorting using #SORT
* Google Docs Related List Filtering using #FILTER
* Failed Merges now deleting Google Docs copies 
* Google Docs formatting of large text/HTML fields
* Signature button to insert signature in Google Docs template
* Counter Signature button to insert signature in Google Docs template
* Date/Time time zone fix for related lists in Google Docs
* "Not Approved" signature status support
* Misc. Bug fixes
* Noted Google Docs Native Integration deprecation
* Added package version # to Configure page
# Update to Salesforce API v60.0 for most package components

# 4.19 MAJOR RELEASE (to 4.19.45) LAST RELEASE WITH PROFESSIONAL EDITION SUPPORT
12/6/2023 to 4/27/2025

* New requestedpdfnamepreview parameter for naming preview PDF attachments
* New emailwithexternallimits parameter for emailing inside the 5,000 daily email limit (unconnected to leads/contacts)
* New button to download PDF from signature page
* New mobile signature page buttons
* Added Education Cloud objects to available objects for Google Docs integration
* Fixed non-Standard objects for Google Docs integration 
* Fixed business logic when using wet/paper option for signature pages
* Fixed issue with email on Signature being different from parent Contact/Lead
* Changed preview PDF on signature page to standard PDF browser embed
* Re-enabled table filters in Google Docs templates
* Complete re-review of all security around Signature Requests and fixes where needed to enforce compliance
* Tweaked error management in Warnings tab 
* Added support for (nonstandard) creation of Signature requests in "Emailed" status
* Fix for Signatures on some Android browsers in Mobile
* Misc bug fixes
* Fix for multi-step requests with duplicate contact records

# 4.20 (UNRELEASED VERSION)
2/23/2024 to 5/15/2024

* Refactoring and streamlining code

# 4.21 MAJOR RELEASE (to 4.21.26)
5/14/2024 to 11/20/2024

* Added Flow plugin "showattachmentid" file support (in addition to Attachments)
* New "Logo Static Resource" and "Logo Style" settings for changing the signature page logo
* New "Field Area" and "Signature Pad" CSS settings for changing width/placement of signature components
* Added support for the "submissiontype" tabs inside the Flow plugin
* Maintenance tab Re-Request fixes to work like "Re-Send" button on Signature
* Automated Lead/Contact population on Step records based on Email address
* Misc bug fixes
* Embedded PDF fixes on Signature Request Site page
* Other CC Email(s) field enablement for copying signature requests to other emails
* Google Doc Preview changes
* Experience ID fix for Signature Requests created outside app

# 4.22-26 (UNRELEASED VERSIONS)
8/22/2024 to 10/11/2024

* Refactoring and streamlining code, testing

# 4.27 MAJOR RELEASE (to 4.27.43)
10/14/2024 to 3/24/2025

* App translated into: German, Spanish, French, Italian, Japanese, Korean, Dutch, Portuguese, and Chinese (Simplified)
* New LW Flow Components
* Google Docs Preview fix for Digital Experiences (Communities/Portals)
* Final PDF in Digital Experience rights enablement
* Maintenance Tab: Email Template dropdown
* Maintenance Tab: Request Form dropdown
* Maintenance Tab: Automated maintenance task description
* Email Template fix for clients manually working on code
* Salesforce API version update to 60.0+
* Update to fix "must occur between <apex:form></apex:form> tags" error
* Misc. Security Fixes
* Implementation of numerical digit formatting for Google Docs 
* Handling of Preview PDF error when wrong Experience ID is used

# 4.29 MAJOR RELEASE (to 4.29.26)
3/18/2025 to 5/27/2025

* Fix for templates using Visualforce via the Templates object
* requireduploads feature now pushing image to Rich Text fields
* Matching new "optionaluploads" parameter added
* Fix for multi-step requests with duplicate contact records
* New "multisignature" parameter, allowing up to 5 signatures on form
* Support for up to 5 signatures individually on Google Docs template
* New "pdfheight" parameter in Google Docs preview on form
* Fix for client editing of email template name (not label)
* Cleanup Maintenance job fixes for preview PDFs

