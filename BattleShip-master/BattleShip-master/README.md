# Batalla Naval (Android) 🚢💥

Este proyecto es una implementación del clásico juego "Batalla Naval" (Battleship) para la plataforma Android. La aplicación está diseñada para dos jugadores en un mismo dispositivo, demostrando el uso de interfaces de usuario modernas con Jetpack Compose y una arquitectura MVVM robusta para la gestión del estado del juego.

Este proyecto fue desarrollado como parte de una práctica académica, cumpliendo con requisitos específicos de lógica, interfaz y arquitectura.

## 🌟 Características

* **Juego por Turnos:** Sistema de turnos claro para dos jugadores (Jugador 1 y Jugador 2).
* **Pantalla de Transición:** Una pantalla intermedia oculta el tablero entre turnos para evitar que el siguiente jugador vea la disposición del oponente.
* **Sistema de Puntuación:** Conteo de victorias persistente entre partidas (mientras la app esté abierta).
* **Fases de Juego:** Dos fases claras:
    1.  **Colocación:** Cada jugador posiciona estratégicamente su flota.
    2.  **Batalla:** Los jugadores intentan hundir la flota enemiga.
* **Validación de Movimientos:** Impide disparar dos veces en la misma coordenada.
* **Retroalimentación Visual:** Uso de colores y animaciones (`animateColorAsState`) para indicar "Agua" 💧, "Tocado" 🔥 y "Hundido" ☠️.
* **Detección de Victoria:** El juego detecta automáticamente cuándo un jugador ha hundido todos los barcos del oponente y declara un ganador.
* **Reinicio de Partida:** Opción para comenzar una nueva partida sin cerrar la aplicación, manteniendo la puntuación general.

---

## 📜 Reglas del Juego

El objetivo es hundir todos los barcos de tu oponente antes de que él hunda los tuyos.

1.  **Fase 1: Colocación**
    * El Jugador 1 recibe un tablero vacío y debe colocar su flota de 5 barcos.
    * Luego, el Jugador 2 hace lo mismo en su propio tablero.
    * La flota estándar consiste en:
        * 1 Portaaviones (5 celdas)
        * 1 Acorazado (4 celdas)
        * 1 Crucero (3 celdas)
        * 1 Submarino (3 celdas)
        * 1 Destructor (2 celdas)

2.  **Fase 2: Batalla**
    * Los jugadores se turnan para "disparar" a una coordenada (ej. "B-5") en el tablero del oponente.
    * **¡Agua! (Miss):** Si el disparo cae en una celda vacía, se marca como "Agua" y el turno pasa al oponente.
    * **¡Tocado! (Hit):** Si el disparo acierta en parte de un barco, se marca como "Tocado". **El jugador obtiene un turno extra** y puede volver a disparar.
    * **¡Hundido! (Sunk):** Una vez que todas las celdas de un barco han sido "Tocadas", el barco se considera "Hundido".

3.  **Victoria**
    * El primer jugador que logre hundir los 5 barcos de su oponente gana la partida.

---

## 📸 Capturas de Pantalla

(Nota: Debes reemplazar estos textos con tus propias capturas de pantalla o GIFs)

| Pantalla de Colocación | Pantalla de Batalla (Radar) |
| :---: | :---: |
| `[Inserta aquí una captura de la fase de colocación de barcos]` | `[Inserta aquí una captura del tablero de batalla (guesses)]` |

| Pantalla de Transición | Diálogo de Victoria |
| :---: | :---: |
| `[Inserta aquí una captura de la pantalla "Pasa el dispositivo"]` | `[Inserta aquí una captura del diálogo de "Fin de Partida"]` |

---

## 🛠️ Tecnologías y Arquitectura

### Justificación de Jetpack Compose

Se utilizó **Jetpack Compose** para la construcción de toda la interfaz de usuario, tal como se recomendaba en los requisitos de la práctica. Esta elección permite un desarrollo de UI declarativo, reactivo y más eficiente. Facilita la creación de componentes reutilizables (como el `GameBoard`), la implementación de animaciones (como `animateColorAsState` para la retroalimentación de disparos) y un manejo de estado más limpio e integrado.

### Arquitectura MVVM

La aplicación sigue la arquitectura **MVVM (Model-View-ViewModel)** para separar responsabilidades:

* **Model (Data Classes):** Un conjunto de `data class` y `enum` (como `GameState`, `CellState`, `GamePhase`) que modelan el estado completo del juego.
* **View (Composables):** Funciones `@Composable` (como `GameScreen`, `BattleScreen`, `GameBoard`) que son pasivas, leen el estado y se actualizan de forma reactiva.
* **ViewModel (GameViewModel):** Contiene toda la lógica de negocio (colocar barcos, `fireShot`, validar turnos, detectar victorias). Expone el `GameState` a la UI mediante un **`StateFlow`**, asegurando que la interfaz siempre refleje el estado actual y sobreviva a cambios de configuración (como la rotación de pantalla).

---

## 📋 Requisitos del Sistema

* **IDE:** Android Studio Giraffe | 2022.3.1 o superior.
* **Min SDK:** API 26 (Android 8.0 Oreo).
* **Target SDK:** API 34 (Android 14).

### Dependencias Clave

* `androidx.core:core-ktx`
* `androidx.lifecycle:lifecycle-runtime-ktx`
* `androidx.activity:activity-compose`
* `androidx.compose.ui:ui`
* `androidx.compose.material:material` (o `material3`)
* `androidx.compose.ui:ui-tooling-preview`
* `androidx.lifecycle:lifecycle-viewmodel-compose` (para la integración `viewModel()`)
* `org.jetbrains.kotlinx:kotlinx-coroutines-core` (para `StateFlow`)

---

## 🚀 Instrucciones de Ejecución

1.  **Clonar el Repositorio**
    ```bash
    git clone [https://github.com/tu-usuario/tu-repositorio-batalla-naval.git](https://github.com/tu-usuario/tu-repositorio-batalla-naval.git)
    ```
    (Reemplaza la URL con la de tu propio repositorio)

2.  **Abrir en Android Studio**
    * Abre Android Studio.
    * Selecciona `File` > `Open...` y navega hasta la carpeta del proyecto que acabas de clonar.

3.  **Sincronizar Gradle**
    * Espera a que Android Studio sincronice el proyecto y descargue todas las dependencias (verás una barra de progreso en la parte inferior).

4.  **Ejecutar la Aplicación**
    * Selecciona un emulador (se recomienda uno con API 26 o superior) o conecta un dispositivo físico Android.
    * Haz clic en el botón 'Run' (▶️) en la barra de herramientas.
