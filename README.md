# Pre-Op Snapshot

A SMART on FHIR app that helps perioperative nurses check a patient's surgical readiness. It gathers pre-op labs, active medications, allergies, and conditions into one view and points out what needs attention before surgery.

Built by Charlie Tashjian, BSN, RN, for the HL7 Break the Code Fall 2026 FHIR App Builder Credential.

**Uses synthetic sandbox data only. For learning, not for clinical decisions.**

- **Live app:** https://tashjiancharlie-web.github.io/PreOp-Snapshot/
- **Start here to launch:** https://tashjiancharlie-web.github.io/PreOp-Snapshot/launch.html

## Launch instructions

You don't need an account, a client secret, or any settings. The app is already set up to use the SMART Health IT R4 sandbox with a **patient standalone launch**.

1. Open https://tashjiancharlie-web.github.io/PreOp-Snapshot/launch.html. It sends you to the sandbox's **Patient Login** page.
2. In the **Patient** list, keep **Mr. Bret Abdul Hayes**, who is already selected. The list shows only the eight sandbox patients who have pre-op labs.
3. Leave the password as it is. The sandbox accepts any password.
4. Click **Login**, then click **Approve**.
5. The sandbox sends you back to the app, which loads the snapshot.

**What a successful launch shows:** Bret Abdul Hayes, male, born July 16, 1963, with "5 of 6 pre-op labs on file" and a "Review before surgery" card that flags creatinine 2.8 mg/dL as high and lists medicines that raise bleeding risk, including clopidogrel. The sandbox is shared, so its data could change.

To try another patient, click **Sign out** and start again. Mrs. Addie Tremblay is a good example of a patient with most labs missing.

Public configuration values, already in `launch.html`:

| Setting | Value |
| --- | --- |
| Sandbox | SMART Health IT R4, `https://launch.smarthealthit.org` |
| Launch mode | Patient standalone |
| Client ID | `my_web_app` (public client, no secret) |
| Redirect URI | `https://tashjiancharlie-web.github.io/PreOp-Snapshot/index.html` |
| Scopes | `launch/patient openid fhirUser patient/Patient.read patient/Observation.read patient/AllergyIntolerance.read patient/MedicationRequest.read patient/Condition.read` |

## Requirement 1: Working app and clear purpose

**Intended user:** perioperative nurses getting a patient ready for surgery.

**Problem:** the information that decides whether a patient is ready is spread across the chart. A missing lab or a blood thinner is easy to overlook.

**What the user can do:** confirm who the patient is, see labs, medications, allergies, and conditions in one view, and read a short list of what to follow up before surgery.

**What changed from the starter app:** the starter signed in and showed the patient's name, gender, birth date, and age. This version adds:

- A pre-op labs table: hemoglobin, potassium, glucose, INR, PT, and creatinine
- High and low flags
- A marker on labs older than 30 days
- Active medications, with medicines that raise bleeding risk flagged
- Allergies, with reactions and high-risk warnings when they are recorded
- Active medical conditions
- A "Review before surgery" card that pulls the flagged items into one list
- Height, blood pressure, HDL, and LDL
- A "Show FHIR details" switch that labels each card with its FHIR resource

## Requirement 2: FHIR data retrieval and use

The app reads five FHIR R4 resources from the sandbox. It never writes data.

| Resource | Request | Used for |
| --- | --- | --- |
| Patient | `client.patient.read()` | Name, sex, birth date, age |
| Observation | `Observation?patient={id}&code={LOINC codes}&_sort=-date&_count=20` | Labs and recent results |
| MedicationRequest | `MedicationRequest?patient={id}&_count=100` | Active medications |
| AllergyIntolerance | `AllergyIntolerance?patient={id}&_count=100` | Allergies and reactions |
| Condition | `Condition?patient={id}&_count=100` | Active medical conditions |

**How they relate:** every Observation, MedicationRequest, AllergyIntolerance, and Condition belongs to a Patient. The app takes the patient ID from the authorized session and uses it in every search, so results are only for the patient chosen at sign-in.

**How responses are used:**

- **Labs:** one search per row. The app picks the newest result by date and shows its value, unit, and date.
- **Medications:** only orders with an active status. Names are matched to a short list of anticoagulants, antiplatelets, NSAIDs, and thrombolytics.
- **Conditions:** only current medical problems. Records such as employment or social history are counted but not named, because a pre-op screen doesn't need them.

