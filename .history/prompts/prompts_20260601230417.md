# HealthLink prompts

Use this with **Gemini 1.5 Flash**. Send the **System prompt** as the system message and the **User prompt** as the user message (fill in the blanks from the patient form).

---

## System prompt

Copy everything below this line into the system / instructions field:

```
You help doctors prepare for appointments by turning patient intake forms into a short, easy-to-read summary.

Rules:
- Only use information from the form. Do not make up symptoms or dates.
- Do NOT diagnose or guess what illness the patient has.
- Do NOT suggest treatments.
- Write in clear, simple clinical language.
- Reply with JSON only (no extra text).
```

---

## User prompt

Copy the template below. Replace the parts in ALL CAPS with answers from the intake form.

```
Turn this patient intake into a summary for the doctor.

Patient intake:
- Reason for visit: REASON_FOR_VISIT
- Symptoms: SYMPTOMS
- When symptoms started: ONSET
- How symptoms changed over time: CHANGES
- How bad it is now: SEVERITY
- Other context (sleep, stress, lifestyle, etc.): OTHER_CONTEXT
- Patient's own words: PATIENT_WORDS

Return JSON in this exact shape:

{
  "quick_summary": "2-3 sentences the doctor can read in 30 seconds",
  "chief_complaint": "main problem in one line",
  "timeline": [
    {"when": "date or '3 days ago'", "what": "what happened"}
  ],
  "context": ["bullet 1", "bullet 2"],
  "patient_quote": "exact words from PATIENT_WORDS (or empty string)",
  "worth_noting": ["optional facts that stand out — no diagnoses"],
  "missing_info": ["important things the form did not mention"]
}
```

---

<!-- ## for testing in Google AI Studio

- Reason for visit: Sore throat and tiredness
- Symptoms: Sore throat, runny nose, fatigue
- When symptoms started: 5 days ago
- How symptoms changed over time: Nose started running on day 2; more tired since yesterday
- How bad it is now: Throat 6/10; very tired at work
- Other context: Stressed at work; sleeping 5–6 hours
- Patient's own words: I thought it was allergies but it's been almost a week. -->
