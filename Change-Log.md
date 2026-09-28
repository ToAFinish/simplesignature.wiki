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

# 4.27 MAJOR RELEASE (to 4.27.45)
10/14/2024 to 6/3/2025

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
* Sunsetting of "Preload" functionality for Signature Forms

# 4.29 MAJOR RELEASE (to 4.29.38)
3/18/2025 to 8/19/2025

* Fix for templates using Visualforce via the Templates object
* requireduploads feature now pushing image to Rich Text fields
* Matching new "optionaluploads" parameter added
* Fix for multi-step requests with duplicate contact records
* New "multisignature" parameter, allowing up to 5 signatures on form
* Support for up to 5 signatures individually on Google Docs template
* New "pdfheight" parameter in Google Docs preview on form
* Fix for client editing of email template name (not label)
* Cleanup Maintenance job fixes for preview PDFs
* Error handling around 2MB file upload limit
* Badly formatted URL parameter handling
* URL Encryption Improvements
* QR Code Generation on Signature Requests from Actions
* Misc Fixes

# 4.30-31 (UNRELEASED VERSIONS)
6/9/2025 to 8/27/2025

* Test Coverage Increase
* Security Improvements for Security Review
* Future planned components for v5.0

# 5.0/5.1 MAJOR RELEASE (to 5.1.57)
9/7/2025 to 4/28/2026

* New logo/branding colors
* Revamped alerts when signing (warnings, errors, signature notices)
* Required fields indication cleanup
* Incorporation of fixes from security review
* Fixes for security on Portal/Community users
* Removed "display:flow-root" style due to bug in some orgs
* Fix for duplicate signatures on a single form
* Signature form width readjustment
* HTML/Rich text support when merging data into Google Docs
* Misc. UI Signature Form improvements
* Salesforce Spring '26 release tested
* Support to default Experience ID
* FormType support for multiple signature URLs
* Free version bug fix for loading issue
* Fixed Google Docs preview bug with State/Country picklist orgs
* Added support for the standard Knowledge object
* Fix for PDF title set to Requested Form PDF name
* Misc fixes

# 5.6 MAJOR RELEASE (to 5.6.7)
5/20/2026 to 6/3/2026

* Security updates from latest Salesforce Security Review
* New Feature: different Send From email addresses per Form Type
* Security change from Connected App to External Client App for Google Docs API
* Fix for Google Docs merges under certain conditions

# 5.7 MAJOR RELEASE (to 5.7.56)
7/8/2026 to 9/1/2026

* Removal of Connected App, introducing External Client App usage
* Addition of Scheduled Apex job to refresh ECA's authorization
* Revamped audit report PDF (Print button) to include touches and other info
* New "Require Location" option to enforce collection of location when signing
* Fixes for new External Client App connections using platform or community licenses
* Fixes for Authentication issue with Sites
* Fix for Signature Experience Import
* Updates to support older code for custom Aura components
* Support for requiring lookup fields on Signature forms
* Fix to surface error screen when attempting to re-sign
* New "Initials" parameter, requiring signer initials
* Fix for rURL parameter
* Misc bug fixes and code improvements

# 5.8 MAJOR RELEASE (to 5.8.12)
9/11/2026 to 9/28/2026

* Certification of working in Salesforce Winter '27 (5.8.1)
* New updates to the Implementation guide (5.8.1)
* Updates and simplification of app stats (5.8.2)
* Misc bug fixes
* Fix on document name when using multiple templates (5.8.7)
* Fix for request with multiple templates only sending the first one (5.8.12)
