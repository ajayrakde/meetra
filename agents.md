# 📋 Builder.io Introductory Prompt (POC UI)

You are designing a **basic proof-of-concept website UI** in Builder.io.
The app is called **Meetra**. Its purpose is to let a user quickly **create, schedule, share, and host online meetings** without needing to log in.

The focus here is **only styling, visuals, and user experience**. Do not add functionality, APIs, payments, or integrations. Keep everything simple, minimal, and clean.

---

## 🎨 Visual Style Guidelines

* **Look & feel**: modern, minimal, easy to use, lightweight.
* **Color palette**:

  * Primary: Dark ink black (#111827)
  * Accent: Blue (#2563EB)
  * Neutral grays: #374151 (secondary elements), #E5E7EB (borders), #F9FAFB (background)
* **Typography**: Inter (or system sans-serif).

  * Headings: semibold, slightly larger than body text.
  * Body: regular, easy to read.
* **Spacing**: generous padding, clear whitespace, 8px spacing scale.
* **Corners**: rounded (10–12px).
* **Shadows**: soft, subtle for cards and buttons.
* **States**:

  * Buttons: hover lift or subtle background change.
  * Links: blue accent, underline on hover.
  * Inputs: clean border with clear focus state.

---

## 🧩 Components

Use these reusable visual components throughout the UI:

* **Container** (centered, max width \~900px).
* **Card** (white background, border, rounded corners, soft shadow, padding).
* **Button** (primary, secondary, ghost styles).
* **Input field** (with label above, rounded border).
* **Link** (styled text, accent blue).
* **Badge** (small pill for labels/status).
* **Notice/Alert** (inline info boxes for messages).

---

## 📄 Pages

### 1) Home Page (Create Session)

* Header with app name **AnonMeet** and tagline “Create • Schedule • Share”.
* Card section titled **Create a session**. Inside, show:

  * Title input (text).
  * Start time input (datetime-local).
  * Duration input (minutes, number).
  * Primary button: “Create session”.
* Subtext: “No login required.”
* After-create (mocked state): Show a **Links card** with:

  * Host link (readonly field + small “Copy” button).
  * Join link (readonly field + small “Copy” button).
  * Note: “Share the Join link with attendees. Keep the Host link secret.”

### 2) Host Console Page

* Title: **Host Console**.
* Session summary card: show title, scheduled time, duration, badges.
* Video area (mock only):

  * Local video tile placeholder (box labeled “Your Video”).
  * Remote participant tile placeholders (“Participant”).
* Control row below video:

  * Buttons: “Toggle Mic”, “Toggle Cam”.
  * Secondary/destructive button: “End session”.
* Notice text: “Only hosts can end the session.”

### 3) Join Session Page

* Title: **Join Session**.
* Session summary card: show title, time, duration.
* Video area (mock only):

  * Emphasized host tile placeholder.
  * One or more participant tiles as needed.
* Simple controls row: “Leave” button, guidance text “Your mic/cam are off by default.”
* Notice text for timing (example state): “This session will start soon. You’ll join automatically when it’s live.”

---

## 📱 Responsiveness

* **Mobile**: stack inputs and buttons vertically, make links full-width if needed, video tiles become single column or scroll horizontally.
* **Desktop**: use 2-column layouts when natural, e.g., form fields side by side.

---

## 🚫 Do Not Include

* No real form submissions.
* No authentication or login.
* No pricing, payment, or subscription flows.
* No API calls or SDK integrations.
* No extra pages (keep it to Home, Host, Join).

---

## 🎯 Goal

Produce a **clean POC UI prototype** in Builder.io with just the styling and UX:

* Clear cards, buttons, and inputs.
* Mock states for after-create, host session, and join session.
* Fully responsive visuals.
* Easy to understand at first glance.

