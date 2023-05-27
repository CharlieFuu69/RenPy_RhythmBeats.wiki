<p align="center">
  <img width="180" height="180" src="https://user-images.githubusercontent.com/77955772/235035814-790e9d30-7aa3-41f5-b5ad-4b112cf89716.png">
</p>
<h6 align = "center"> Documentación de "Ren'Py RhythmBeats!" </h6>
<h1 align = "center"> Sección 3: Documentación para programadores. </h1>

En esta sección encontrarás todo lo necesario para comenzar a escribir código en tu juego, utilizando el sistema de acción rítmica de **Ren'Py RhythmBeats!**

Aquí encontrarás los elementos que puedes utilizar del módulo en tu juego. Como la lógica más "compleja" del sistema rítmico es manejada por el módulo, no necesitas hacer demasiadas maniobras para implementarlo.

> _**[¡NUEVO!]:** Ahora el sistema rítmico posee un apartado para obtener puntajes por tocar una nota, y también puede mostrar el juicio actual (Perfect, Great y Miss). Pon atención a los cambios aplicados en esta sección._

En fin, vamos a ver las clases y métodos que posee el módulo `rhythmbeats.rpym`.

---

#### 1. Clase `RhythmPlayground(fn, displayable, song_file, **kwargs)`.

Esta clase se encarga de gestionar la carga y procesamiento de los beatmaps, seguido de la interpretación de los toques del jugador, los cálculos de precisión al momento de tocar las notas en el juego, y la representación gráfica de la partida.

Recibe 3 parámetros obligatorios en el momento que se crea la instancia de la clase.

Estos parámetros son los siguientes:

  * **fn `(str)`:**

    Este parámetro es obligatorio, y recibe una cadena con la ruta del archivo de beatmap `.beat` relativa a la carpeta `/game` de tu juego. Por ejemplo, si tu archivo de beatmap está en esta ruta:

    ```
    /game
    |   /my_beatmap.beat <- [Tu archivo de beatmap]
    ```

    Deberías escribirlo como:

    ```renpy
    fn = "my_beatmap.beat"
    ```

    Este archivo puede ser leído incluso dentro de un paquete RPA.

  * **displayable `(str o displayable)`:**

    Este parámetro es obligatorio, y recibe como argumento un elemento displayable que será utilizado para mostrar cada nota en la pantalla. Puedes pasar como argumento una ruta de una imagen, o algún displayable de Ren'Py como `Image()` o `Transform()`.

  * **song_file** `(str o list)`:**

    Este parámetro es obligatorio, y recibe como argumento una cadena de texto con la ruta del archivo de audio que contiene la canción a reproducir durante la partida. También puedes pasar una lista para crear una cola de reproducción, por ejemplo, en el caso de que quieras agregar un breve silencio antes de que inicie la canción real de la partida.

    Todas las rutas de archivos de audio deben ser relativas a la carpeta `/game`, y estos archivos pueden ser leídos incluso dentro de un paquete RPA.

    Más detalles en la Documentación de Ren'Py: [https://www.renpy.org/doc/html/audio.html#renpy.music.play](https://www.renpy.org/doc/html/audio.html#renpy.music.play)

  Con el fin de configurar el comportamiento del sistema rítmico, el constructor de esta clase puede aceptar los siguientes campos adicionales:

  * **[Nuevo!] preload_size `(int)`:**

    Si no es 40, este campo recibe el tamaño (cantidad de notas) que el juego debe precargar antes de renderizar en la pantalla, y su función principal es prevenir caídas de FPS al momento de renderizar las notas.

    El valor preestablecido en este campo (40) es el mínimo ideal para un óptimo funcionamiento. Normalmente no es necesario modificar este valor.

    Tenga en cuenta que este valor no debe superar el número de notas de ningún beatmap.

  * **miss_sound `(str)`:**
    Si no es None, este campo recibe una cadena con la ruta de un archivo de audio relativa a la carpeta /game, que se reproduce cuando el jugador falla una nota.

  * **offset_map `(int o float)`:**

    Si no es `0`, este parámetro recibe como argumento un número entero o un número de coma flotante que representa el tiempo (en segundos) que el beatmap debe compensar respecto de la pista musical, en caso de que exista un desfase entre ambas.

    Valores positivos retrasan al beatmap respecto de la pista musical, mientras que valores negativos lo adelantan.

  * **offset_game `(float)`:**

    Si no es `0`, este parámetro recibe como argumento un número entero que representa el tiempo (en milisegundos) que se agrega como una compensación personalizable por el jugador, cumpliendo un rol similar al calibrador de Timing que tienen algunos juegos de ritmo.

    **[Tip:]** Almacena ese número en una variable `persistent` para que el jugador no tenga que calibrar una y otra vez cada vez que inicia el juego. Luego pasa esa variable como argumento de este parámetro.

  * **threshold `(int)`:**

    Si no es `100`, este parámetro recibe como argumento un número entero que representa el umbral de tiempo base (en milisegundos) para detectar si el jugador ha acertado una nota.

    Por defecto el umbral ha sido fijado en 100ms (0.1 segundos), lo que da un total de 200ms para acertar una nota.

  * **[Nuevo!] perfect_thr `(int)`:**

    Si no es 60, este campo recibe como argumento un número entero que representa el umbral de tiempo máximo para considerar una nota tocada como "Perfect". Debe ser un valor menor al establecido en el campo `threshold`.

  * **max_score `(int)`:**

    El sistema rítmico de **Ren'Py RhythmBeats!** ahora posee una funcionalidad básica para computar puntajes durante la partida, en función de la precisión con la que se toquen las notas de una canción.

    Este parámetro recibe como argumento un número entero que representa un máximo 'hipotético' de puntos que se podría recibir por nota. Por defecto, el máximo hipotético está fijado en 1000 puntos.

  * **[Nuevo!] font `(str)`:**

    Este campo recibe como argumento la ruta de un archivo de fuente (TTF u OTF) relativa a la carpeta /game del juego, el cual se usa para estilizar el texto de juicio (Perfect, Great, BRUH). Si desea usar la fuente por defecto del juego (`gui.interface_text_font`), este campo no es requerido.

  * **failsafe `(bool)`:**

    Si es `True`, la canción de la partida se ejecuta en "Modo Seguro", de lo contrario, las partidas se ejecutan normalmente como en cualquier juego de ritmo.

    El modo seguro permite reproducir el beatmap sin perder el combo durante la partida. Es útil en caso de querer ajustar visualmente o sincronizar la cascada de notas respecto de la música (mediante `offset_map`).

  * **[Nuevo!] left_key, right_key (Constantes de Pygame):**

    Para tocar las notas, por defecto el sistema rítmico utiliza las teclas `C` y `M`.

    Si no se te acomoda esta configuración de teclas, puedes pasar como argumento las constantes de teclas de Pygame, por ejemplo:

    - `pygame.K_c` (Tecla C)
    - `pygame.K_m` (Tecla M)

    Todas las constantes de Pygame (Documentación): https://www.pygame.org/docs/ref/key.html

