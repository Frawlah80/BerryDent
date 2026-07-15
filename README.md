# BerryDent

BerryDent is a futuristic desktop-first dental clinic record system built with Kotlin, Jetpack Compose Desktop / Compose Multiplatform, Room, SQLite, and a LAN-ready client/server launcher architecture.

The app is designed for real clinic workflows: patient records, visit history, billing, appointments, odontograms, X-ray markup, patient files, doctors, backups, imports, statistics, and multi-computer clinic syncing.

## Highlights

- Desktop-first Compose UI with Light, Dark, and Berry themes
- Launcher with separate Client and LAN Server Console windows
- Local-only mode or shared LAN server mode
- Persistent Room/SQLite storage
- Patient records with profile photos and file folders
- Visit, payment, appointment, doctor, odontogram, and X-ray workflows
- Revenue dashboard and advanced statistics
- Full clinic backup/export/import/delete-all controls
- Patient-specific media/file manager
- X-ray viewer with markup and patient-folder export
- Futuristic glass/AMOLED-inspired visual system with optional animations

## App Modes

### Launcher

BerryDent opens into a themed launcher instead of directly opening the clinic client.

Launcher features:

- Launch Client in a separate window
- Launch Server Console in a separate window
- Keeps launcher open while client/server are running
- Brings already-open client/server/launcher windows to front
- Auto-update placeholder area for future update support
- Uses the same BerryDent theme system as the main app

### Client

The client is the clinic workstation UI used by dentists/reception staff.

Client features:

- Starts with server discovery unless offline-only mode is enabled
- Can continue locally if no server is found
- Can connect manually to a server by host, port, and token
- Shows live database status:
  - Online
  - Offline - Local
- Keeps user preferences local per PC:
  - Theme
  - Animations
  - Date/time format
  - Financial privacy toggles
  - Window/sidebar state
  - Saved server connection

### Server Console

The Server Console hosts shared clinic data for LAN clients.

Server features:

- Start / Stop / Restart / Kill server controls
- Server does not auto-start just by opening the console
- Shows server status
- Shows LAN address, port, token, server ID, database path, patient-files path, and discovery port
- Each connection detail can be copied individually
- Server settings popup for theme and data management
- Basic server logs by default
- Developer mode for verbose logs
- LAN discovery beacon
- Short clinic token support
- Connected client count
- Server-owned database and patient file storage

## Architecture

BerryDent follows a layered approach:

- `data`
  - Room entities
  - DAOs
  - migrations
  - local database creation
- `domain`
  - patient, visit, payment, appointment, tooth, file, and clinic models
- `presentation`
  - Compose UI
  - ViewModel/state management
  - settings
  - dialogs
  - client workflows
- `server`
  - embedded LAN server runtime
  - discovery
  - authenticated API/snapshot sync foundation

State is driven through Kotlin coroutines and `StateFlow`, so UI surfaces recompose when repository/database state changes.

## Themes and UX

BerryDent includes three selectable themes:

- Light
  - crisp clinical white/blue surfaces
  - high readability for bright clinics
- Dark
  - AMOLED-style true dark surfaces
  - cyan clinical accents
- Berry
  - deep black/burgundy AMOLED base
  - neon strawberry/rose accents

UI/UX features:

- Glassmorphism-inspired panels
- Neon outline controls
- Transparent futuristic buttons
- Hover glow behavior
- Optional animation toggle for lower-end PCs
- Futuristic display typography for headings/buttons
- Readable clinical text for forms and history
- Compact icon-based actions where space matters

## Dashboard

The Dashboard focuses on daily clinic operations, not cosmetic demo widgets.

Dashboard features:

- Today revenue
- This week revenue
- This month revenue
- This year revenue
- Revenue privacy eye toggle
- Revenue cards can be shown/hidden
- Today’s appointments
- Recent visits
- Recent payments
- Outstanding balances
- Export clinic summary CSV

Revenue is based on payments actually received, not total treatment charges.

## Statistics

Statistics provides flexible financial reporting.

