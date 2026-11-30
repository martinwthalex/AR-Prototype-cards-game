# AR Prototype Cards Game

Prototipo de juego educativo sobre el **cuidado del medio ambiente** desarrollado en **Unity** durante el hackathon **Hack4Good de Telefónica (Madrid, 2023)**. La idea es que cada carta física abra con realidad aumentada un minijuego en el que los niños ayudan a los personajes del barrio a limpiar su entorno.

📎 Publicación del evento: [LinkedIn – Hack4Good Telefónica](https://www.linkedin.com/posts/alejandro-martin-b24a65273_hack4goodtelefaejnica-activity-7184163089473294338-0YmS/?utm_source=share&utm_medium=member_desktop)

## Cómo funciona

El juego empieza en la **calle**, donde un personaje explica que la contaminación ha hecho enfermar a sus amigos y pide ayuda al jugador. Desde ahí se accede a los minijuegos:

| Minijuego | Escena | Objetivo |
|---|---|---|
| **Limpiar el río** | `SampleScene` | La basura aparece en el río cada 2 segundos; hay que arrastrarla fuera del agua hasta conseguir 15 puntos. |
| **Reciclar** | `Recycle` | Arrastrar cada residuo a su contenedor hasta vaciar la pantalla. |
| **Plantar un árbol** | `PlantTree` | Cuidar el árbol: regarlo con la regadera y apartar las nubes. |
| **Galería** | `Galery` | Tarjetas con buenas acciones (plantar, regar, saltar…) que muestran su explicación al pulsarlas. |

Al completar un minijuego se vuelve a la calle (`SesameStreet1`) para elegir el siguiente.

> Es un prototipo de hackathon: la interacción está implementada con ratón / toque sobre la pantalla, y la parte de cartas con realidad aumentada quedó como concepto para la presentación.

## Cómo abrirlo

1. Abrir la carpeta del proyecto con **Unity 2021.3.22f1** (o una 2021.3 LTS compatible).
2. Cargar `Assets/Scenes/SesameStreet.unity` como escena inicial.
3. Pulsar Play.

## Estructura

```text
Assets/
├── Scenes/              Calle, río, reciclaje, árbol y galería
├── Scripts/
│   ├── Street/          Diálogos del personaje y navegación a cada minijuego
│   ├── Recycling/       Arrastrar residuos, contenedores y contador
│   ├── TreeMinigame/    Regadera, nubes y diálogos del árbol
│   ├── GAllery/         Tarjetas de la galería
│   └── *.cs             Minijuego del río (generador, movimiento, arrastre y puntuación)
├── Prefabs/
└── Sprites/
```
