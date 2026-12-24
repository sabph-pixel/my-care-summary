# Going Home: My Medications (SMART on FHIR patient app)

A patient-facing SMART on FHIR app that helps people who have just left the hospital understand which medicines their health record lists as active, and which have been stopped, finished, or paused.

Built for the HL7 Break the Code Fall 2026 credential, starting from the course's [Smart-App starter](https://github.com/samoanGuy7/Smart-App).

- **App (start here):** https://sabph-pixel.github.io/my-care-summary/launch.html
- **Repository:** https://github.com/sabph-pixel/my-care-summary

All data comes from the SMART Health IT sandbox and is synthetic. No real patient information is used.

---

## Launch instructions

1. Open **https://sabph-pixel.github.io/my-care-summary/launch.html**. The page says "Starting patient sign-in…" and sends you to the SMART Health IT R4 sandbox.
2. **Sandbox and launch mode:** SMART Health IT R4 sandbox, **patient standalone launch**. Nothing needs to be configured; the launch page sets the sandbox address and settings for you.
3. On the sandbox's **Patient Login** page, choose a patient from the **Patient** drop-down. To match the demo video, choose **Mr. Bret Abdul Hayes**.
4. Leave the **Password** box as it is (the sandbox accepts any password) and click **Login**.
5. On the **Authorize App Launch** page, review the requested permissions and click **Approve**.
6. The sandbox sends you back to the app.

**A successful launch shows** a page titled **My summary** with the patient's name and birth date at the top and a section called **Going home: my medications**, with two lists: **Active medicines** and **Discontinued or paused medicines**. For Bret Abdul Hayes, the discontinued list includes ticagrelor 90 MG Oral Tablet, marked Finished.

To start again, click **Sign out** at the bottom of the page, then open the launch link again.

---

## Requirement 1: Working app and clear purpose

**Who it's for:** patients who have recently been discharged from hospital.

**Problem:** after a hospital stay, a patient's record often holds many medication orders: medicines they still take, short courses that are finished, one-time hospital medicines, and repeat orders of the same medicine. The starter app listed every order in one list, so a patient could not tell which medicines are current. Some orders also appeared only as "Medication" with no name.

**What the user can do:** see one clear list of medicines their record lists as **active**, and a separate list of medicines that are **stopped, finished, cancelled, or on hold**, each showing its status, instructions (when recorded), and order date.

**What I added or changed beyond the starter app:**

- A new **"Going home: my medications"** section that sorts medication orders by their FHIR `status` into **Active medicines** and **Discontinued or paused medicines**.
- **Duplicate removal:** each medicine appears once, using its most recent order (`authoredOn`).
- **Linked medication names:** orders that point to a separate Medication record now show the medicine's real name instead of "Medication".
- **Clear handling of missing information** (see Requirement 4), including corrected allergy wording.
- A warning when a section **fails to load** or when the server has **more records than were loaded**, instead of silently showing "None recorded".
- Readable dates (for example, "Jul 16, 1963" instead of "1963-07-16").

The added code in `index.html` is marked with the comments `My added feature` and `End of added feature`.

---

## Requirement 2: FHIR data retrieval and use

**Sandbox:** SMART Health IT R4 sandbox (`https://launch.smarthealthit.org/v/r4/...`). The exact FHIR base URL is built in `launch.html`.

**Resources and requests.** After sign-in, the app knows the patient's id (`client.patient.id`) and sends these requests with the access token:

| Resource | Request | How the app uses it |
| --- | --- | --- |
| Patient | `GET Patient/{id}` | Name, gender, birth date, and age at the top of the page |
| MedicationRequest | `GET MedicationRequest?patient={id}&_count=200&_include=MedicationRequest:medication` | The main feature: sorted by `status`, de-duplicated, shown as Active or Discontinued/paused |
| Medication | Returned by the `_include` above | Supplies the name when an order uses `medicationReference` instead of naming the medicine directly |
| AllergyIntolerance | `GET AllergyIntolerance?patient={id}` | Allergies list |
| Condition | `GET Condition?patient={id}` | Problems list |
| Immunization | `GET Immunization?patient={id}` | Immunizations list |
| Observation | `GET Observation?patient={id}` | Results list |

**How the resources relate:**

- Every MedicationRequest has `subject` → `Patient/{id}`, which is why searching with `?patient={id}` returns only this patient's orders.
- A MedicationRequest names its medicine in one of two ways: directly in `medicationCodeableConcept`, or by pointing to a separate **Medication** record in `medicationReference`. The `_include` parameter asks the server to send those Medication records in the same response, and the app follows the reference to find the name.
- Each search returns a **Bundle** (a list of results). The app takes each `entry.resource`, keeps the MedicationRequests, and stores any included Medication records by id.

**Where the code is:** `loadSummary()` and `search()` request the data; `showMedications()`, `latestPerName()`, `medicationName()`, and `medicationDetail()` process it for display.

---

## Requirement 3: SMART workflow and settings