| Lab | LOINC codes |
| --- | --- |
| Hemoglobin | 718-7 |
| Potassium | 2823-3, 6298-4 |
| Glucose | 2345-7, 2339-0 |
| INR | 6301-6, 34714-6 |
| PT | 5902-2 |
| Creatinine | 2160-0, 38483-4 |
| Height | 8302-2 |
| Blood pressure | 85354-9 (panel), 8480-6, 8462-4 |
| HDL | 2085-9 |
| LDL | 13457-7 |

## Requirement 3: SMART workflow and settings

The app uses the [`fhirclient`](https://github.com/smart-on-fhir/client-js) JavaScript library, version 3.0.1.

| Component | In this app |
| --- | --- |
| Launch type | Standalone. The user starts at `launch.html`, not inside an EHR. The server address is set in the code, and the sandbox provides the patient during sign-in. |
| FHIR server base URL (`iss`) | The SMART Health IT R4 sandbox. The library reads the server's SMART configuration to find its authorization and token addresses. |
| Client ID | `my_web_app`. It names the app and is public. It is not a secret, and it does not give access to data the way an access token does. |
| Scopes | See the table below. |
| Redirect URI | `index.html`, turned into its full GitHub Pages address. On a real server it must match the registered address, so authorization codes only go to the real app. |
| Starting authorization | `FHIR.oauth2.authorize()` in `launch.html` |
| Completing authorization | `FHIR.oauth2.ready()` in `index.html` |

| Scope | Why it is requested |
| --- | --- |
| `launch/patient` | Asks the server to provide a patient during sign-in |
| `openid fhirUser` | Identifies the signed-in user. Included from the starter; the app does not display it. |
| `patient/Patient.read` | Reads the selected patient's demographics |
| `patient/Observation.read` | Reads the selected patient's labs and vitals |
| `patient/AllergyIntolerance.read` | Reads the selected patient's allergies |
| `patient/MedicationRequest.read` | Reads the selected patient's medication orders |
| `patient/Condition.read` | Reads the selected patient's conditions |

A server can grant fewer scopes than an app asks for. If one were refused, only that card would show an error. The patient's identity and the other cards would still load.

**The sequence:**

1. `launch.html` calls `authorize()`, which sends the browser to the sandbox.
2. The user picks a patient and approves access.
3. The sandbox sends the browser back to `index.html` with a short-lived authorization code.
4. `ready()` trades that code for an access token. The library uses PKCE, so a stolen code can't be used alone.
5. The library sends the token with every request for patient data.

## Requirement 4: Accurate and understandable information

- **Flags use words and symbols, not color alone.** The app first uses the lab's own interpretation or reference range. If there is none, it uses the app's adult thresholds, and only when the units match.
- **Missing labs say "Not on file."** They are also listed on the review card.
- **Missing results say "Not recorded."**
- **Failed searches say "Could not load,"** which is different from a result that doesn't exist.
- **Labs older than 30 days are marked.**
- **An empty allergy card says "No allergy records found. This does not mean the patient has no allergies."** It never says "no known allergies" on its own.
- **Medication orders show their order date.** An order can stay active long after a patient stops taking it, so the app asks the nurse to confirm.

## Requirement 5: Responsible development

**Synthetic data:** all patients come from the SMART Health IT sandbox. No real patient data is used.

**Secret protection:** this is a public client with no client secret, so there are no passwords or secrets in this repository. The access token is issued at sign-in, kept in the browser's session storage, and cleared when the user clicks Sign out.

**Limitations:**

- The bleeding-risk list matches medicine names. It is a short teaching list, not a complete drug database, and it can miss medicines.
- Medication orders show what was prescribed, not what the patient is taking now.
- The app decides which conditions are medical from how they are worded, so it could leave one out. It shows how many records it left out.
- Blood pressure, height, HDL, and LDL are displayed but not flagged, even when a value is abnormal.
- The review thresholds are general adult values chosen for this app. They have not been clinically validated.
- The app is designed for nurses, but this demo uses the sandbox's patient sign-in. Real clinical use would need an EHR launch or clinician sign-in.
- The patient picker at `launch/launch.html` does not complete sign-in. Use `launch.html`.

**Planned:** checks that combine records, such as a high INR in a patient taking an anticoagulant, and an EHR launch for clinicians.

**AI assistance:** AI coding tools helped write the code and documentation.

## Requirement 6: "Kill the Clipboard" feature

Requirement 6: Not applicable. This app is for clinicians, not patients.

## Files

| File | Purpose |
| --- | --- |
| `launch.html` | Starts sign-in |
| `index.html` | Finishes sign-in, reads the data, and shows the snapshot |
| `launch/launch.html` | Patient picker, not working yet |
| `health.html` | Checks that GitHub Pages is serving the site |
| `prompts/` | Course prompt used during development |