---

Ahora, los métodos que puedes ocupar de la clase `RhythmPlayground()` son los siguientes:

#### 1.1. Método `load()` (automático).

Este método carga y procesa las secuencias de un archivo beatmap de una canción en específico. El archivo `.beat` debe ser señalado en el momento en que se crea una instancia de la clase.

Si el archivo ha sido cargado sin problemas, se imprimirán las estadísticas de la pista y la compensación final aplicada en `stdout`. En caso de que ocurra algún error en la carga del archivo, ya sea porque el formato del contenido no es correcto, o porque no se encontró en la ruta especificada, el método generará una excepción de tipo `RhythmBeatsException`.

Ya no es necesario llamar manualmente este método. Esto se llama automáticamente cuando la clase es instanciada. No recibe ningún argumento ni tampoco retorna datos.

---

#### 1.2. Método `beatmap_object()`.

Este método retorna un objeto iterable `itertools.zip_longest` con el beatmap para la visualización de los taps en una screen. Esto ayuda a iterar el beatmap con solo 1 bucle for en donde quieras hacerlo. Es muy útil si no quieres usar el renderizador que posee por defecto  posees los conocimientos suficientes para crear tu propio renderizador de notas musicales con `SpriteManager()` u otros displayables `Sprite` de Ren'Py.

Este método debe ser llamado posterior a instanciar la clase. No recibe ningún argumento en particular.

---

#### 1.3. [Nuevo!] Método `judgement_display()`.

Este método se utiliza para mostrar el juicio de cualquier nota tocada (Perfect, Great y Miss), y retorna lo necesario para que un `DynamicDisplayable()` pueda mostrarlo en la pantalla.

El juicio está determinado de la siguiente manera:

