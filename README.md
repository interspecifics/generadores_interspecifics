# Generadores Interspecifics

Dos generadores de imágenes vectoriales para serigrafía e impresión directa sobre textil. Funcionan en el navegador, sin instalar nada.

**Versión en línea:** [CIMÁTICA](https://interspecifics.github.io/generadores_interspecifics/cimatica/) · [MEMBRANA](https://interspecifics.github.io/generadores_interspecifics/membrana/)

![Mosaico de 24 figuras cimáticas](imagenes/cimatica-mosaico-4x6.jpg)

## CIMÁTICA

Figuras de una placa que vibra: líneas nodales, contornos de amplitud y granos de arena. Incluye cuatro leyes:

- Chladni
- Placa circular (modos de Bessel)
- Superposición de modos
- Ondas de Faraday

| Bessel (9,6) | Chladni (3,7) | Faraday, 8 direcciones |
| :---: | :---: | :---: |
| ![Bessel (9,6)](imagenes/cimatica-bessel-9-6.jpg) | ![Chladni (3,7)](imagenes/cimatica-chladni-3-7.jpg) | ![Faraday, 8 direcciones](imagenes/cimatica-faraday-8.jpg) |

| Bessel (6,1) | Chladni (5,9) | Superposición |
| :---: | :---: | :---: |
| ![Bessel (6,1)](imagenes/cimatica-bessel-6-1.jpg) | ![Chladni (5,9)](imagenes/cimatica-chladni-5-9.jpg) | ![Superposición](imagenes/cimatica-superposicion.jpg) |

## MEMBRANA

Membranas plegadas dibujadas con líneas finas, según cuatro reglas: radial, helicoidal, ramificada y recurrente.

| Recurrente | Radial | Helicoidal | Ramificada |
| :---: | :---: | :---: | :---: |
| ![Recurrente](imagenes/membrana-recurrente.jpg) | ![Radial](imagenes/membrana-radial.jpg) | ![Helicoidal](imagenes/membrana-helicoidal.jpg) | ![Ramificada](imagenes/membrana-ramificada.jpg) |

## Uso local

Los generadores cargan tipografías, así que necesitan un servidor local:

```bash
python3 -m http.server 8000
```

Después, abre `http://localhost:8000/cimatica/` o `http://localhost:8000/membrana/`.

## Exportación

- SVG compuesto, en milímetros reales y con una capa por tinta
- Separaciones en negro con marcas de registro
- PNG a 300 ppp con fondo transparente
- ZIP de series y de diseños únicos, con sus parámetros (necesita conexión a internet)

Cada diseño se puede repetir con su semilla y sus parámetros. El pie incluye la ecuación que genera la forma, convertida en contornos.

## Componentes de terceros

- [opentype.js](https://github.com/opentypejs/opentype.js), licencia MIT
- [JSZip](https://github.com/Stuk/jszip), licencia MIT o GPLv3, cargado desde cdnjs
- [JetBrains Mono NL](https://github.com/JetBrains/JetBrainsMonoNL) y [Roboto Mono](https://github.com/googlefonts/robotomono), [SIL Open Font License 1.1](https://openfontlicense.org)

## Autoría

Interspecifics