**Library:** [fhirclient.js](https://github.com/smart-on-fhir/client-js) version 3.0.1 (the SMART JavaScript client), loaded in both `launch.html` and `index.html`.

| Setting | Value in this app | Explanation |
| --- | --- | --- |
| **Launch type** | Patient **standalone** launch | The app is opened on its own (not from inside an EHR). The patient opens `launch.html`, which starts sign-in. The server address comes from the `iss` set in `launch.html`, and the **patient context** comes from the sandbox: the patient chosen during sign-in is returned with the token, and the app reads it as `client.patient.id`. |
| **FHIR server base URL (`iss`)** | `https://launch.smarthealthit.org/v/r4/sim/<settings>/fhir` (built in `launch.html`) | The FHIR server the app talks to. fhirclient discovers the authorization and token endpoints by reading the server's SMART configuration at `{iss}/.well-known/smart-configuration`. |
| **Client ID** | `my_web_app` | Public identifier for this app. It is **not** a secret: it is visible in the code. A **client secret** would be a password for a confidential app (this public browser app has none). An **access token** is the temporary pass issued after the user approves, used on each FHIR request. |
| **Scopes** | `launch/patient openid fhirUser patient/Patient.read patient/AllergyIntolerance.read patient/Condition.read patient/MedicationRequest.read patient/Immunization.read patient/Observation.read` | `launch/patient`: ask the sandbox to pick the patient during sign-in. `openid fhirUser`: identify who signed in. `patient/X.read`: read only that resource type, only for the patient in context. The app only reads; it never creates, changes, or deletes data. The server may grant fewer scopes than requested; the granted scopes come back in the token response. |
| **Redirect URI** | `index.html`, which fhirclient turns into `https://sabph-pixel.github.io/my-care-summary/index.html` | Where the browser returns after the user approves. It must match the app's registered configuration so the authorization server only sends the code to the real app. |
| **Starting authorization** | `FHIR.oauth2.authorize()` in `launch.html` | Reads the SMART configuration, then sends the browser to the sandbox's authorization endpoint with the client ID, scopes, redirect URI, and a PKCE code challenge. |
| **Completing authorization** | `FHIR.oauth2.ready()` in `index.html` | Runs when the browser returns with a one-time **authorization code**. It sends the code (and the PKCE code verifier) to the token endpoint and receives an **access token** and the patient id. It returns a `client` that adds the token to every FHIR request. |

**The full flow:**

1. The patient opens `launch.html`. `authorize()` looks up the sandbox's SMART configuration and **redirects** the browser to the authorization endpoint.
2. The patient chooses a patient record, signs in, and **approves** the requested scopes.
3. The sandbox **redirects** back to the redirect URI (`index.html`) with a one-time **authorization code**.
4. `ready()` exchanges the code at the token endpoint for an **access token**. PKCE proves this is the same app that started the sign-in.
5. The app uses the token to make **FHIR requests** for the patient in context (`client.patient.id`), as listed in Requirement 2.

---

## Requirement 4: Accurate and understandable information

The app never turns missing information into a reassuring answer.

| Situation | What the patient sees |
| --- | --- |
| No allergy records returned | "No allergy records were found. This does not confirm that you have no allergies." |
| No active medication orders | "Your record does not list any medicines as active. This does not confirm that you take no medicines." |
| Medicine name missing (even after following the Medication link) | "N medicines have no name in your record. Ask your pharmacist or care team what they are." |
| Instructions missing | "Instructions not recorded. Check your prescription label." |
| Order date missing | "Order date not recorded" |
| A request fails | "Could not load this section. Sign out and sign in again to retry." |
| The server has more records than were loaded | "Your record has more entries than are shown here." |
| Order marked `entered-in-error` | Left out, because it was recorded by mistake |

**Limitations communicated on screen:** a note at the top of the medications section says the list comes from the health record, may not include every medicine, and that the patient should check with their pharmacist or care team before changing any medicine. Under "Active medicines", the app explains that these are orders **listed as active**, and asks the patient to confirm with their care team which ones to keep taking.

This matters because records are not always cleaned up. In the sandbox data, Alteplase (a one-time hospital medicine) is still marked active. The app shows what the record says and does not make clinical guesses.

---

## Requirement 5: Responsible development

- **Synthetic data:** the app only connects to the SMART Health IT sandbox, which contains synthetic (fake) patients. No real patient data is used in the app, repository, or recording.
- **Secret protection:** this is a public browser app, so it has **no client secret** and no passwords in the code. The client ID is public by design. The access token is issued at sign-in and held by fhirclient in the browser's session storage; it is never written to the repository or displayed. **Sign out** clears session storage. Tokens are not shown in the demo recording.
- **Read-only:** the app only requests `.read` scopes and never changes patient data.
- **AI assistance:** AI (Claude) was used to help write code and documentation. I reviewed and tested all changes in the sandbox and can explain how they work.
- **Limitations:**
  - "Active" reflects the order status in the record, **not** a prescriber's discharge instructions. The app cannot tell which medicines a patient should continue.
  - It loads up to 200 medication orders and 20 records for other sections, and does not page through more (it shows a warning when more exist).
  - Dose instructions are often missing in the sandbox data.
  - Only the medications section was redesigned. Problems, immunizations, and results still show the starter app's lists, without dates or de-duplication.
  - Tested with the SMART Health IT sandbox only.

---

## Requirement 6: "Kill the Clipboard" feature

**Not applicable.** My added feature is the medications view. The starter app's **Create health link** button (International Patient Summary and SMART Health Link) is still present, unchanged from the starter, and is not part of my submission.

---

## Files

| File | Purpose |
| --- | --- |
| `launch.html` | Start page. Calls `FHIR.oauth2.authorize()` to begin the SMART standalone launch. |
| `index.html` | Redirect target and main app. Calls `FHIR.oauth2.ready()`, requests the FHIR data, and shows the summary and the medications view. |
| `health.html` | Simple check that GitHub Pages is serving the site. |
| `.nojekyll` | Tells GitHub Pages to serve the files as-is. |

## Credits

Starter code: [samoanGuy7/Smart-App](https://github.com/samoanGuy7/Smart-App), HL7 Break the Code. SMART client: [fhirclient.js](https://github.com/smart-on-fhir/client-js). Sandbox: [SMART Health IT](https://launch.smarthealthit.org/).
