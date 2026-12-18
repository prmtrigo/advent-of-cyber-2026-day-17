# Day 17 — Digital Forensics: File Repair, EXIF Metadata & Steganography

## 📌 Overview & Scenario
Inside the darkened Wareville power grid facility, McSkidy recovered a damaged, extensionless file named `grid_dump` left behind by **The GET Bandits**. The objective of this challenge is to identify and repair the corrupted file using magic bytes and a hex editor, extract EXIF/GPS metadata to establish when and where the bandits operated, and inspect embedded strings and appended archives to recover the hidden intel needed to restore power.

## 🛠️ Tools & Concepts Used
* **Tools & Commands:** `file`, `xxd`, `hexedit`, `exiftool` (including `-c "%.6f"`), `strings`, `binwalk`, `unzip -P`
* **Concepts:** File Signatures / Magic Bytes, Hexadecimal File Repair, EXIF & GPS Geolocation Metadata, Steganography / Appended Archives (ZIP), Password-Protected Extraction

---

## 🔍 Investigation & Walkthrough

### Step 1: Identifying & Repairing Magic Bytes (`grid_dump`)
Navigated to `~/Desktop` and examined `grid_dump` before opening it:
```bash
cd ~/Desktop
ls
file grid_dump
xxd grid_dump | head -2
```
* `file` reported `data` because the header signature had been wiped.
* Matching the readable marker against common file signatures confirmed the evidence was a **JPEG** image (`FF D8 FF`).
* Restored the magic bytes in `hexedit` (`Ctrl + X`, then `Y` to save), verified the repaired image, and noted the operation name visible in the picture: `OPERATION-BLACKOUT`.

### Step 2: Extracting EXIF Timestamp & Geolocation
Queried the repaired JPEG metadata to determine the capture timestamp and decimal GPS coordinates:
```bash
exiftool grid_dump
exiftool -c "%.6f" -GPSPosition grid_dump
```
* Recorded `Date/Time Original` as `2026:12:15 03:47:22`.
* Converted the decimal coordinates (applying a minus sign for West/South as required by map services) and resolved the location to **London**.

### Step 3: Hunting Hidden Strings & Extracting the Embedded Archive
Scanned the file for embedded text and buried archive signatures:
```bash
strings grid_dump
binwalk grid_dump
```
* Found a password hint (`bl4ck0ut`) in the readable strings and confirmed a **ZIP** archive appended inside the image via `binwalk`.
* Extracted the hidden archive with `unzip -P bl4ck0ut grid_dump` to read the recovered note, identifying the control server IP (`10.10.13.37`) and the requirement to disable `grid lockout` to restore power.

---

## ✅ Challenge Answers

| Question | Answer |
| :--- | :--- |
| When you first run the `file` command on the evidence (before repairing it), what does the system report the file type as? | `data` |
| What type of file is the evidence? | `JPEG` |
| What is the full magic byte signature (in hex) you restored to revive the evidence file? | `FF D8 FF` |
| What did the bandits name this operation? | `OPERATION-BLACKOUT` |
| What is the original date and time the `grid_dump` photo was taken? (Format: `YYYY:MM:DD HH:MM:SS`) | `2026:12:15 03:47:22` |
| Paste the GPS coordinates into a mapping service. Which city do they point to? | `London` |
| What password did you find hidden inside the file? | `bl4ck0ut` |
| According to the `binwalk` output, what type of file is hidden inside the image? | `ZIP` |
| According to the recovered note, what is the IP address of the GET Bandits' control server? | `10.10.13.37` |
| According to the note, what must be disabled to restore the power? | `grid lockout` |

---

## 🛡️ Mitigation & Defensive Takeaways
* **Sanitize Metadata & Check File Integrity:** Strip EXIF/GPS tags before sharing images externally, and validate file headers/signatures server-side rather than trusting extensions or filenames.
* **Inspect Attachments & Artifacts in Sandboxes:** Run `file`, `strings`, `exiftool`, and `binwalk` in isolated analysis environments to catch appended archives or hidden payloads inside media files.
* **Block C2 Infrastructure & Harden ICS Controls:** Monitor and restrict outbound traffic to suspicious C2 endpoints (such as `10.10.13.37`) and protect critical lockout/recovery procedures with strong authentication and change controls.