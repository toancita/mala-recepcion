# mala recepción. ♡

`ANALOG SIGNAL LAB` · `CH 01 / EN EL AIRE`

> Por favor, no ajuste su televisor.

**mala recepción** es una pequeña herramienta para transformar imágenes en algo que parezca haber pasado por un televisor de tubo (CRT).

Básicamente: curvatura, fósforo, estática y colores bonitos que hacen que la foto se vea medio rota xd.

## 01

- Carga de imágenes desde el navegador, también mediante drag and drop.
- Previsualización del efecto que se está aplicando.
- Curvatura de pantalla, viñeta y recorte a la curva.
- Scanlines y tres máscaras CRT: Aperture Grille, Slot y Shadow.
- Dispersión RGB radial, horizontal o por convergencia.
- Estática, parpadeo, inestabilidad horizontal y barrido animado.
- Seis canales preconfigurados, aunque también se puede ajustar cada efecto por separado.

## 02

Está hecho con el buen **HTML, CSS y JS**. Tiene tres motores de renderizado y la herramienta elige el motor según lo que admita el navegador.

| Motor | Implementación |
| :--- | :--- |
| WebGPU | Shaders WGSL. |
| WebGL 2 | Alternativa a WebGPU. |
| Canvas 2D | Procesamiento para dispositivos sin soporte para los anteriores. |

No se suben las imágenes a ningún servidor pq no hay.

## 03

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

## 04

- WebGPU depende de la compatibilidad del navegador y del dispositivo. Solo lo he probado en safari.
- Las imágenes conservan sus proporciones originales al ajustarse a la pantalla. Máx 1660 px de lado mayor.
- Aunque algunos efectos son animados, la exportación solo guarda el fotograma actual como PNG. No hay gifs de momento ni prometo nada.
---

Hecho por [toan](https://github.com/toancita).

`HECHO PARA PERDER EL TIEMPO`