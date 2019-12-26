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

# 3.45
3/20/2018

* New Language parameter
* New DefaultFilterField parameter
* New DefaultFilterValue parameter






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


# 3.117 (to 3.117.8)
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

# 3.125 (to 3.125.7)
11/25/2019 - 12/19/2019

* New Custom Labels
* Email Stats to Production
* Surface Flow Errors
* Dynamic Name field for Lookups
