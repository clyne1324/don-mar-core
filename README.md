# Don Mar Core — Sangguniang Bayan Management System v0.7

## Separate Developer and System Admin accounts
This version creates two separate privileged roles:
- **Developer**: full system access, including administration, user management, audit records, and protected system-level functions. The Developer role bypasses ordinary role restrictions.
- **System Admin**: manages day-to-day office accounts and operations. A System Admin cannot create another Admin or Developer account.

The Developer account is protected from being created or changed through the ordinary Admin user-creation screen. Keep its credentials private. Do not share the Developer login with office staff.

## Set up the Developer account
1. Extract this folder on the computer that will act as the office server.
2. Copy `.env.example` to a file named `.env`.
3. Open `.env` and set unique values for `SESSION_SECRET`, `INITIAL_DEVELOPER_USERNAME`, `INITIAL_DEVELOPER_NAME`, `INITIAL_DEVELOPER_PASSWORD`, and `INITIAL_ADMIN_PASSWORD`. Use long, different passwords (at least 12 characters; a longer random password is better).
4. Run `npm install` then `npm start` in this folder.
5. On the server open `http://localhost:3000`.
6. Sign in using the Developer username and password you entered in `.env`. The account name and role appear at the top of the screen.
7. Open **Users & Audit** and create the separate System Admin account. Choose the `System Admin` role only while signed in as Developer.
8. Give the System Admin credentials to the authorized office administrator, not the Developer password.

If the Developer account does not already exist and `INITIAL_DEVELOPER_PASSWORD` is left blank, the server generates a random temporary password and prints it once in the server console. Save it immediately. For a controlled setup, set the password in `.env` before the first start.

**Existing v0.2 or v0.3 database:** this version adds the Developer account on startup if one does not already exist. Existing office records and the existing Admin account remain in the same database. If a Developer account already exists, startup will not overwrite its password from `.env`.

