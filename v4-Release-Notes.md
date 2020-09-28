# SIMPLE SIGNATURE 4.0 RELEASE NOTES
(3.139.x pre-release version)

# Overview

After many delays this year, due to a new security review automatically scheduled by Salesforce after 5 years on the AppExchange, and exciting new features, we are finally pushing out version 4.0 of Simple Signature.  This update is mandatory for all customers due to new security updates being released in Salesforce's Winter '21 update on, or around 10/17/2020 (the time and date for your organization's five-minute upgrade window is listed on status.salesforce.com).

# Status 

* Mandatory

# Schedule

* Wednesday 09/30/2020 - 11:00 pm EST - 4.0 pre-release (3.139.x) available on the AppExchange for install
* Friday 10/02/2020 - 11:00 pm EST - 4.0 pre-release (3.139.x) update Pushed to all Sandboxes
* Friday 10/16/2020 - 11:00 pm EST - New 4.0 Update Pushed to All orgs (Production, Dev, Sandbox)

_Please note that these dates do not apply if you are on an exclusion list._

# New And Improved Features (Highlights)

This update bundles a large number of fixes and improvements in multiple areas.  Below are a few new notable features since the last major version on the AppExchange.  (For all updates, see our [Change Log](https://github.com/ToAFinish/simplesignature/wiki/Change-Log).)

_**DOCUMENTATION PAGE NUMBERS COMING BEFORE 4.0 RELEASE**_

## Since Major Release 3.132.x

### Document Generation with Google Docs

Our new integration with Google Docs allows an admin to connect to a company (or personal) Google Docs account and build templates in Google Docs that then can be used to merge with Salesforce data.  These documents can then be automatically sent via email for signature, and re-generated once a signature is collected.  This feature is designed to augment the existing ability to generate PDFs using Visualforce or another document generator (sDocs, Conga, etc.).

### New Configuration page in Lightning

This new Lightning page is faster and features improved design.

### New Site Signature Connected App

Due to security updates currently in many sandboxes and due to push to all orgs around October 17th, 2020, our Signature Request security has been completely rewritten to use a connected app which admins give access to in order to collect signature requests.

## Since Major Release 3.117.x

* Lightning Web Signature forms (for speed)
* Embedded PDFs based on the Attachment generated
* IP Address of signee along with other security enhancements
* Ability to send signature requests from other email
* Signature Form in Flows

## Since Major Release 3.9.x

* sDocsType parameter enablement for Lightning
* Signature Experiences
* User Signatures (Counter-signatures)
* Multiple Step Signatures release
