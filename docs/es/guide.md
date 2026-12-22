# Cómo usar Color Picker: Photo & RAL

Mantenido por el desarrollador (lapnito.cz s.r.o.). Verificado con las tiendas el 2026-11-27.

## ¿Qué necesito antes de empezar?

Necesitas un móvil con cámara y Color Picker: Photo & RAL instalado desde el App Store o Google Play (consulta [disponibilidad](availability.md)). No hace falta conexión a internet. La ficha describe la app como totalmente sin conexión. Para tomar colores con la cámara o de la galería, la app necesita acceso a la cámara y a las fotos.

## ¿Cómo saco un color con la cámara?

1. Abre la captura con cámara en Color Picker: Photo & RAL.
2. Enfoca la pared, la tela o el objeto con la cámara.
3. Congela la imagen cuando la zona que quieres esté a la vista.
4. Bloquea el color.
5. Mira el indicador de fiabilidad. Si la luz es complicada, calibra el balance de blancos y vuelve a leer.

El README del repositorio añade un consejo práctico: usa una luz buena y neutra y sujeta el móvil sin moverlo.

## ¿Cómo saco un color de una foto?

1. Elige una imagen.
2. Deja que la app extraiga los tonos dominantes, o fija puntos de muestra a mano.
3. Pellizca para hacer zoom cuando necesites un punto exacto.

## ¿Cómo obtengo el código del color?

Abre el color guardado. Color Picker: Photo & RAL lo muestra en HEX, RGB, HSL, CMYK, LAB y OKLCH.

## ¿Cómo encuentro la pintura de un color?

1. Captura el color de la pared o de una foto.
2. Compáralo con el catálogo RAL Classic integrado. La comparación usa Delta E (CIEDE2000).
3. Si tu marca de pintura usa otro catálogo, importa ese catálogo y compara con él.

## ¿Cómo compruebo si una paleta es accesible?

1. Pon los colores en una paleta y asígnales roles.
2. Ejecuta la comprobación de contraste WCAG AA/AAA.
3. Revisa la paleta en la simulación de daltonismo (protanopía, deuteranopía, tritanopía, escala de grises).
4. Lee el informe de salud de la paleta para ver duplicados, bajo contraste y riesgos para la visión del color.

## ¿Cómo exporto los colores a mi proyecto?

Elige la paleta y expórtala en el formato que lee tu herramienta: CSS, SCSS, Tailwind, Design Tokens JSON, SVG, PDF, GIMP GPL, Adobe ASE o ACO, Apple CLR o CSV.

## ¿Cómo mantengo segura mi biblioteca?

Crea una copia de seguridad cifrada en el dispositivo. Antes de restaurar, usa la vista previa de restauración. La sincronización con Google Drive es opcional.

## ¿Cómo puedo obtener un código de color sin la app?

Si el color ya está en una imagen digital en un ordenador, la herramienta cuentagotas de un programa de diseño de escritorio lee su código. El README describe Color Picker: Photo & RAL como el mismo tipo de herramienta, pero para superficies del mundo real.
