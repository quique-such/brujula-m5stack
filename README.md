# Brújula digital con M5Stack

[![Tecnologías](https://skillicons.dev/icons?i=arduino,cpp)](https://skillicons.dev)

Brújula digital para la tarjeta M5Stack-Fire, programada en C++ con Arduino IDE sobre el magnetómetro BMM150.

![Brújula digital con M5Stack](docs/preview.jpg)

## Qué hace

- Menú de calibración avanzada, con los ajustes guardados en la memoria del dispositivo.
- Filtrado digital de las medidas, configurable con los botones.
- Interfaz de aguja fija y fondo móvil, con refresco continuo sin parpadeos.

## Cómo funciona

- **Calibración:** durante el tiempo elegido en el menú (de 5 a 60 segundos), la brújula guarda el mínimo y el máximo del campo magnético en cada eje y calcula con ellos la compensación. La guarda en la memoria no volátil, así que no hay que repetirla al reiniciar.
- **Filtrado:** cada eje pasa por un buffer circular y la dirección sale de la media de las últimas muestras. Cuántas se promedian (de 1 a 100, 10 por defecto) se cambia con los botones B y C y se ve abajo en la pantalla.
- **Pantalla:** la flecha se queda fija y lo que gira es la esfera con los grados y los puntos cardinales.

| | | |
|---|---|---|
| ![Brújula](docs/brujula.jpg) | ![Menú de calibración](docs/menu.jpg) | ![Calibrando](docs/calibrando.jpg) |
| Brújula | Menú de calibración | Calibrando |

Las capturas salen del vídeo de demostración, grabado con el simulador de la M5Stack-Fire.

## Cómo ejecutarlo

Abre `brujula/brujula.ino` en Arduino IDE con las librerías de M5Stack instaladas y súbelo a una M5Stack-Fire.

## Contenido

| Fichero | Qué es |
|---|---|
| `brujula/brujula.ino` | Código de la brújula |
| `Memoria.pdf` | Memoria del trabajo |
| `video.mp4` | Demostración en vídeo |
| `docs/` | Imágenes del README, sacadas del vídeo |

---

Trabajo final en pareja de la asignatura Interacción, Sensores y Transductores, Grado en Tecnología Digital y Multimedia (UPV). Forma parte de mi [portfolio](https://quique-such.github.io/portafolio/).
