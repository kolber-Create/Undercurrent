# Changelog

## 1.4.1 (December 28, 2026)

- **Fix:** the type menu said "Sicknesse" and "Ongoing condition" was cut short. It now reads Sickness, Life stage and Ongoing condition, in the forms and in Settings.
- **Forms:** name boxes no longer prompt the iPhone to AutoFill a contact.
- **Data:** no changes.

## 1.4.0 (December 28, 2026)

- **Appointments:**
  - "+ Add appointment" on Home and on the Doctor tab, with doctor, time (defaults to tomorrow at 9 AM), reason and place.
  - Home shows the next 3 appointments with Prep report and Call buttons.
- **Diagnoses at a visit:**
  - Visit notes have a "Diagnoses from this visit" section.
  - Picking a sickness that's already logged and still going marks it as diagnosed. Otherwise a new entry starts at the visit time.
  - New sicknesses or conditions can be added right there.
  - Unpicking a diagnosis removes only an entry the visit itself created (if nothing else is attached to it).
- **Sicknesses:** a "Diagnosed by" doctor and date on any sickness, condition or life stage. It shows in Home, History, visit cards, the visit report and the Ask summary.
- **Say it:**
  - understands "diagnosed by Dr. Kim"
  - no longer splits sentences at "Dr."
- **Data:**
  - new optional fields: `dxDoc`, `dxAt`, `dxVisit` and `fromVisit` on sicknesses; `why` and `where` on visits
  - no migration needed; existing data is unchanged
  - the automatic copy is saved before the update

## 1.3.0 (December 21, 2026)

- **Ready to install on a phone:**
  - an app icon and a manifest, so it opens full screen from the Home Screen
  - works offline: the app is saved on the phone, and the latest version loads whenever there's a signal
  - Home shows how to install it when it's opened in Safari

## 1.2.0 (December 20, 2026)

- **Important numbers:**
  - Doctors can have a phone number, added from the Doctors list, a doctor's "+ New" row, or Important numbers.
  - Quick-add buttons for Neurologist, OB, Pediatrician, Primary care, Nurse line, Pharmacy, and Poison Control (filled in with 1-800-222-1222). Add or remove as many as you like.
  - Every number shows on the Ask tab as a tap-to-call button.
- **Home:** the next appointment card has a Call button when that doctor has a number.

## 1.1.0 (December 20, 2026)

- **New Ask tab:**
  - "What's going on?" shows the person's own history with a symptom: how often it happens, how long it usually lasts, how often it went away with nothing taken, what seemed to help, links to infusions and vaccines, seasons, and past doctor answers.
  - "When to call right away": 911 plus your own numbers and the doctors' advice, which you can edit.
  - "Ask Claude with my info": copies the question with a health summary to paste into the free Claude app. The user picks what's included and can preview it.
  - Save any question for the doctor.
  - Trusted sources, plus an optional patient portal link.
- **People:** an optional "Details for the Ask tab" field (age, allergies and so on).
- **Data:** no data changes. The new `ask` settings have defaults.

## 1.0.0 (December 20, 2026)

First version.

- **People:** a person switcher, and adding people from the header or inside any form.
- **Logging:**
  - one-tap logging of symptoms, things taken, sicknesses, life stages and conditions
  - editable start and end times
  - severity, notes and photos on symptoms
- **Check-ins:** open symptoms ask "Still have this?" every 24 hours. They can be turned off in Settings.
- **Say it:** type or dictate a sentence and it fills in the entries, using rules and the user's lists (no AI).
- **History:** filters, search, and 100 entries per page.
- **Insights:**
  - sick days by month and by season, and most common symptoms
  - symptoms after infusions and vaccines, and symptoms away from home
  - how long symptoms last with and without a treatment
  - sick days during life stages
- **Doctor:**
  - questions and answers, with search and a warning about similar questions
  - visit notes and the visit report
  - instructions to copy for Claude, and filling in visit notes from pasted text
- **Settings:**
  - editable lists, location and home, appearance
  - storage information and removing old photos
  - backup and restore, including photos
  - earlier copies of the data
- **Data:** data version 2. Photos are stored separately, and photos from earlier test builds were moved over automatically.
