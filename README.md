# MediTrack

Private, local-first prescription and medicine management.

- **Web app** — `app.html` (open it in a browser, or use the Pages site)
- **Preview** — `preview.html` (sample data, no sign-up)
- **Android** — `meditrack.apk` on the [latest release](https://github.com/dennysonkusale-png/meditrack/releases/latest); on-device ML Kit text recognition

Record-keeping and reminders only. Not a diagnostic or prescribing tool.

## What is protected, and what is not

MediTrack keeps your records on your device. There is no server, no account
service and no analytics, and nothing is uploaded unless you switch on an online
reader or a provider sign-in.

**Protected**

- The app asks for a password before it shows your records. The password is
  checked against a PBKDF2-SHA256 hash (150,000 iterations, per-account salt);
  the password itself is never stored.
- Backups can be encrypted with AES-GCM, with the key derived from your password
  by PBKDF2 (200,000 iterations). A wrong password simply fails to decrypt.
- Reader API keys stay in this browser. They are left out of every exported
  backup, and restoring a backup does not overwrite the keys on the device.

**Not protected**

- **Your records are not encrypted at rest.** Medicines, doses, prescriptions and
  documents sit in IndexedDB (with a localStorage fallback) in readable form.
  Anyone who can open your browser profile, copy its files, or use developer
  tools on this device can read them. The password gates the interface; it does
  not encrypt the stored data.
- **The app lock is a convenience lock, not device security.** It does not
  replace a screen lock, full-disk encryption or a separate profile.
- **Clearing browser data deletes everything.** Keep an encrypted backup
  somewhere else if the records matter to you.
- **An online reader uploads the photo.** With the Gemini or OCR.space reader
  selected, the photo of the pack goes to that provider to be read. The built-in
  and on-device readers do not send it anywhere.
- **Google and Zoho sign-in are for convenience.** The returned identity token is
  validated (signature against the provider's published keys, issuer, audience,
  expiry), but the account itself is still local to this browser.

Designed & built by **Denny Sonkusale** — questions or feedback: dennysonkusale@gmail.com
