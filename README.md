# AveFold Profile Card

Sricharan’s responsive profile card lets visitors save a contact, download a résumé, and explore GitHub and LinkedIn profiles. The page runs from a single [index.html](index.html) file with embedded CSS, JavaScript, photo, résumé, and QR code.

## Run locally

Download the repository using **Code → Download ZIP**, extract it, and open `index.html` in a browser. No build step, server, or package installation is required.

Alternatively, clone the repository and open `index.html` in the project folder.

```sh
git clone https://github.com/Sricharan256/AveFold-Profile-Card.git
cd AveFold-Profile-Card
```

## Features

- **Save Contact** generates a vCard 3.0 file in the browser. Open the downloaded `.vcf` file in a contacts app to import it.
- **Contact QR code** lets another device scan the embedded contact details offline.
- **Call and Email** open the device’s configured phone and email apps.
- **Copy and Share** use the browser’s clipboard and sharing features. If native sharing is unavailable, the page offers a copy option. If clipboard access fails, it selects the text for manual copying.
- **Download profile** saves a plain-text summary. **Download Resume** saves the embedded PDF.
- **Light and dark modes** follow the device preference on first use and remember the visitor’s choice when browser storage is available.

## Customize the card

Edit the `person` object in `index.html` to update the name, role, skills, phone, email, and social links. The script uses these values to populate the card and generate downloads. Update the page title, photo description, About Me text, and skill icons separately.

The photo, résumé, and QR code are embedded as data URLs. **Regenerate the QR code when contact details change.** Editing the `person` object alone leaves the old QR code in place. The phone display assumes a two-digit country code.

All embedded files and contact details are public. Replace them before publishing a personalized copy.

## Testing

Desktop Edge checks covered simulated viewport widths from 320 to 1440 pixels, theme switching, control spacing, and download generation. The updated international phone number was also checked in the call links and generated vCard.

For a physical-device check, open the page on a phone in portrait and landscape, try the share sheet, scan the QR code from a second screen, and compare the imported contact with the downloaded vCard. These device-specific checks remain unverified.
