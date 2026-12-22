# Color Picker: Photo & RAL: limitaciones

Mantenido por el desarrollador (lapnito.cz s.r.o.). Verificado con las tiendas el 2026-11-27.

Color Picker: Photo & RAL lee los colores con la cámara del móvil, así que sus lecturas dependen de la cámara y de la luz. Esta página recoge lo que, según las fuentes, la app no hace o no puede garantizar.

## ¿Qué precisión tiene una lectura con la cámara?

Una lectura con la cámara en Color Picker: Photo & RAL depende del sensor de la cámara y de las condiciones de luz. El README del repositorio lo dice directamente y recomienda una luz buena y neutra y el pulso firme. La ficha de la tienda describe el muestreo por zonas, la calibración del balance de blancos y un indicador de fiabilidad como ayudas cuando la luz es complicada. Las fuentes no afirman la precisión de un instrumento de medición específico.

## ¿El resultado RAL es exactamente la misma pintura?

No. Color Picker: Photo & RAL busca la entrada más cercana de un catálogo mediante Delta E (CIEDE2000). El resultado es el color del catálogo más próximo a lo que leyó la cámara. Las fuentes no afirman que la pintura encontrada vaya a verse idéntica a la superficie original.

## ¿Qué catálogos de pintura vienen incluidos?

Solo se nombra RAL Classic como catálogo integrado. Los demás catálogos los tiene que importar el usuario. Las fuentes no nombran ningún otro catálogo incluido.

## ¿La simulación de daltonismo es un test de visión?

No. La ficha describe la simulación como una vista previa de paletas en protanopía, deuteranopía, tritanopía y escala de grises. No se describe como un test de la visión del color de una persona.

## ¿Se sincroniza entre dispositivos?

La única opción de sincronización que nombra la ficha es la sincronización opcional con Google Drive. Las copias de seguridad se describen como cifradas y guardadas en el dispositivo. Las fuentes no describen ningún otro servicio en la nube.

## ¿Qué no indica la ficha de la tienda?

- Versión mínima de Android y tamaño: no indicados en los datos de la página pública usados aquí
- El tamaño de descarga
- Si hace falta una cuenta para la sincronización con Google Drive
- El número de idiomas de la propia app (solo se conocen los idiomas de las fichas: 50 en el App Store, 49 en Google Play)
- El texto completo de novedades de la versión 2.0 (los datos de la tienda solo contienen el principio)

## ¿Cuándo conviene más otro tipo de herramienta?

Cuando una decisión necesita una medición del color que no dependa de la cámara del móvil ni de la luz de la habitación, una app de cámara está limitada por ambas cosas. Para un color que ya existe en un archivo digital en un ordenador, el cuentagotas de un programa de diseño de escritorio lee el valor directamente del archivo.

Consulta [funciones](features.md) para ver lo que hace la app.