Statistics features:

- Daily statistics
- Weekly statistics with start/end date range
- Monthly statistics by month/year
- Yearly statistics
- Custom date range
- Previous/next range navigation
- Separate financial privacy eye toggle from Dashboard and Patient views
- Revenue, payments, balances, and activity summaries

## Patient Records

Patient management is the core clinic workflow.

Patient features:

- Add patient
- Edit patient
- Confirmed delete
- Search by:
  - name
  - phone
  - email
  - unique ID
  - contact text
- Optional phone number
- Optional email ID
- Date of birth with configurable date format
- Automatic date separators while typing
- Interactive date picker
- Patient-specific dentition mode:
  - permanent teeth
  - milk teeth
- Patient notes
- Patient profile picture
- Click profile avatar/letter to set/change photo
- Patient UUID copied to clipboard by clicking ID
- Patient summary:
  - total charge
  - received
  - balance
  - contact details
  - notes
- Patient billing privacy toggle

New patients use UUID-style IDs. Existing patient IDs are preserved so old relationships do not break.

## Doctors

Doctors are managed from Settings.

Doctor features:

- Add doctor name and phone number
- Automatically displays names as `Dr. Name`
- Edit doctor name and phone number
- Delete doctor
- Optional default doctor per client/workstation
- Default doctor preselects for new visits and appointments
- Dentist can still choose a different doctor or no doctor
- Doctor picker opens in a popup instead of consuming vertical form space
- Historical visits/appointments keep a doctor-name snapshot, so deleting a doctor later does not erase old clinical history

## Visits and Clinical History

Visit logging is patient-specific.

Visit features:

- Treatment/reason field
- Clinical notes
- Total charge
- Amount received during the visit
- Treating doctor selection
- Treatment/reason templates
- Editable visit history
- Delete visit with confirmation
- Per-visit balance calculation
- Later payments linked to unpaid visits
- Overpayment prevention
- Exact minor-unit money storage instead of floating-point billing

Visit history shows:

- treatment/reason
- date/time
- clinical note
- charge
- paid
- balance
- treating doctor

## Treatment / Reason Templates

Settings supports reusable clinic-wide treatment templates.

Template features:

- Manage templates in a popup
- Add template reasons/treatments
- Delete templates
- Pick a template from the visit form
- Still allows free typing custom treatment/reason text

## Payments and Billing

Billing is visit-linked and balance-aware.

Payment features:

- Payment received during visit
- Later payment dialog
- Select only unpaid visits
- Payment method
- Payment note
- Payment date/time
- Payment history popup
- Exact integer minor-unit arithmetic
- Rejects:
  - negative amounts
  - invalid amounts
  - overpayments
  - total charge below already-paid amount

Financial privacy is independent between:

- Dashboard
- Statistics
- Patient details

## Appointments and Calendar

Appointments can be created from the patient profile or the calendar.

Appointment features:

- Patient selector/search
- Date
- Time
- Duration
- Purpose/treatment
- Assigned doctor
- Status updates:
  - waiting
  - confirmed
  - completed
  - cancelled
- Appointment history/upcoming appointments popup per patient
- Calendar displays assigned doctors where relevant
- Multiple appointments at the same time are supported
- Clicking empty calendar slots opens a prefilled scheduling dialog

Calendar modes:

- Day
- Week
- Month

Calendar input respects the configured time/date formats.

## Odontogram

The odontogram is patient-specific and appears inside the patient profile only.

Odontogram features:

- Permanent teeth
- Milk teeth
- Universal numbering
- FDI numbering
- Patient-specific dentition mode
- Clickable tooth blocks
- Status dialog per tooth
- Multiple custom labels per tooth
- Hover bubble showing tooth labels/status
- Hover overlay does not move layout
- Tooth label stack shows multiple labels vertically

Tooth statuses:

- Healthy
- Cavity
- Filling
- Crown
- Missing
- Implant
- Periodontal problem

Visual treatments:

