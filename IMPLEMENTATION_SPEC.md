# SMC SAHAYAK – Assam | Version 0.2 Implementation Specification

## 1. Confirmed product decisions
- Product name: SMC SAHAYAK – Assam
- Pilot geography: Cachar district
- Administrator designation: SMC District Administrator
- Access model: Public information access; no login required to read public materials
- Publishing: Only authenticated and authorised administrator accounts can create, edit, approve and publish content
- Languages: English, Assamese and Bengali (translations must be professionally reviewed)
- Mobile platform: Android
- Offline goal: previously downloaded/synchronised published resources remain readable offline

## 2. System components
1. Android public application (Kotlin, Jetpack Compose)
2. Secure web administrator portal
3. Backend API / managed cloud backend
4. Content database and document storage
5. Audit log and backup process
6. Optional push notification service

The included Android starter is a local-content prototype. It does not connect to a live backend and does not include administrator authentication or publishing.

## 3. Roles and permissions
### Public visitor / app user
- Read public, published content
- Search the public library
- Download or save public resources
- Receive public notices
- No ability to edit, upload or publish

### SMC District Administrator
- Sign in using an individually assigned account
- Create and edit draft resources
- Upload source documents
- Maintain language versions
- Submit content for verification where required
- Publish, unpublish, archive and supersede content
- View audit history and content status

No public self-registration for administrator privileges. Require MFA, strong password policy, session expiry and account recovery controlled by an authorised process. Consider a second reviewer for legally significant or district-wide notices even if the District Administrator is the sole publisher.

## 4. Content lifecycle
Draft -> Review/verification -> Approved -> Published -> Superseded/Archived.

Every published item should include:
- Unique content ID
- Title and category
- Language
- Issuing authority / source
- Government order or circular reference number, if applicable
- Publication date
- Effective date and expiry/review date, where applicable
- Version number
- Last updated timestamp
- District/block applicability
- Attachment metadata and checksum
- Status: draft, published, superseded, archived

Do not silently overwrite a published policy document. Preserve prior versions and display when content has been superseded.

## 5. Suggested data model
### resources
`id, title, category, district, language, summary, body, source_authority, source_reference, source_url, publication_date, effective_date, review_date, version, status, created_by, updated_at, published_at`

### attachments
`id, resource_id, filename, storage_path, mime_type, size_bytes, sha256, language, uploaded_at`

### notices
`id, title, body, issuer, reference_number, published_at, valid_until, district, status`

### users
`uid, display_name, role, active, mfa_enrolled, created_at, last_login`

### audit_logs
`id, actor_uid, action, object_type, object_id, timestamp, before_version, after_version, reason`

## 6. Suggested API contract
- `GET /v1/public/resources?district=Cachar&language=en`
- `GET /v1/public/resources/{id}`
- `GET /v1/public/notices?district=Cachar`
- `GET /v1/public/manifest?district=Cachar`
- `POST /v1/admin/resources` (administrator only)
- `PATCH /v1/admin/resources/{id}` (administrator only)
- `POST /v1/admin/resources/{id}/publish` (administrator only)
- `POST /v1/admin/resources/{id}/archive` (administrator only)
- `GET /v1/admin/audit-logs` (administrator only)

All admin endpoints require verified identity, role authorization and audit logging. Public endpoints return published items only.

## 7. Security and privacy
- Public read access must be limited to published public records.
- Deny writes by default; admin writes require server-side authorization.
- Never embed admin secrets or service-account keys in the Android APK.
- Use HTTPS, MFA, least privilege and secure session handling.
- Validate file type and size; scan uploads before publication.
- Keep audit logs append-only for ordinary admin users.
- Back up database and documents; periodically test restoration.
- Do not collect children's personal data in the public app.
- Publish a privacy notice and contact route before production release.

## 8. Offline and synchronisation
- App downloads a manifest containing content IDs, versions, language and checksums.
- Download only new or changed published records and attachments.
- Verify checksum before replacing local copy.
- Keep last-known-good content available if sync fails.
- Clearly show last successful sync time and any superseded notice.
- Do not delete local records until a confirmed newer version is available.

## 9. Multilingual requirements
- English, Assamese and Bengali are separate reviewed content records linked by a shared content group ID.
- Language selection must change actual displayed content, not just the selector label.
- Translation workflow: draft -> fluent translation -> subject review -> publish.
- Preserve original source document and clearly mark translated summaries as translations.

## 10. Admin portal screens
1. Secure login and MFA
2. Dashboard: draft, published, expiring and recently updated counts
3. Resource list with filters (district, category, language, status)
4. Create/edit resource form
5. Attachment upload and source metadata
6. Preview in English/Assamese/Bengali
7. Publish confirmation
8. Notices and expiry management
9. Audit history
10. Admin account and access management

## 11. Pilot acceptance criteria
- A member can open and search public resources without creating an account.
- App opens previously synced content with airplane mode enabled.
- Only authorised administrator can publish or modify content.
- Public API never returns drafts or archived restricted content.
- Each item displays source and update metadata.
- Failed sync does not erase usable local content.
- Assamese and Bengali content is reviewed before it is labelled available.
- Accessibility, readability and usability are tested with SMC members in Cachar.

## 12. Deployment prerequisites
- Written approval/authorisation for the administrator role and content sources.
- Verified official documents and reviewed translations.
- Domain and hosting/backend project owned by the responsible organisation.
- Privacy notice, retention policy and support contact.
- Security review, backup/restore test and pilot feedback.
- App signing key securely controlled by the publishing organisation.

## 13. Current deliverable boundary
This ZIP contains a starter Android Studio project and implementation specification. It is not a signed APK, production backend, live administrator portal, or officially approved government application. Cloud services, credentials, hosting, real district notices and verified translations must be configured before production use.
