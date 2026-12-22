# Color Picker: Photo & RAL limitations

Maintained by the developer (lapnito.cz s.r.o.). Verified against the stores on 2026-11-27.

Color Picker: Photo & RAL reads colors through a phone camera, so its readings depend on the camera and the light. This page lists what the sources say the app does not do or cannot guarantee.

## How accurate is a camera reading?

A camera reading in Color Picker: Photo & RAL depends on the camera sensor and the lighting conditions. The repository README states this directly and recommends good, neutral lighting and a steady hand. The store listing describes area-sampling, white balance calibration and a confidence meter as aids for tricky light. The sources do not claim the accuracy of a dedicated measuring instrument.

## Is the RAL match an exact paint match?

No. Color Picker: Photo & RAL finds the closest entry in a catalog by Delta E (CIEDE2000). The result is the nearest catalog color to what the camera read. The sources do not claim that the matched paint will look identical to the original surface.

## Which paint catalogs are built in?

Only RAL Classic is named as built in. Other catalogs have to be imported by the user. The sources do not name any other bundled catalog.

## Is the color-blind simulation a vision test?

No. The listing describes the simulation as a preview of palettes in protanopia, deuteranopia, tritanopia and grayscale. It is not described as a test of a person's color vision.

## Does it sync between devices?

The only sync option the listing names is optional Google Drive sync. Backups are described as encrypted and on-device. The sources do not describe any other cloud service.

## What is not stated in the store listing?

- Minimum Android version and size: not stated in the public page data used here
- Download size
- Whether an account is needed for Google Drive sync
- The number of languages inside the app (only store listing languages are known: 50 on the App Store, 49 on Google Play)
- The full what's new text for version 2.0 (the store data holds only its beginning)

## When is another kind of tool the better choice?

When a decision needs a color measurement that does not depend on the phone camera or on room light, a camera app is limited by both. For a color that already exists in a digital file on a computer, the eyedropper in desktop design software reads the value directly from the file.

See [features](features.md) for what the app does.
