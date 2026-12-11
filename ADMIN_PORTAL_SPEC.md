# SMC District Administrator Portal – Functional Specification

## Design principle
A secure, browser-based content console for the designated SMC District Administrator. The public Android app is read-only.

## Navigation
- Overview
- Resources
- Notices
- Languages
- Categories
- Publication calendar
- Audit history
- Settings

## Dashboard metrics
- Draft resources
- Published resources
- Items pending review
- Items due for review/expiry
- Latest publication activity

## Resource editor fields
- Title
- Short summary
- Category
- District / applicability
- Language
- Main content
- Source authority
- Order/circular reference
- Source link
- Publication and effective dates
- Review/expiry date
- Attachments
- Version notes

## Actions
Save draft | Preview | Publish | Unpublish | Supersede | Archive

## Publication controls
- Confirm source metadata before publication.
- Warn if an item has no source or review date.
- Require a reason when superseding or archiving.
- Preserve old versions.
- Write an audit event for every state change.
- Public API serves only `published` content.

## Authentication
Use a managed identity provider. Require MFA for administrator. Disable public admin sign-up. Do not store passwords in the app or database. Admin role assignment must be performed by an authorised system owner, not by a public user.

## Not included in this Android starter
The web portal UI and live backend are a separate implementation deliverable. This document defines their required behaviour; it does not claim that they are deployed.
