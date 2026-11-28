# TryHackMe: OhSINT

| Field | Details |
|---|---|
| **Platform** | [TryHackMe](https://tryhackme.com/room/ohsint) |
| **Author** | obskurus ([tryhackme.com/p/obskurus](https://tryhackme.com/p/obskurus)) |
| **Difficulty** | Easy |
| **Category** | Open-Source Intelligence (OSINT) |
| **Tools** | `exiftool`, Search Engines, `wigle.net`, GitHub, Browser DevTools (`View Source`) |

---

## Table of Contents
1. [Scenario & Objective](#1-scenario--objective)
2. [Step 1: Image Metadata Analysis (`exiftool`)](#2-step-1-image-metadata-analysis-exiftool)
3. [Step 2: Social Media & Avatar Discovery](#3-step-2-social-media--avatar-discovery)
4. [Step 3: Wireless BSSID Geolocation (`wigle.net`)](#4-step-3-wireless-bssid-geolocation-wiglenet)
5. [Step 4: Pivoting Across GitHub & WordPress](#5-step-4-pivoting-across-github--wordpress)
6. [Step 5: Recovering Hidden Data in HTML Source](#6-step-5-recovering-hidden-data-in-html-source)
7. [Summary of Findings & OPSEC Takeaways](#7-summary-of-findings--opsec-takeaways)

---

## 1. Scenario & Objective

Given only a single image file (`WindowsXP.jpg`), reconstruct the target's online footprint—avatar, city, Wi-Fi SSID, personal email, travel destination, and leaked password—using strictly passive Open-Source Intelligence (OSINT).

---

## 2. Step 1: Image Metadata Analysis (`exiftool`)

Download the provided `WindowsXP.jpg` file and inspect its embedded EXIF metadata:

```bash
exiftool WindowsXP.jpg
```

Relevant metadata returned:

```text
File Name                       : WindowsXP.jpg
MIME Type                       : image/jpeg
XMP Toolkit                     : Image::ExifTool 11.27
Copyright                       : OWoodflint
```

The `Copyright` field leaks a unique username/handle: **`OWoodflint`**.

---

## 3. Step 2: Social Media & Avatar Discovery

Search for `"OWoodflint"` across search engines to enumerate linked public accounts. Results surface three primary leads:
1. A **Twitter/X** profile (`@OWoodflint`)
2. A **GitHub** account (`OWoodflint`)
3. A personal **WordPress** blog

Inspecting the Twitter/X profile picture answers the first challenge question:
- **Avatar:** `cat`

---

## 4. Step 3: Wireless BSSID Geolocation (`wigle.net`)

On the `@OWoodflint` Twitter/X timeline, a post mentions a wireless router **BSSID**:

```text
B4:5D:50:AA:86:41
```

Querying this hardware MAC address on **WiGLE.net** (*View → Search → Advanced Search → BSSID*):
1. WiGLE maps the access point to **London** (matching the target's city).
2. Inspecting the mapped wireless node reveals the network's broadcast name:
   - **SSID:** `UnileverWiFi`

---

## 5. Step 4: Pivoting Across GitHub & WordPress

### GitHub (`github.com/OWoodflint`)
Opening the `people_finder` repository README confirms both the target's location and contact email:
- **City:** `London`
- **Email:** `OWoodflint@gmail.com`
- **Site where email was found:** `GitHub`

### WordPress Blog
Checking the target's WordPress blog post reveals their recent holiday update:
- **Holiday location:** `New York`

---

## 6. Step 5: Recovering Hidden Data in HTML Source

While browsing the WordPress blog, check the raw page source (`Ctrl+U` or `curl -s <BLOG_URL>`) for hidden comments or CSS-obscured text.

Inside the post body, a paragraph uses white text styling (`color: #ffffff`) against a white background, making it invisible visually unless highlighted or read in HTML:

```html
<p style="color:#ffffff;">pennYDr0pper.!</p>
```

- **Password:** `pennYDr0pper.!`

---

## 7. Summary of Findings & OPSEC Takeaways

| Question | Finding | Primary Source |
|---|---|---|
| Avatar | `cat` | Twitter/X profile (`@OWoodflint`) |
| City | `London` | GitHub `people_finder` README + WiGLE |
| WAP SSID | `UnileverWiFi` | WiGLE BSSID lookup (`B4:5D:50:AA:86:41`) |
| Email | `OWoodflint@gmail.com` | GitHub repository README |
| Holiday Destination | `New York` | WordPress blog post |
| Password | `pennYDr0pper.!` | WordPress HTML source (`#ffffff` hidden text) |

### OPSEC Lessons
* **Strip EXIF Before Publishing:** Use `exiftool -all= image.jpg` to remove author tags, software versions, and GPS coordinates before uploading media online.
* **Never Share BSSIDs / Network Identifiers:** Posting router MAC addresses or internal SSIDs allows anyone to geolocate physical workspaces or homes via public wardriving databases.
* **Avoid Username Reuse & Hidden HTML Secrets:** Reusing a unique handle (`OWoodflint`) across personal blogs, GitHub, and social media allows trivial cross-platform correlation, and hiding text with CSS (`#ffffff`) provides zero confidentiality.