- Cavity hatch pattern
- Crown icon
- Implant cone-style marker
- Periodontal exclamation marker
- Missing/filling/crown/implant state coloring

## Patient File Manager

Every patient has a dedicated folder under the BerryDent data folder

File manager features:

- Open patient folder
- Import files
- File comments
- Edit display name
- Edit label/category
- Add custom file labels
- Delete files
- Open files
- Search files/comments
- Filter by label/category
- List view
- Grid/tile thumbnail view
- Image thumbnails
- PDF/document styled tiles
- Files without a custom label appear under Other

Supported file categories:

- Images
- X-rays
- PDFs
- Documents
- Other
- Custom labels

Imported files are copied into BerryDent storage instead of only referencing the original source path.

## X-Ray Vault

The X-Ray Vault is a radiographic viewer and markup workspace.

X-Ray features:

- Open PNG/JPG/JPEG/BMP radiographs
- Dark radiograph viewport
- Pan/reposition mode
- Ctrl + mouse wheel zoom
- Zoom slider
- Brightness slider
- Contrast slider
- Laser pointer mode
- Marker/freehand drawing mode
- Circle markup
- Line markup
- Undo markup
- Clear/reset controls
- Export marked PNG to chosen save location
- Export marked PNG directly to selected patient folder
- Patient selector for X-ray export
- Optional export comment
- Exported X-rays appear in the patient file manager

## Data Management

BerryDent supports full data backup and recovery workflows.

Data management features:

- Export all data
- Import data
- Delete all data
- Server-side data management in Server Settings
- Client-side data management only when using offline/local mode
- Import warnings
- Delete-all requires strong confirmation
- Exports include:
  - database
  - patient folders
  - profile photos
  - X-rays
  - PDFs
  - documents
  - media files
  - metadata

CSV exports ask where to save instead of forcing a fixed folder.

## Settings

Settings features:

- Theme selection
- Animation toggle
- Currency selection
- Add custom currencies with symbol/name
- Date format:
  - DD/MM/YYYY
  - MM/DD/YYYY
  - YYYY-MM-DD
- Time format:
  - 24 hour
  - 12 hour
- Odontogram numbering:
  - Universal
  - FDI
- Treatment/reason templates
- Doctors management
- Offline/local-only mode
- Server discovery and connection controls when not offline-only

Local-only preferences are kept per client, while clinic-shared data is stored in the clinic database/server.

## Currency

Currency features:

- Default INR
- Indian digit grouping
- Built-in currencies:
  - INR
  - USD
  - EUR
  - GBP
  - AED
- Custom currency support
- Custom currency symbol display across money surfaces

## LAN Server / Client Sync

BerryDent can run as a local-only app or a LAN clinic system.

LAN features:

- Embedded server from the desktop app
- LAN server discovery
- Manual server connection
- Token-based connection
- Shared server database
- Shared patient files
- Client snapshot refresh / realtime sync foundation
- Connection success/failure popups
- Connection status pill
- Offline-only mode hides server controls

Shared server data:

- patients
- visits
- payments
- appointments
- tooth records
- tooth labels
- patient files
- profile photos
- treatment templates
- currencies
- doctors
- audit/server data

Local-only client data:

- theme
- animations
- date format
- time format
- financial privacy toggles
- default doctor
- window/sidebar state
- saved server connection
- offline-only preference

## Tech Stack

- Kotlin JVM
- Jetpack Compose Desktop / Compose Multiplatform
- Material 3
- Kotlin Coroutines
- StateFlow
- Room
- SQLite bundled driver
- Gson
- Ktor-style embedded LAN server architecture
- Java AWT file dialogs for desktop file picking/saving

## Current Status

BerryDent is a full-featured desktop clinic MVP with production-oriented workflows and a LAN server/client foundation. It is designed to continue evolving toward a multi-device clinic system while keeping local-only operation available for single-computer clinics.

## Important Note

BerryDent stores sensitive clinical and financial information. Before real-world medical deployment, review local laws and clinic requirements around privacy, encryption, authentication, audit retention, access control, backups, and medical data compliance.