## Run the office server
Requires Node.js 20+.
- Other devices on the same office Wi-Fi/LAN can open `http://SERVER-IP:3000` (replace SERVER-IP with the office server's LAN IP). Configure the firewall for trusted LAN access only.
- LAN/offline operation requires the office server and router/Wi-Fi to remain powered. Internet is not required for devices on the same local network.
- Online operation needs deployment to an HTTPS host with persistent storage, backups, monitoring, and a secure database. Do not expose the office server directly to the public internet.
- PWA shell is cached for launch, but full offline data editing/synchronization is NOT implemented yet. The server is still required to read/write shared records.

## Phase 2 — AI Legislative Drafting Assistant
The AI Assistant now has separate workflows for **resolutions** and **ordinances**. It collects the title, purpose, background, proposed action, optional legal basis, and output language (English or Bisaya). It can:
- Generate a structured first draft using the configured AI service, or create an offline template when no AI key is configured.
- Save drafts in the local SQLite database, reopen them, edit the text, copy it, and print it.
- Add a reviewed draft to the Resolutions or Ordinances register with the status **Draft - For Review**. This does not approve or enact the measure.
- Keep a basic audit trail of draft creation, edits, and transfer to the register.

### Enable live AI drafting (optional)
1. Create an API key in your organization's approved OpenAI Platform account.
2. Put `OPENAI_API_KEY=your_secret_key` in the server's private `.env` file. Optionally set `OPENAI_MODEL` to a model enabled for that account.
3. Restart the server. The AI Assistant page will show whether AI is configured.
4. Never put the API key in `public/index.html`, send it to users, or commit `.env` to source control. Keep `.env` readable only by the server administrator.
5. AI requests require internet access. Without the key, the local offline template still works, but it is not generative AI and its Bisaya option will display an English-template notice.

**Privacy and cost:** When live AI is enabled, the form content is sent to the configured OpenAI API for drafting and may incur API charges. Do not submit confidential, privileged, sensitive personal, or otherwise restricted information unless the municipality has authorized that processing and completed its privacy/security review. The application stores generated drafts in its local database. API requests set `store: false`, but this is not a substitute for reviewing the provider's current data controls and your organization's requirements.

## Phase 3 — Approved Legislative Reference Library and AI Retrieval
The AI Assistant now includes a searchable reference library for previously approved resolutions and ordinances. Authorized users (Developer, System Admin, and Secretary) can add a reference by uploading a text-readable PDF, DOCX, or TXT file, or by pasting its full text. Enter the official title, measure type, number, year, approval date, and a short summary. The original uploaded file is retained in the server uploads folder.

When preparing a new draft with the live AI service enabled, the server retrieves up to six relevant references from the library and from existing records marked Approved, Enacted, or Adopted. Users can also select specific library references. Retrieved text is sent with the drafting request so the assistant can compare prior wording and identify references used. The generated draft stores a record of which references were retrieved.

**Important reference limitations:**
- Only add authentic, approved, final copies. Do not add draft measures as approved references.
- Scanned/image-only PDFs are not OCR-processed. Convert them to searchable PDFs or paste verified text.
- DOC and image formats are not supported for the reference library; use DOCX, PDF, or TXT.
- Existing approved records are searchable from their text/details field. If an existing record has only an attachment and no text in its details, upload its approved document to the reference library as well.
- The offline template mode can list reference titles but cannot read, compare, or reason over their contents. Actual reference-assisted drafting requires the configured AI API and internet connection.
- Search uses basic keyword matching, not a legal database or semantic vector search. It may miss relevant measures. Always search manually and verify the full official copy.
- A previous ordinance or resolution may have been amended, repealed, superseded, or invalidated. The assistant is instructed to flag validity checks, but cannot establish current legal effect.
- Reference text may contain confidential or personal information. Only upload material approved for this system and AI processing under municipal privacy/security rules.

### Upgrade from v0.4
Back up the entire existing project folder, especially `data/` and `uploads/`, before replacing files. Extract v0.5 over a copy of the existing project (preserve the existing `.env`, `data/`, and `uploads/` folders), then run `npm install` to install the PDF/DOCX text extraction packages and restart with `npm start`. The database schema adds the reference library and a references-used field automatically; existing AI drafts and legislative records are retained.

## Included server functions
Login sessions; separate Developer and System Admin roles; secretary, presiding, member and staff roles; shared SQLite records; file uploads; event list; internal chat; basic audit log; demonstration voting; AI legislative draft history and editing; approved legislative reference library with PDF/DOCX/TXT text extraction, search, and AI reference retrieval.

## Important limitations before real government use
- Voting is NOT legally or procedurally validated: no quorum, attendance, eligibility, roll-call/certification, vote corrections or formal presiding-officer confirmation. Do not use it for official decisions.
- AI drafting and reference-assisted analysis require a valid server-side `OPENAI_API_KEY`, a model enabled for that account, and internet access. Without it, only an offline template is available; the template cannot analyze reference contents. AI-generated drafts can be inaccurate and are not legal advice or approved measures. All content must be reviewed by the Secretary and authorized legal reviewer.
- Basic user management needs stronger production controls, MFA, password reset, CSRF protection and security testing.
- File uploads need malware scanning, encrypted storage, retention rules and backups.
- Full offline-first data capture, queueing, conflict resolution and synchronization remain a future phase.
- Before internet deployment enable HTTPS, `NODE_ENV=production`, secure session secrets/cookies, backups and monitoring.
- Obtain review by the municipal legal officer, Secretary to the Sanggunian, Data Protection Officer and IT/security personnel under applicable Philippine privacy, records and legislative procedures.


## Phase 4 — Multi-user permissions, dedicated office server, and backup

### Office user roles
Create separate accounts for the Vice Mayor (`vice_mayor`), SB Members (`member`), Secretary to the Sanggunian (`secretary`), administrative staff (`staff`), System Admin (`admin`), and the protected Developer (`developer`). The Developer has system-level access. The System Admin manages day-to-day user accounts and office operations but cannot create or manage Developer accounts.

### Document-level access controls
- Each new legislative record can be assigned to one or more roles when it is created. The record-entry prompt accepts comma-separated role names: `admin`, `secretary`, `vice_mayor`, `presiding`, `member`, and `staff`. Leave the prompt blank to allow all office roles.
- Each approved reference-library document has a role access selector. New reference documents default to System Admin and Secretary only; choose additional roles when appropriate.
- The Developer can administer and access all documents. Other users see only records and reference documents assigned to their role (or their user ID when explicitly assigned through the API).
- The same access checks apply to the AI retrieval process and original-file download endpoints. The AI cannot retrieve reference-library or approved-record text that the requesting user cannot access.
- Existing v0.5 records are migrated with access for all office roles to preserve their previous shared-office behavior. Existing v0.5 reference-library documents retain the migration default of Developer, System Admin, and Secretary. Review these permissions after upgrading.
- AI draft history is limited to the creator, Developer, System Admin, and Secretary. Editing remains limited to the creator or an authorized administrator.

**Important:** This is role-based document access, not a full records-classification or legal-retention system. Review access assignments before uploading confidential or restricted documents. Do not rely on the app alone for statutory privacy compliance.

### Dedicated office computer
Install Node.js 20 or newer on a dedicated office computer. Keep it connected to a reliable power supply and the office LAN/router. Set a fixed/reserved LAN IP address on the router, then authorized devices on the same network can open `http://SERVER-IP:3000`. Configure the computer firewall to allow the app only on the trusted office network. Do not expose port 3000 directly to the public internet.

### Automatic local and cloud-synchronized backups
The server now creates a backup at startup and then at the interval set by `BACKUP_INTERVAL_HOURS` (default: 24 hours). A backup contains a consistent SQLite database snapshot and a copy of the `uploads/` directory. The Developer can also use **Users & Audit → Create backup now**.

To make these backups cloud-synchronized:
1. Install and sign in to the municipality-approved cloud-drive desktop client on the dedicated server computer (for example, the organization's approved OneDrive or Google Drive account).
2. Create a private folder inside that synchronized drive, such as `SB-Portal-Backups`.
3. Set `BACKUP_DIR` in `.env` to that folder's full local path. Example Windows: `BACKUP_DIR=C:/Users/OfficeUser/OneDrive/SB-Portal-Backups`.
4. Keep `BACKUP_INTERVAL_HOURS=24` (or choose an interval approved by the office IT administrator), restart the server, and verify that a new dated backup folder appears locally and later in the cloud drive.
5. Periodically test restoring a backup on a separate test computer. A backup is not proven until restoration has been tested.

Cloud transfer is performed by the installed cloud-drive sync client; this application does not directly authenticate to or upload to a cloud provider. Cloud backup therefore requires internet access and the sync client to be running. Local LAN operation continues without internet. Restrict cloud-folder membership to authorized personnel, enable MFA on the cloud account, and use device/storage encryption (such as BitLocker or FileVault) where available. Keep a separate offline backup copy. Never put `.env` or API keys in a shared cloud folder.

### Upgrade from v0.5
1. Stop the v0.5 server.
2. Make a separate copy of the entire v0.5 project, especially `.env`, `data/`, and `uploads/`.
3. Extract v0.6 into a new folder.
4. Copy the existing `.env`, `data/`, and `uploads/` into the v0.6 folder. Do not overwrite the new `server.js` or `public/` files with older files.
5. Review the new `BACKUP_DIR` and `BACKUP_INTERVAL_HOURS` settings in `.env` (copy these lines from `.env.example` if they are missing). Keep the existing API key and session secret private.
6. Run `npm install`, then `npm start`.
7. Log in as Developer, check user roles, review the access of existing references, create a manual backup, and test access using a normal staff/member account.

### Phase 4 limitations
- Cloud synchronization depends on a separate cloud-drive client and internet connection; the app does not provide direct cloud-provider integration or encrypted cloud upload.
- Restore is a documented manual IT procedure, not yet a one-click restore feature.
- Role-based permissions require careful configuration and review. The app does not yet provide a complete document-classification policy, per-user visual permission editor, MFA, CSRF protection, malware scanning, or formal retention/disposal workflows.
- Full offline editing and synchronization remain unimplemented. Users can work on the office LAN while internet is down, provided the server and LAN remain available.
- Voting remains demonstration-only and must not be used as an official legislative voting record until all procedural requirements are implemented and legally reviewed.


## Phase 5 — Don Mar Core interface branding
The interface title and installed-app name are now **Don Mar Core**. The Don Marcelino municipal seal appears on the login screen, sidebar, top header, and dashboard welcome panel. The image is referenced from Wikimedia Commons (Don Marcelino Seal.png); the file page identifies the source as the Municipal Government of Don Marcelino, Davao Occidental. The service worker attempts to cache the seal for subsequent offline launches. An internet connection may be needed the first time the image is loaded. If the municipality provides a higher-resolution approved PNG/SVG, replace the image URL in `public/index.html` and `public/sw.js` with the local asset path to make the branding fully self-contained.

The seal is an official insignia. Confirm its authorized use and the final branded interface with the Municipal Government before production deployment.


## Version 0.8 – Legislative document library update

- The Agendas page keeps its existing layout and does not show a voting action button. The separate Voting Center remains a separate navigation page.
- Resolutions and Ordinances now use a document library with a 30% file list and 70% preview panel.
- Upload opens a popup with a file-name field and file chooser. PDF, DOC/DOCX, TXT, JPG and PNG files are accepted up to 25 MB.
- Users can select multiple documents. Authorized administrators and the Secretary can permanently delete selected legislative documents after confirmation. The Developer retains system-level permissions.
- PDF, Word text, TXT and image previews are served only after the server checks the signed-in user's record permissions. Unsupported file formats can be downloaded instead.
- Deleting documents also removes their associated voting rows and records the deletion in the audit log.

Before production use, test the updated interface and upload/preview/delete workflows with the municipality's actual user roles and backup procedure.


## Don Mar Core v0.8 Update 1 (v0.8.1)

This update extends the existing v0.8 web interface and server:

- **Agendas:** 30% list / 70% document preview layout, with approve, not approve, and abstain voting controls for permitted roles.
- **Resolutions and Ordinances:** retain the 30% / 70% library layout, upload popup, search, multi-select, preview, and confirmation before permanent deletion.
- **Navigation:** desktop sidebar can be hidden and shown; mobile retains its menu drawer.
- **Floating Internal Chat:** draggable chat window with messages sent through the existing authenticated chat API.
- **Floating AI Assistant launcher:** draggable icon opens a prompt panel and transfers the prompt to the existing AI drafting workspace.
- **Account Settings:** each signed-in user can update their display name, profile photo (JPG/PNG), and basic personal information.

### Important limitations and security notes

- Voting remains **demonstration voting only**. Do not use it as an official legislative vote until quorum, attendance, member eligibility, roll-call procedures, certification, correction handling, and the complete audit trail are implemented and validated against applicable rules.
- The floating AI panel is a shortcut into the existing AI drafting workspace; it is not a separate free-form AI chat service.
- Account profile information and photo files are stored on the office server. Protect server access and backups accordingly.
- This is a source-code update, not a compiled desktop or mobile application. Test on a staging copy before deploying to the office server.


## Update v0.8.2 — Session and Event Calendars

- Sessions now have a month-calendar view with an **Add Session** form for session name, date, time, venue, and notes.
- Selecting a session on its date opens its saved session record and agenda list.
- Authorized office users can add agenda items directly to a session. Session agendas are stored with the session and remain available when reopening a past date.
- **Save / Complete session** marks the session completed without deleting its agenda.
- The Calendar page now has a month-calendar view and an **Add Event** form for event name, date, time, venue, and details.
- Existing events and existing legislative records are preserved. Database changes are additive; new session and event fields are created automatically on startup.

### Updating from v0.8.1
Back up the whole existing project folder, especially `data/`, `uploads/`, and `.env`. Replace the application files with this update while preserving those three items. Run `npm install` if needed, then restart with `npm start`. Do not delete the existing database.


## Update v0.8.4 — Agenda upload popup

The Agendas page now opens an **Add Agenda** popup instead of using browser prompts. Enter the agenda name, choose the agenda document, and select **Save agenda**. The uploaded file is stored with the agenda record and appears in the agenda list and document preview. Existing session-linked agendas and the session/event calendars are retained.

This update uses the existing `/api/records` upload endpoint and the existing records database; no new database migration is required. Back up the database and `uploads` folder before replacing the application files.


## v0.8.4 Session-to-Agenda workflow

- Selecting a session from the Sessions calendar opens the Agendas page for that session.
- Session agenda items and uploaded documents are stored against that session and remain available after completion.
- The session page no longer displays a separate agenda list underneath the calendar.
- Completing a session makes its agenda read-only; saved agenda documents remain accessible from the Agendas page.


## v0.8.5 agenda voting update

Agenda voting now opens a dedicated vote dialog with green YES, red NO, and gray ABSTAIN choices. Each submitted ballot is stored in the office SQLite database. The agenda preview displays current vote totals and each member's current vote, with a collapsible full voting history. Existing vote records are retained; new submissions are additionally appended to the vote history. Back up the `data/sb.sqlite` database and `uploads/` folder before updating.


## Facebook Pages integration (initial implementation)

This build adds a Facebook Pages module for the Vice Mayor and 14 SB Members (15 Page connections total). Each official must sign in to their own portal account and authorize a Facebook **Page** they manage. Personal Facebook profiles are not supported by the Pages API.

### Required deployment and Meta setup
1. Deploy the portal to a stable public HTTPS domain with persistent SQLite storage. A MacBook running only on localhost/LAN cannot receive Meta Webhooks.
2. Create a Meta Developer App, add the Facebook Login and Webhooks products, configure the valid OAuth redirect URI as `https://YOUR-DOMAIN/api/facebook/callback`, and configure the Page `feed` webhook field with callback `https://YOUR-DOMAIN/api/facebook/webhook`.
3. Configure the Page permissions `pages_show_list`, `pages_read_engagement`, `pages_manage_posts`, and `pages_manage_metadata`. Meta may require App Review / Business Verification and the relevant access level before non-app-role officials can authorize it.
4. Copy `.env.example` to `.env` and set `FB_APP_ID`, `FB_APP_SECRET`, `FB_REDIRECT_URI`, `FB_WEBHOOK_VERIFY_TOKEN`, and `FB_TOKEN_ENCRYPTION_KEY`. Generate the encryption key with `openssl rand -hex 32`. Keep `.env` private and out of source control.
5. Set `FB_GRAPH_VERSION` to a currently supported Graph API version for your Meta App. Restart the server.
6. Each of the 15 officials signs in to their own system account, opens **Facebook Pages**, and selects **Connect my Facebook Page**. They must grant the app access to the intended Page and have sufficient Page task permissions.
7. Test with one Page first. Confirm it appears in the dashboard, publish a text test post, then create a new Page post and verify the webhook records it.

### Current scope and limitations
- The first implementation supports OAuth connection, encrypted Page-token storage, text publishing, Page feed webhook receipt, deduplication, and a shared post history.
- Incoming posts are fetched using the Page token and stored with text, permalink, creation time, and available attachment metadata. Facebook may restrict fields/media based on permissions and API behavior.
- System-to-Facebook publishing currently supports text posts. Photo/video publishing is not yet included.
- The integration does not copy arbitrary personal-profile posts. It only supports Facebook Pages explicitly authorized by the Page manager.
- Meta App Review, Business Verification, production hosting, DNS/TLS, and authorization must be completed by the municipality. This source code alone cannot activate those external services.


## Don Mar Core v0.8.7 — Meeting Minutes & Session Recording

- Adds a bottom-docked Meeting Minutes & Recording panel to the selected session's Agenda page.
- Developer and System Admin can enable the feature and assign one active Secretary account under Users & Audit.
- Only the assigned Secretary account can use the minutes and recording API; authorization is enforced server-side.
- The Secretary can record audio in a supported browser, pause/resume, stop, save it to the server, and download saved session recordings.
- The Secretary can save attendance, proceedings, motions, resolutions/decisions, action items, and adjournment as session minutes.
- Meeting minutes can be downloaded as a Word-compatible `.doc` file or printed/saved as PDF from the browser.
- Audio files and minutes metadata are stored with the application and included in server backups.

**Deployment notes:** Audio capture requires a browser secure context (HTTPS on office-network devices; localhost is generally allowed for local testing) and microphone permission. Inform attendees and obtain any required authorization before recording. The initial release saves audio but does not automatically transcribe it. Test microphone access, long-session file sizes, downloads, backups, and role restrictions on a staging copy before production use.


## v0.8.8 — Account management and temporary password reset

- Developer and System Admin can deactivate ordinary user accounts from Users & Audit. Deactivation preserves existing records and audit attribution.
- The Developer can also deactivate System Admin accounts, provided at least one active System Admin remains. The Developer account itself is protected.
- Developer and System Admin can generate a temporary password for an active account within their permission level. The temporary password is shown once and the user must set a new password at their next sign-in.
- Temporary passwords are generated on the server and stored only as bcrypt hashes. Password reset actions are recorded in the audit log without logging the password.
- Deactivated accounts are blocked from subsequent API access. If the deactivated account was assigned Meeting Minutes & Recording Secretary, that feature is automatically disabled.


## v0.8.9 — Meeting Minutes access fix
- Meeting Minutes & Recording is now visible to the assigned Secretary, Developer, and System Admin when the feature is enabled.
- Developer and System Admin can access session minutes and recordings.
- The button is visible on the general Agendas page; if no session is open, the panel provides a session selector.
- Server-side authorization enforces the same access rules.


## v0.8.10 — Agenda correction and mobile usability update

- Added a selected-agenda **Delete agenda** action in the upper-right of the agenda preview panel.
- Agenda deletion is restricted on the server to Developer, System Admin, and Secretary accounts. The server validates that the target record is an agenda, removes its stored attachment and associated votes, and writes a `DELETE_AGENDA` audit entry.
- Added a confirmation prompt before permanent deletion.
- Improved the phone layout for the navigation/header, agenda document panels, controls, floating chat, and meeting-minutes workspace.
- The mobile Menu opens the navigation drawer; choosing a page closes the drawer.
- Bumped the service-worker cache version so clients can receive the updated interface.

### Upgrade safely

Back up the existing project folder and especially `data/`, `uploads/`, and `.env` before replacing application files. Extract this update over a copy of the existing project. Preserve the existing `.env`, `data/`, and `uploads/` folders. Then run `npm install` if needed and restart with `npm start`. No database migration is required for this update.


## v0.8.11 — Agenda delete permission and cache refresh fix
- Added the developer role to the server-side agenda deletion authorization (Developer, System Admin, and Secretary).
- Kept deletion confirmation, attachment cleanup, vote cleanup, and audit logging.
- The agenda preview always shows the Delete control when an agenda is selected; unauthorized roles see it disabled with an explanation.
- Bumped the service-worker cache and enabled immediate activation/update checks to prevent older interface files from remaining cached.


## Phase 5 — Philippine Legal Research Library and AI Legal Research (v0.9)
The Legal Research page provides full-text search over legal documents that an authorized user has indexed by uploading a text-readable PDF, DOCX, or TXT file, or pasting verified text. Metadata includes category, official title, citation, year/date, source name/URL, a manually entered status assessment, and amendment/repeal notes. Users can search by title, law number, section text, keywords, category, and subject. Developer/System Admin can delete entries; Developer, System Admin, and Secretary can add entries.

The page links to the Supreme Court E-Library, Lawphil, Official Gazette, the 1987 Constitution, and RA 7160. These links are research entry points, not a preloaded or automatically synchronized copy of every Philippine law. The local searchable corpus starts empty and must be populated with verified source documents. Scanned PDFs require OCR before upload.

The AI Legal Assistant retrieves matching indexed documents and sends excerpts to the configured server-side OpenAI API for a source-grounded response. It returns the retrieved sources and a legal-research disclaimer. It refuses to claim that a statute is current merely because it exists in the library. AI legal research requires `OPENAI_API_KEY`, internet access, and an enabled `OPENAI_MODEL`. AI responses are not legal advice and must be checked against official current publications and reviewed by the municipal legal officer/authorized counsel.

**Important limitations:** This release does not crawl or automatically download the entire Lawphil, Supreme Court E-Library, or Official Gazette corpus; does not automatically detect amendments/repeals; does not certify the current validity of laws; and does not provide legal opinions. Amendment/status fields are user-entered and must be verified. Do not upload copyrighted, confidential, privileged, or personal material unless the municipality has authority and has completed privacy/security review. Back up `data/` and `uploads/` before upgrading. Preserve `.env`, `data/`, and `uploads/` when replacing application files.
