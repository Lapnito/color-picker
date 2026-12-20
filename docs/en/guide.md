# How to use Color Picker: Photo & RAL

Maintained by the developer (lapnito.cz s.r.o.). Verified against the stores on 2026-11-27.

## What do I need before I start?

You need a phone with a camera and Color Picker: Photo & RAL installed from the App Store or Google Play (see [availability](availability.md)). No internet connection is needed. The listing describes the app as fully offline. For picking from the camera or from the gallery, the app needs camera and photo access.

## How do I read a color with the camera?

1. Open the camera capture in Color Picker: Photo & RAL.
2. Point the camera at the wall, fabric or object.
3. Freeze the frame when the area you want is in view.
4. Lock the color.
5. Check the confidence meter. If the light is tricky, calibrate white balance and read again.

The repository README adds one practical note: use good, neutral lighting and hold the phone steady.

## How do I pick a color from a photo?

1. Choose an image.
2. Let the app extract the dominant shades, or pin sample points by hand.
3. Pinch to zoom when you need an exact spot.

## How do I get the color code?

Open the saved color. Color Picker: Photo & RAL shows it in HEX, RGB, HSL, CMYK, LAB and OKLCH.

## How do I match a paint color?

1. Capture the color from the wall or from a photo.
2. Compare it with the built-in RAL Classic catalog. The comparison uses Delta E (CIEDE2000).
3. If your paint brand uses another catalog, import that catalog and compare against it.

## How do I check a palette for accessibility?

1. Put the colors into a palette and give them roles.
2. Run the WCAG AA/AAA contrast check.
3. Preview the palette in the color-blind simulation (protanopia, deuteranopia, tritanopia, grayscale).
4. Read the palette health report for duplicates, low contrast and color-vision risks.

## How do I export colors to my project?

Choose the palette and export it in the format your tool reads: CSS, SCSS, Tailwind, Design Tokens JSON, SVG, PDF, GIMP GPL, Adobe ASE or ACO, Apple CLR or CSV.

## How do I keep my library safe?

Create an encrypted on-device backup. Before restoring, use the restore preview. Google Drive sync is optional.

## How can I get a color code without the app?

If the color is already in a digital image on a computer, the eyedropper tool in desktop design software reads its code. The README describes Color Picker: Photo & RAL as the same kind of tool for real-world surfaces.
