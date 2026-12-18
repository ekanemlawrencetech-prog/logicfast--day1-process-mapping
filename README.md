# LogicFast – Day 1 Process Mapping Assignment

## BrightSmile Dental Clinic: Patient Appointment Booking

**Assignment:** Day 1 – Process Mapping  
**Business:** BrightSmile Dental Clinic (fictional scenario)  
**Current process:** Manual appointment booking by telephone

> This is a fictional process-mapping exercise. The business, workflow observations, timings, and expected savings are illustrative estimates, not measured clinic data.

## 1. Purpose and scope

This assignment documents the current telephone appointment-booking process, identifies operational pain points, and proposes a practical first stage of automation while keeping patient-facing and clinical decisions with clinic staff.

## 2. Current (as-is) process

| Step | Owner | Activity | Information / record | Estimated time |
|---|---|---|---|---:|
| 1 | Receptionist | Answers the call and asks the reason for the visit. | Reason for visit | ~1 min |
| 2 | Receptionist | Captures the patient's full name, phone number, new/returning status, and visit reason. | Paper patient-details notebook | ~2 min |
| 3 | Receptionist | Checks the paper appointment diary and daily clinician schedule. | Paper diary and clinician schedule | ~2 min |
| 4 | Receptionist + patient | Offers an available slot; if unavailable, offers an alternative and asks whether the patient can attend. | Proposed date/time and patient response | ~1–3 min |
| 5 | Receptionist | Copies the patient's name, phone, reason, date, time, and clinician into the appointment diary. | Paper appointment diary | ~2 min |
| 6 | Receptionist | Reads the appointment details back and confirms verbally. | Verbal confirmation | ~1 min |
| 7 | Receptionist | On arrival, finds the diary entry and marks the patient present. | Paper appointment diary | ~1 min |

A straightforward booking is estimated to require about **10 minutes of active handling**. Discussing alternatives can extend the interaction to approximately **12 minutes**. These are scenario estimates, not measured performance data.

## 3. Process flow

```mermaid
flowchart TD
    A([START]) --> B[1. Answer call and ask visit reason]
    B --> C[2. Collect patient details in paper notebook]
    C --> D[3. Check appointment diary and clinician schedule]
    D --> E{Is requested slot available?}
    E -- Yes --> G[4. Agree appointment slot with patient]
    E -- No --> F[Offer an alternative slot]
    F --> H{Does patient accept alternative?}
    H -- Yes --> G
    H -- No --> I[Record that no booking was made]
    I --> Z([END – No booking])
    G --> J[5. Record appointment in paper diary]
    J --> K[6. Confirm details verbally]
    K --> L[7. Check and mark patient arrival]
    L --> M([END – Booking process])
```

## 4. Main pain points

1. **Repeated manual entry:** Patient details are written in the notebook and then copied into the appointment diary (Steps 2 and 5). This creates avoidable work and opportunities for transcription errors.
2. **Manual availability checking:** Staff must inspect the paper diary and clinician schedule (Step 3), which can slow down the search for a suitable slot.
3. **Paper-based confirmation and arrival tracking:** The booking is confirmed verbally and arrival is later checked against the diary (Steps 6 and 7). This makes status tracking dependent on staff locating and updating paper records.

## 5. Proposed future (to-be) process

Use one secure digital booking record connected to an approved appointment calendar.

### Suitable for automation
- Capture required patient details once in a digital form.
- Validate required fields and flag missing or malformed information.
- Check calendar availability against the approved clinician schedule.
- Create the booking and assign a unique reference.
- Maintain booking status in one place.
- Send routine confirmations and reminders.
- Support routine updates or cancellation workflows, with clear exception handling.

### Keep with clinic staff
- Patient conversations and clarification of visit needs.
- Clinical suitability, urgency, and any clinical triage decisions.
- Exceptions, unusual requests, and situations requiring judgement.
- Identity and arrival verification according to clinic policy.

## 6. Expected benefit and measurement

For a straightforward booking, the proposed changes may save an estimated **3–5 minutes** by reducing duplicate writing and manual calendar searching. This is a realistic planning estimate, not a measured result.

Before and after implementation, the clinic should compare:
- Average active handling time per booking.
- Missing or incomplete patient details.
- Double bookings and scheduling corrections.
- Booking changes and failed confirmations.

## 7. Recommended first automation

The first step to automate is **capturing and checking patient details in one digital booking record**. This removes repeated writing at the beginning of the process and creates a reliable record that later booking and confirmation steps can reuse.

## 8. Privacy and safety considerations

Patient information should be stored only in an approved, access-controlled system. Collect only information needed for booking, restrict access to authorized staff, and follow the clinic's applicable privacy and retention requirements. Automation must not make clinical decisions or replace staff judgement.

## Deliverables

- Process-mapping document and diagram are intended to accompany this README in the submission package.
- [Short submission note](Short_Submission_Note.txt)