* **Perfect!:** La nota fue tocada entre 0 y la cantidad de milisegundos especificados en el campo `perfect_thr`.

* **Great!:** La nota fue tocada entre la cantidad de milisegundos especificados en el campo `perfect_thr` y `threshold`.

* **Miss:** El jugador falló la nota actual.

---

#### 1.4. Método `accuracy_rate()`.

Este método devuelve una tupla con la precisión media del jugador durante la partida, y la tendencia de reacción (en atraso o en adelanto) con flechas.

> **Formato de retorno:**
> `(Tiempo de reacción media, tendencia de reacción)`

La tendencia de reacción se expresa como 'Normal', 'Fast' y 'Slow'.

Puedes usar este método para obtener estadísticas al finalizar una partida =D

---

#### 1.5. [Nuevo!] Método `is_full_combo()`.

Este método retorna una cadena expresando el status de finalización de la partida.

  * `AP` (All Perfect): La partida ha finalizado con todas las notas en juicio 'Perfect'.
  * `FC` (Full Combo): La suma de notas 'Great' y 'Perfect' es igual a la cantidad total de notas del beatmap.
  * `SC` (Show Clear): El jugador ha fallado algunas notas en la partida.

---

#### 1.6. Método `is_running()`.

Este método retorna `True` si el mapa aún se está ejecutando. En el caso contrario, retorna `False` si se recorrieron todas las notas del Beatmap.

---

<h3 align="center">2. Atributos de solo lectura de la clase.</h3>

Al instanciar la clase `RhythmPlayground()`, puedes tener acceso a los valores de algunos atributos que pueden ser útiles para mostrar en el HUD de la partida o para depurar la actividad de juego, ya que se actualizan siempre.

Estos atributos son los siguientes:

---

* **Atributo `combo` (int):**

  Este atributo entrega el conteo de combo de la partida, es decir, las notas que el jugador ha acertado consecutivamente sin fallar. Si el jugador falla una nota, este conteo regresa a cero.

* **Atributo `perfect` (int):**

  Este atributo entrega el conteo actual de notas acertadas con mayor precisión por el jugador.

* **Atributo `great` (int):**

  Este atributo entrega el conteo actual de notas acertadas con menor precisión por el jugador.

* **Atributo `miss` (int):**

  A diferencia de `perfect` o `great`, este atributo entrega el conteo actual de notas fallidas del jugador.

* **Atributo `stage_score` (int):**

  Durante la partida el jugador irá acumulando puntaje según su precisión. Este atributo entrega la cantidad total de puntos generado en la partida.

* **Atributo `note_score` (int):**

  Este atributo entrega la cantidad de puntos obtenida en la última nota tocada. Esto se calcula en función de la precisión del jugador por cada nota.

* **Atributo `epoch` (float):**

  Si es que lo necesitas, este atributo entrega el tiempo Epoch actual de la partida, en segundos.

* **Atributo `map_progress` (tuple):**

  Este atributo entrega una tupla con el progreso del mapa actual, en el orden:

  `(Nota actual, Notas totales)`.

* **Atributo `map_mgr` (SpriteManager):**

  Este atributo entrega un objeto `SpriteManager()` que se encarga de ejecutar el sistema de cómputo de interacciones del jugador. Debe ser llamado en una screen con `add`.

* **Atributo `waterfall_mgr` (SpriteManager):**

  Este atributo entrega un objeto `SpriteManager()` que se encarga de renderizar la cascada de notas en la pantalla. Si has decidido crear tu propio renderizador gráfico de notas musicales, puedes omitir el uso de este atributo. Al utilizar el renderizador por defecto de RhythmBeats, debes llamar a este atributo desde una screen con `add`.

---

> _**Nota:** Recuerda que puedes acceder a los atributos de la clase, siempre y cuando hayas instanciado a la clase en alguna variable._

Y eso es todo lo que conforma al módulo `rhythmbeats.rpym`. Ahora solo te falta ver los ejemplos para implementarlo en tu juego. Sigue navegando para ver un tutorial detallado para integrar **Ren'Py RhythmBeats!** en una novela visual.

---

<h4 align = "center"> ¡Navega por la documentación! </h4>
<h5 align = "center">
    <a href="https://github.com/CharlieFuu69/RenPy_RhythmBeats/wiki/Section-2"> Ir a la Sección 2 </a> |
    <a href="https://github.com/CharlieFuu69/RenPy_RhythmBeats/wiki/Section-4"> Ir a la Sección 4</a>
</h5>
