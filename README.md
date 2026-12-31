# Cinegrama

Un crucigrama de películas para jugar en el navegador. Cada partida arma un tablero distinto con pistas sobre títulos, personajes, actores, directores y escenas famosas.

### ▶ [Jugar a Cinegrama](https://lexuga25726.github.io/Cinegrama/)

Funciona en computador y celular, sin instalar nada y sin crear una cuenta.

![Tablero de Cinegrama con algunas palabras acertadas en verde](captura.png)

## Objetivo

Completar todas las palabras del tablero usando las pistas. Las palabras se cruzan, así que cada acierto te da letras para resolver otras.

## Cómo se juega

1. Elige un **modo** y un **tamaño** (8, 14 o 20 palabras) y pulsa **Nueva partida**.
2. Toca una pista o una casilla. Se iluminará el espacio completo de esa palabra.
3. Escribe la respuesta. Si es correcta, sus casillas se ponen **verdes** y quedan fijas.
4. Completa todo el tablero para ganar.

## Reglas

- Se escribe **sin tildes, espacios ni signos**: «Black Swan» es `BLACKSWAN`.
- El número entre paréntesis indica las letras de cada palabra. `(5, 4)` son dos palabras, de 5 y 4 letras.
- Si la pista dice **«Título original de la película»**, la respuesta es el título **en inglés**, como aparece en Letterboxd y con su artículo: «The Matrix» es `THEMATRIX`.
- En las demás pistas aparece la película, y la respuesta es un nombre, un lugar, un objeto u otro dato de ella.
- Cada tablero usa una sola palabra por película.
- No hay límite de tiempo ni de intentos.

## Modos

| Modo | Películas | Pistas |
|---|---|---|
| **Toda la lista** | 78 películas elegidas a mano | 348 |
| **Top 50 Letterboxd** | Las 50 más vistas en Letterboxd | 266 |

Si es tu primera vez, empieza por **Top 50 Letterboxd** con 8 palabras.

## Ayudas

| Botón | Qué hace |
|---|---|
| **Comprobar** | Marca en rojo las letras equivocadas |
| **Revelar letra** | Muestra una letra de la palabra elegida |
| **Revelar palabra** | Muestra la palabra completa |
| **Vaciar** | Borra lo que escribiste, pero deja las letras reveladas |
| **Rendirse** | Termina la partida y muestra en rojo lo que faltaba |

Puedes usar todas las ayudas que quieras. Al ganar, el juego te dice cuántas letras revelaste.

## Controles del teclado

| Tecla | Acción |
|---|---|
| Letras | Escribir |
| Retroceso | Borrar |
| Flechas | Moverse por el tablero |
| Espacio | Cambiar entre horizontal y vertical |
| Enter | Ir a la siguiente pista (con Mayús, a la anterior) |

En el celular, toca otra vez la misma casilla para cambiar de dirección.

## Final de la partida

Al terminar verás las películas que salieron, con enlaces a Letterboxd.

![Animación al ganar: una ola dorada recorre el tablero y caen palomitas](animacion-ganar.gif)

## Preguntas frecuentes

**¿Se guarda mi partida?** Sí, en el navegador que estés usando. No pasa de un dispositivo a otro.

**¿Hay spoilers?** Algunas pistas mencionan escenas muy conocidas, incluso finales.

**¿Se puede jugar sin internet?** Sí. Descarga `index.html` y ábrelo en el navegador de tu computador.

**¿Puedo agregar pistas?** Sí. Están al principio del código de `index.html`, en la lista `FILMS`. Cada una es un par `["RESPUESTA", "Pista"]`, con un máximo de 12 letras y sin Ñ.

## Créditos

- El Top 50 sale de [esta lista de VictorvdB en Letterboxd](https://letterboxd.com/victorvdb/list/letterboxd-500-most-watched-movies-of-all/), con datos del 29 de diciembre de 2026.
- Tipografía [Poppins](https://github.com/itfoundry/Poppins), con licencia SIL Open Font 1.1.
- Proyecto de aficionados, sin relación con Letterboxd ni con los estudios de las películas.
