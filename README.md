# mala recepción. ♡

`ANALOG SIGNAL LAB` · `CH 01 / EN EL AIRE`

> Por favor, no ajuste su televisor.

**mala recepción** es un pequeña herramienta para transformar imágenes en algo que parezca haber pasado por un televisor de tubo (CRT).

Básicamente: curvatura, fósforo, estática, colores que no terminan de coincidir y una señal que nunca está del todo quieta.

## 01 / características

- Procesamiento de imágenes y previsualización en tiempo real.
- Carga de archivos mediante selección o *drag and drop*.
- Curvatura de pantalla, viñeta y recorte a la curva.
- Líneas de barrido (*scanlines*) y tres tipos de máscaras CRT: Aperture Grille, Slot y Shadow.
- Dispersión RGB radial, horizontal o por convergencia.
- Estática, parpadeo, inestabilidad horizontal y barrido animado.
- Seis canales preconfigurados y controles manuales independientes.

## 02 / detrás de la señal

La aplicación está construida con **HTML5, CSS y JavaScript** ^_^. Los efectos se calculan mediante tres motores de renderizado, seleccionados automáticamente según la compatibilidad del dispositivo:

| Motor | Implementación |
| :--- | :--- |
| WebGPU | Renderizado acelerado por GPU mediante shaders WGSL. |
| WebGL 2 | Alternativa gráfica mediante shaders GLSL. |
| Canvas 2D | Procesamiento por CPU como modo de compatibilidad. |

El procesamiento ocurre íntegramente en el navegador.

## 03 / ejecutar localmente

Basta con clonar el repositorio:

```bash
git clone https://github.com/toancita/mala-recepcion.git
cd mala-recepcion
```

Abre el archivo HTML en tu navegador. También puedes servirlo desde `localhost` (si tienes Python 3 instalado):

```bash
python3 -m http.server 8000
```

Visita [http://localhost:8000](http://localhost:8000) y abre el archivo HTML si aparece un listado de archivos.

## 04 / notas de compatibilidad

- WebGPU depende de la compatibilidad del navegador y del dispositivo. Se recomienda utilizar HTTPS o `localhost`.
- Las imágenes importadas se ajustan proporcionalmente a un máximo de 1600 px en su lado mayor.
- El modo Canvas 2D utiliza una resolución interna máxima de 640 px en su lado mayor, por lo que puede perder nitidez y presentar una animación más lenta.
- La exportación guarda un fotograma estático en formato PNG.
- Algunos efectos producen parpadeos; la animación se puede pausar en cualquier momento.

---

Hecho por [toan](https://github.com/toancita).

`HECHO PARA PERDER EL TIEMPO`
