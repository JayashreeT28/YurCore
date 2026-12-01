# Testing checklist

Manual browser checks for the bug fixes made on 24 Nov 2026.
Test project: Supabase `uyehbeuajztztvnmbyvt` (test data only).

## Still to check

Fixed after the last browser round (code-checked and unit-tested, not yet tried in the browser):
- [ ] Booking confirms quickly; the email and notifications are sent after the response (`after()` in `booking.service.ts`).
- [ ] Sign-out only clears the screen after the server confirms; on failure it shows "Couldn't sign you out" and stays signed in.
- [ ] Doctor profile hides "Experience" when it's 0 / left blank.

## Open items (not done yet)

- [ ] Payment step (owner handling this).
- [ ] Replace browser `confirm()` pop-ups elsewhere: admin assistants & practitioners pages, community page, learning publish dialog, quiz.
- [ ] "Link ABHA" page is a demo (links after a timer); real ABDM integration needed.
- [ ] `pro/prescribe` and `pro/walk-in` use hardcoded sample patients.
- [ ] Put the project in git (`git init` + first commit).
- [ ] Clean up test data when done:
  - Accounts: Test Doctor, Test Doctor Two (unverified), Test Assistant (approved), Test Assistant Two (pending), Test Patient
  - Bookings: 25 Nov 10:15 AM and 25 Nov 10:40 AM with Test Doctor

## Already checked in the browser

- [x] Assistant dashboard shows the doctor's appointments
- [x] No false "HPR Verified" badges (doctor page, booking page, dashboard, profile); admin-approved shows "Verified"
- [x] No fake "ABHA Linked · ABDM ✓" / "…@abha"; real `abhaLinked: false`
- [x] My Appointments shows real qualification (BAMS), no "MD (Ayur)"
- [x] Phone shown once as "+91 9000000101" (profile, sidebar, booking form, assistants page)
- [x] Profile shows specialty, qualifications, languages, fee (doctor) and address (patient)
- [x] "Edit Profile Details" once the profile is complete
- [x] Login refuses an unknown email without sending a code
- [x] Sign-out popup wording
- [x] Booked slot shown in time order
- [x] Assistants page fits the screen; Approve/Suspend use the app's own popup
- [x] Profile-completion data is no longer re-fetched on every page change
- [x] Admin Practitioners list shows "Independent · Test Ayur Clinic", "Bengaluru Urban"; admin header shows "Super Admin" (not "Unknown")
- [x] Unverified doctor sees "Hours saved. Patients will see you once an admin approves your profile" and an amber "Awaiting admin approval" card (not "You're live!")
- [x] Unverified doctor is hidden from patient search
- [x] Assistant name search finds unverified doctors too
- [x] Pending assistant sees only Dashboard, no blocked inbox requests
- [x] Doctor gets "Assistant Access Request"; "View details" opens the Assistants page with the request
- [x] New booking notification says "booked an in-clinic visit"
- [x] Login page already has "Resend OTP" (appears when the 5-minute timer runs out)
- [x] Enter submits the sign-up email; Escape closes dropdowns; city search accepts typing; Full Name box fits
