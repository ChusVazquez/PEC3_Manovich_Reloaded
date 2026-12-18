# PEC3: Visionando el futuro con las gafas de Manovich 

### Análisis de hibridación contemporànea: `Sonic Pi` y `Archviz`

>[!NOTE]
>**Autor**: Jesús Javier Vázquez Caballero
>
>**Fecha**: 04/12/2026
>
>**Asignatura**: Cultura Digital - Grado Multimedia UOC - 1º semestre curso 26-27
>

---


[![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

**Licencia:** Este trabajo se publica bajo Creative Commons [![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

## Introducción

Mi yo de 10 años quería ser arquitecto y le encantaban los videojuegos (lo de la arquitectura se me ha pasado, lo de los videojuegos no). Si me hubieran dicho que, en el futuro, existiría una disciplina llamada _archviz_ dedicada a fusionar esos dos mundos, aprovechando los motores de videojuegos para crear experiencias interactivas e inmersivas sobre diseños arquitectónicos, tal vez estaría dedicándome a eso.

Pero, si me hubiera dedicado a eso, no hubiera estado buscando actividades atractivas para mis alumnos de programación y acabar descubriendo el _live coding_, que permite programar e interpretar en directo música electrónica, usando el código como instrumento.

Justamente son estas dos tecnologías, el `archviz` y el `live coding`, las que voy a analizar en esta PEC3.

---

## `Live Coding` con `Sonic Pi`: el código como instrumento visible

### Un instrumento que no existe hasta que se ejecuta
Hay una escena que se repite en las performances de live coding: alguien frente a un portátil, una pantalla proyectada con líneas de código, y un sonido que va cambiando a medida que esas líneas se escriben. No hay partitura, no hay instrumento físico, no hay pista pregrabada. 
Hay código escribiéndose y ejecutándose en tiempo real. 

*Sonic Pi*, el entorno creado por **Sam Aaron** en colaboración con la Raspberry Pi Foundation, fue diseñado exactamente para eso: un lenguaje basado en Ruby con síntesis de audio SuperCollider que permite "convertir tu computadora en un estudio de música live coding completamente en red" (Aaron, S. 2025).

>[!TIP]
>- *SuperCollider*: Motor de síntesis de audio que también tiene su propio lenguaje de programación (`sclang`)
>
>- *Sonic Pi*: Entorno con un lenguaje basado en `Ruby`. Usa el motor *SuperCollider* pero nos proporciona un acceso más intuitivo y accesible. Se creó con el objetivo de hacer atractiva la programación a alumnos de primaria y secundaria.


La pregunta que plantea esa escena es dónde está (o qué es) el instrumento. No hay un piano detrás del código ni una consola de mezclas debajo de la pantalla. El PC no media entre el músico y el sonido, es el lugar donde el sonido ocurre. 


### Porqué es hibridación (y no remediación)
La remediación describe cómo los medios nuevos "remedian" a los viejos: simulan su apariencia, su interfaz, su lógica de superficie.  La hibridación, en cambio, ocurre cuando las técnicas de medios distintos se liberan del hardware, se traducen a algoritmos y se combinan en un mismo entorno de software, dando lugar a especies mediáticas que no pueden reducirse a la suma de sus partes.

En el live coding con Sonic Pi, la remediación está presente pero es solo la puerta de entrada. El código `play 60` o `sample :bd_haus` *remedia* la ejecución instrumental: simula el efecto de tocar una nota o de golpear un bombo. La pantalla que muestra el código *remedia* la partitura: simula la notación musical en forma ejecutable. Pero quedarse ahí sería describir solo la superficie. 

Lo que ocurre en Sonic Pi es hibridación: la técnica de la composición musical (secuenciar, armonizar, estructurar el tiempo), la técnica de la programación (loops, condicionales, variables, funciones) y la de la interpretación en vivo se fusionan en un mismo objeto ejecutable. El `live_loop` no es un instrumento remediado ni una partitura remediada: es un bloque de código que *es* ambas cosas a la vez y ninguna por separado. 

DJ_Dave describe esa fusión desde la experiencia: "La forma en que interactúo con el live coding, la forma en que es sensible al tiempo y tienes que estar conectado a ello, realmente se siente como interactuar con un instrumento" (DJ_Dave, 2026). Pero ese "instrumento" no remedia al piano ni a la guitarra: es una especie nueva que solo existe porque el software permitió que técnicas de composición y técnicas de programación mutaran en el mismo caldo de cultivo. La pantalla no muestra "la representación" de la música (como podría ocurrir en un editor como, por ejemplo Logic Pro), muestra la música misma en su forma ejecutable. 

>[!TIP]
>DJ_Dave es una artista elctropop experimental conocida por sus sesiones de live coding, también llamadas "algoraves", en las que usa `Sonic Pi` y `Strudel` (otro entorno-lenguaje para live coding).
>
>https://earth-agency.com/artist/dj_dave/
>
>https://www.youtube.com/@dj_dave____

### Liberando los instrumentos musicales del hardware
Antes del software, cada medio tenía su hardware y sus técnicas estaban atadas a él: la música dependía de instrumentos físicos y partituras. El software rompe esa atadura porque lo que se simula no es el medio en sí, sino "sus herramientas e interfaces". Cuando Sonic Pi ofrece comandos como `sample`, `sleep`, `live_loop` o `play`, está traduciendo a algoritmos técnicas que antes pertenecían a la ejecución instrumental, a la secuenciación de ritmos y a la composición musical. El código real de DJ_Dave en Sonic Pi lo muestra: combina un `live_loop` con una función escrita por ella para permitir la ejecución de patrones, añade efectos con `with_fx` y, mediante `sleep` y `sync:` ajusta los nuevos loops que vemos programar en vivo para incluirlos sin que entren descompasados. La técnica de la interpretación en vivo, liberada del instrumento físico, se ha vuelto algoritmo.


<details>
<summary>Ejemplo de código de Sonic Pi creado por DJ_Dave</summary>

[![Sonic Pi](https://img.shields.io/badge/Made%20with-Sonic%20Pi-ff69b4?logo=sonic-pi&logoColor=white)](https://sonic-pi.net/)
```ruby
# Coded by DJ_Dave

use_bpm 130

live_loop :met1 do
  sleep 1
end

cmaster1 = 130
cmaster2 = 130

define :pattern do |pattern|
  return pattern.ring.tick == "x"
end

live_loop :kick, sync: :met1 do
  ##| stop
  a = 1.5
  sample :bd_tek, amp: a, cutoff: cmaster1 if pattern "x--x--x---x--x--"
  sleep 0.25
end

with_fx :echo, mix: 0.2 do
  with_fx :reverb, mix: 0.2, room: 0.5 do
    live_loop :clap, sync: :met1 do
      ##| stop
      a = 0.75
      sleep 1
      sample :drum_snare_hard, rate: 2.5, cutoff: cmaster1, amp: a
      sample :drum_snare_hard, rate: 2.2, start: 0.02, cutoff: cmaster1, pan: 0.2, amp: a
      sample :drum_snare_hard, rate: 2, start: 0.04, cutoff: cmaster1, pan: -0.2, amp: a
      sleep 1
    end
  end
end

with_fx :reverb, mix: 0.2 do
  with_fx :panslicer, mix: 0.2 do
    live_loop :hhc1, sync: :met1 do
      ##| stop
      a = 0.75
      p = [-0.3, 0.3].choose
      sample :drum_cymbal_closed, amp: a, rate: 2.5, finish: 0.5, pan: p, cutoff: cmaster2 if pattern "x-x-x-x-x-x-x-x-xxx-x-x-x-x-x-x-"
      sleep 0.125
    end
  end
end

live_loop :hhc2, sync: :met1 do
  ##| stop
  a = 1.25
  sleep 0.5
  sample :drum_cymbal_closed, cutoff: cmaster2, rate: 1.2, start: 0.01, finish: 0.5, amp: a
  sleep 0.5
end

with_fx :reverb, mix: 0.7 do
  live_loop :crash, sync: :met1 do
    ##| stop
    a = 0.1
    c = cmaster2-10
    r = 1.5
    f = 0.25
    crash = :drum_splash_soft
    sleep 14.5
    sample crash, amp: a, cutoff: c, rate: r, finish: f
    sample crash, amp: a, cutoff: c, rate: r-0.2, finish: f
    sleep 1
    sample crash, amp: a, cutoff: c, rate: r, finish: f
    sample crash, amp: a, cutoff: c, rate: r-0.2, finish: f
    sleep 0.5
  end
end

with_fx :reverb, mix: 0.7 do
  live_loop :arp, sync: :met1 do
    with_fx :echo, phase: 1, mix: (line 0.1, 1, steps: 128).mirror.tick do
      ##| stop
      a = 0.6
      r = 0.25
      c = 130
      p = (line -0.7, 0.7, steps: 64).mirror.tick
      at = 0.01
      use_synth :beep
      tick
      notes = (scale :g4, :major_pentatonic).shuffle
      play notes.look, amp: a, release: r, cutoff: c, pan: p, attack: at
      sleep 0.75
    end
  end
end

with_fx :panslicer, mix: 0.4 do
  with_fx :reverb, mix: 0.75 do
    live_loop :synthbass, sync: :met1 do
      ##| stop
      s = 4
      r = 2
      c = 60
      a = 0.75
      at = 0
      use_synth :tech_saws
      play :g3, sustain: 6, cutoff: c, amp: a, attack: at
      sleep 6
      play :d3, sustain: 2, cutoff: c, amp: a, attack: at
      sleep 2
      play :e3, sustain: 8, cutoff: c, amp: a, attack: at
      sleep 8
    end
  end
end
```
Se puede copiar, pegar y reproducir en el editor online de Sonic Pi: https://sonic-pi.net/code.html
</details>

---

## `Archviz`: hibridando la arquitectura y los motores de videojuegos

### `Blender` + `Godot`, un ejemplo de `Archviz` desde la vertiente _Open Source_

Manovich escribe que el software "ha reemplazado un sinfín de tecnologías físicas, mecánicas y electrónicas" y se ha convertido en "nuestra interfaz con el mundo, los demás, nuestra memoria y nuestra imaginación" (Manovich, 2013). 

Para el Archviz, esto no es una metáfora: el arquitecto que hoy produce una imagen fotorrealista de un edificio que aún no existe trabaja con una cadena de aplicaciones que simulan técnicas de oficios distintos. La clave está en el **meta-medio**: la computadora no es un medio más, sino un recipiente que puede simular y combinar todos los medios anteriores (Manovich, 2013). 

El Archviz se puede dar como hibridación de diferentes disciplinas y el software que llevan asociado a ellas conviviendo en el mismo entorno. En mi caso, debido a mi inclinación por el software libre, voy a plantearlo desde el uso de Blender y Godot:

>[!TIP]
>- Blender es un software de modelado 3D con licencia GPL: https://www.blender.org/
>  
>- Godot es un motor de videojuegos bajo licencia MIT, que no es estrictamente código abierto pero es muy permisivo en sus condiciones de uso y adoptado ampliamente por la comunidad open source: https://godotengine.org/es/

Uniendo estos dos, la convivencia antes comentada se vuelve literal: en una sola cadena de trabajo conviven la precisión geométrica del CAD, la lógica de iluminación de la fotografía, el encuadre del cine y la interacción en tiempo real de un motor de videojuegos.

### Porqué es hibridación y no multimedia

Manovich distingue **multimedia** (convivencia contigua de medios: texto al lado de imagen) de **hibridación**, que ocurre cuando "las interfaces, las técnicas y, en última instancia, los supuestos más básicos de diferentes formas y tradiciones mediáticas se unen y dan pie a nuevas gestalts" (Manovich, 2013). 

Un plano con un render técnico pegado al lado es multimedia.

Una previsualización sencilla de un edificio como esta también sería multimedia.

<details>
<summary>Ejemplo un modelo hecho en blender representado en STL</summary>

[![Made with Blender](https://img.shields.io/badge/Made%20with-Blender-orange?logo=blender&logoColor=white)](https://www.blender.org/)

```stl
solid Mesh
  facet normal 0.497142 0.861075 0.106770
    outer loop
      vertex 0.534364 0.308515 4.618553
      vertex 0.000000 0.685442 4.066834
      vertex 0.000000 0.617031 4.618553
    endloop
  endfacet
  facet normal 0.497142 0.861075 0.106770
    outer loop
      vertex 0.593610 0.342721 4.066834
      vertex 0.000000 0.685442 4.066834
      vertex 0.534364 0.308515 4.618553
    endloop
  endfacet
  facet normal 0.006569 0.998105 -0.061175
    outer loop
      vertex 0.527880 -0.183190 4.210638
      vertex 0.550380 -0.167477 4.469410
      vertex 0.577594 -0.183190 4.215977
    endloop
  endfacet
  facet normal 0.006569 0.998105 -0.061175
    outer loop
      vertex 0.500666 -0.167477 4.464072
      vertex 0.550380 -0.167477 4.469410
      vertex 0.527880 -0.183190 4.210638
    endloop
  endfacet
  facet normal 0.497142 -0.861075 0.106770
    outer loop
      vertex 0.000000 -0.617031 4.618553
      vertex 0.593610 -0.342721 4.066834
      vertex 0.534364 -0.308515 4.618553
    endloop
  endfacet
  facet normal 0.497142 -0.861075 0.106770
    outer loop
      vertex 0.000000 -0.685442 4.066834
      vertex 0.593610 -0.342721 4.066834
      vertex 0.000000 -0.617031 4.618553
    endloop
  endfacet
  facet normal -0.497142 -0.861075 0.106770
    outer loop
      vertex -0.534364 -0.308515 4.618553
      vertex 0.000000 -0.685442 4.066834
      vertex 0.000000 -0.617031 4.618553
    endloop
  endfacet
  facet normal -0.497142 -0.861075 0.106770
    outer loop
      vertex -0.593610 -0.342721 4.066834
      vertex 0.000000 -0.685442 4.066834
      vertex -0.534364 -0.308515 4.618553
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex -0.830167 0.479297 4.730239
      vertex -0.777345 -0.448801 4.730239
      vertex -0.777345 0.448801 4.730239
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex -0.830167 -0.479297 4.730239
      vertex -0.777345 -0.448801 4.730239
      vertex -0.830167 0.479297 4.730239
    endloop
  endfacet
  facet normal -0.994284 0.000000 0.106770
    outer loop
      vertex -0.534364 0.308515 4.618553
      vertex -0.593610 -0.342721 4.066834
      vertex -0.534364 -0.308515 4.618553
    endloop
  endfacet
  facet normal -0.994284 0.000000 0.106770
    outer loop
      vertex -0.593610 0.342721 4.066834
      vertex -0.593610 -0.342721 4.066834
      vertex -0.534364 0.308515 4.618553
    endloop
  endfacet
  facet normal 0.053382 -0.092461 0.994284
    outer loop
      vertex -0.432414 0.382585 4.212749
      vertex -0.130150 0.591806 4.215977
      vertex -0.447444 0.408617 4.215977
    endloop
  endfacet
  facet normal 0.053382 -0.092461 0.994284
    outer loop
      vertex -0.115121 0.565774 4.212749
      vertex -0.130150 0.591806 4.215977
      vertex -0.432414 0.382585 4.212749
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex 0.866025 0.500000 1.530000
      vertex -0.866025 0.500000 1.530000
      vertex 0.000000 1.000000 1.530000
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex 0.000000 -1.000000 1.530000
      vertex 0.866025 0.500000 1.530000
      vertex 0.866025 -0.500000 1.530000
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex -0.866025 0.500000 1.530000
      vertex 0.000000 -1.000000 1.530000
      vertex -0.866025 -0.500000 1.530000
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex -0.866025 0.500000 1.530000
      vertex 0.866025 0.500000 1.530000
      vertex 0.000000 -1.000000 1.530000
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex 0.000000 -1.114613 1.530000
      vertex -0.866025 -0.500000 1.530000
      vertex 0.000000 -1.000000 1.530000
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex -0.965283 -0.557306 1.530000
      vertex -0.866025 -0.500000 1.530000
      vertex 0.000000 -1.114613 1.530000
    endloop
  endfacet
  facet normal 0.000000 -0.000000 1.000000
    outer loop
      vertex 0.000000 -1.069010 1.859960
      vertex 0.830593 -0.479543 1.859960
      vertex 0.000000 -0.959086 1.859960
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex 0.925790 -0.534505 1.859960
      vertex 0.830593 -0.479543 1.859960
      vertex 0.000000 -1.069010 1.859960
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex -0.965283 -0.557306 1.530000
      vertex -0.866025 0.500000 1.530000
      vertex -0.866025 -0.500000 1.530000
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex -0.965283 0.557306 1.530000
      vertex -0.866025 0.500000 1.530000
      vertex -0.965283 -0.557306 1.530000
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex -0.965283 0.557306 1.530000
      vertex 0.000000 1.000000 1.530000
      vertex -0.866025 0.500000 1.530000
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex 0.000000 1.114613 1.530000
      vertex 0.000000 1.000000 1.530000
      vertex -0.965283 0.557306 1.530000
    endloop
  endfacet
  facet normal -0.000000 0.000000 1.000000
    outer loop
      vertex -0.925790 -0.534505 1.859960
      vertex 0.000000 -0.959086 1.859960
      vertex -0.830593 -0.479543 1.859960
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex 0.000000 -1.069010 1.859960
      vertex 0.000000 -0.959086 1.859960
      vertex -0.925790 -0.534505 1.859960
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex 0.925790 0.534505 1.859960
      vertex 0.000000 0.959086 1.859960
      vertex 0.830593 0.479543 1.859960
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex 0.000000 1.069010 1.859960
      vertex 0.000000 0.959086 1.859960
      vertex 0.925790 0.534505 1.859960
    endloop
  endfacet
  facet normal -0.496457 0.859888 0.118843
    outer loop
      vertex 0.000000 1.069010 1.859960
      vertex -0.965283 0.557306 1.530000
      vertex -0.925790 0.534505 1.859960
    endloop
  endfacet
  facet normal -0.496457 0.859888 0.118843
    outer loop
      vertex 0.000000 1.114613 1.530000
      vertex -0.965283 0.557306 1.530000
      vertex 0.000000 1.069010 1.859960
    endloop
  endfacet
  facet normal -0.992913 0.000000 0.118843
    outer loop
      vertex -0.925790 0.534505 1.859960
      vertex -0.965283 -0.557306 1.530000
      vertex -0.925790 -0.534505 1.859960
    endloop
  endfacet
  facet normal -0.992913 0.000000 0.118843
    outer loop
      vertex -0.965283 0.557306 1.530000
      vertex -0.965283 -0.557306 1.530000
      vertex -0.925790 0.534505 1.859960
    endloop
  endfacet
  facet normal -0.496457 -0.859888 0.118843
    outer loop
      vertex -0.925790 -0.534505 1.859960
      vertex 0.000000 -1.114613 1.530000
      vertex 0.000000 -1.069010 1.859960
    endloop
  endfacet
  facet normal -0.496457 -0.859888 0.118843
    outer loop
      vertex -0.965283 -0.557306 1.530000
      vertex 0.000000 -1.114613 1.530000
      vertex -0.925790 -0.534505 1.859960
    endloop
  endfacet
  facet normal 0.496457 -0.859888 0.118843
    outer loop
      vertex 0.000000 -1.069010 1.859960
      vertex 0.965283 -0.557306 1.530000
      vertex 0.925790 -0.534505 1.859960
    endloop
  endfacet
  facet normal 0.496457 -0.859888 0.118843
    outer loop
      vertex 0.000000 -1.114613 1.530000
      vertex 0.965283 -0.557306 1.530000
      vertex 0.000000 -1.069010 1.859960
    endloop
  endfacet
  facet normal 0.992913 -0.000000 0.118843
    outer loop
      vertex 0.925790 -0.534505 1.859960
      vertex 0.965283 0.557306 1.530000
      vertex 0.925790 0.534505 1.859960
    endloop
  endfacet
  facet normal 0.992913 -0.000000 0.118843
    outer loop
      vertex 0.965283 -0.557306 1.530000
      vertex 0.965283 0.557306 1.530000
      vertex 0.925790 -0.534505 1.859960
    endloop
  endfacet
  facet normal 0.496457 0.859888 0.118843
    outer loop
      vertex 0.925790 0.534505 1.859960
      vertex 0.000000 1.114613 1.530000
      vertex 0.000000 1.069010 1.859960
    endloop
  endfacet
  facet normal 0.496457 0.859888 0.118843
    outer loop
      vertex 0.965283 0.557306 1.530000
      vertex 0.000000 1.114613 1.530000
      vertex 0.925790 0.534505 1.859960
    endloop
  endfacet
  facet normal 0.000000 -0.000000 -1.000000
    outer loop
      vertex 0.000000 1.114613 1.530000
      vertex 0.866025 0.500000 1.530000
      vertex 0.000000 1.000000 1.530000
    endloop
  endfacet
  facet normal -0.000000 0.000000 -1.000000
    outer loop
      vertex 0.965283 0.557306 1.530000
      vertex 0.866025 0.500000 1.530000
      vertex 0.000000 1.114613 1.530000
    endloop
  endfacet
  facet normal -0.000000 0.000000 -1.000000
    outer loop
      vertex 0.965283 -0.557306 1.530000
      vertex 0.000000 -1.000000 1.530000
      vertex 0.866025 -0.500000 1.530000
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex 0.000000 -1.114613 1.530000
      vertex 0.000000 -1.000000 1.530000
      vertex 0.965283 -0.557306 1.530000
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex 0.000000 1.069010 1.859960
      vertex -0.830593 0.479543 1.859960
      vertex 0.000000 0.959086 1.859960
    endloop
  endfacet
  facet normal -0.000000 0.000000 1.000000
    outer loop
      vertex -0.925790 0.534505 1.859960
      vertex -0.830593 0.479543 1.859960
      vertex 0.000000 1.069010 1.859960
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex 0.965283 0.557306 1.530000
      vertex 0.866025 -0.500000 1.530000
      vertex 0.866025 0.500000 1.530000
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex 0.965283 -0.557306 1.530000
      vertex 0.866025 -0.500000 1.530000
      vertex 0.965283 0.557306 1.530000
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex 0.925790 -0.534505 1.859960
      vertex 0.830593 0.479543 1.859960
      vertex 0.830593 -0.479543 1.859960
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex 0.925790 0.534505 1.859960
      vertex 0.830593 0.479543 1.859960
      vertex 0.925790 -0.534505 1.859960
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex -0.925790 0.534505 1.859960
      vertex -0.830593 -0.479543 1.859960
      vertex -0.830593 0.479543 1.859960
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex -0.925790 -0.534505 1.859960
      vertex -0.830593 -0.479543 1.859960
      vertex -0.925790 0.534505 1.859960
    endloop
  endfacet
  facet normal 0.446860 -0.894604 -0.000000
    outer loop
      vertex 0.501749 0.250627 5.365509
      vertex 0.534364 0.266919 5.110269
      vertex 0.534364 0.266919 5.365509
    endloop
  endfacet
  facet normal 0.446860 -0.894604 -0.000000
    outer loop
      vertex 0.501749 0.250627 5.110269
      vertex 0.534364 0.266919 5.110269
      vertex 0.501749 0.250627 5.365509
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex -0.830167 0.479297 4.618553
      vertex 0.000000 0.617031 4.618553
      vertex -0.534364 0.308515 4.618553
    endloop
  endfacet
  facet normal 0.000000 -0.000000 -1.000000
    outer loop
      vertex 0.000000 0.958595 4.618553
      vertex 0.000000 0.617031 4.618553
      vertex -0.830167 0.479297 4.618553
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex 0.830167 0.479297 4.730239
      vertex 0.000000 0.897601 4.730239
      vertex 0.777345 0.448801 4.730239
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex 0.000000 0.958595 4.730239
      vertex 0.000000 0.897601 4.730239
      vertex 0.830167 0.479297 4.730239
    endloop
  endfacet
  facet normal -0.000000 0.000000 1.000000
    outer loop
      vertex -0.830167 -0.479297 4.730239
      vertex 0.000000 -0.897601 4.730239
      vertex -0.777345 -0.448801 4.730239
    endloop
  endfacet
  facet normal 0.000000 -0.000000 1.000000
    outer loop
      vertex 0.000000 -0.958595 4.730239
      vertex 0.000000 -0.897601 4.730239
      vertex -0.830167 -0.479297 4.730239
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex 0.830167 0.479297 4.618553
      vertex 0.534364 -0.308515 4.618553
      vertex 0.534364 0.308515 4.618553
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex 0.830167 -0.479297 4.618553
      vertex 0.534364 -0.308515 4.618553
      vertex 0.830167 0.479297 4.618553
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex 0.000000 -0.958595 4.730239
      vertex 0.777345 -0.448801 4.730239
      vertex 0.000000 -0.897601 4.730239
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex 0.830167 -0.479297 4.730239
      vertex 0.777345 -0.448801 4.730239
      vertex 0.000000 -0.958595 4.730239
    endloop
  endfacet
  facet normal -0.500000 -0.866025 -0.000000
    outer loop
      vertex 0.000000 -0.958595 4.730239
      vertex -0.830167 -0.479297 4.618553
      vertex 0.000000 -0.958595 4.618553
    endloop
  endfacet
  facet normal -0.500000 -0.866025 -0.000000
    outer loop
      vertex -0.830167 -0.479297 4.730239
      vertex -0.830167 -0.479297 4.618553
      vertex 0.000000 -0.958595 4.730239
    endloop
  endfacet
  facet normal 1.000000 0.000000 0.000000
    outer loop
      vertex 0.830167 0.479297 4.730239
      vertex 0.830167 -0.479297 4.618553
      vertex 0.830167 0.479297 4.618553
    endloop
  endfacet
  facet normal 1.000000 -0.000000 0.000000
    outer loop
      vertex 0.830167 -0.479297 4.730239
      vertex 0.830167 -0.479297 4.618553
      vertex 0.830167 0.479297 4.730239
    endloop
  endfacet
  facet normal -1.000000 0.000000 0.000000
    outer loop
      vertex -0.830167 -0.479297 4.730239
      vertex -0.830167 0.479297 4.618553
      vertex -0.830167 -0.479297 4.618553
    endloop
  endfacet
  facet normal -1.000000 -0.000000 -0.000000
    outer loop
      vertex -0.830167 0.479297 4.730239
      vertex -0.830167 0.479297 4.618553
      vertex -0.830167 -0.479297 4.730239
    endloop
  endfacet
  facet normal 0.500000 0.866025 0.000000
    outer loop
      vertex 0.000000 0.958595 4.730239
      vertex 0.830167 0.479297 4.618553
      vertex 0.000000 0.958595 4.618553
    endloop
  endfacet
  facet normal 0.500000 0.866025 0.000000
    outer loop
      vertex 0.830167 0.479297 4.730239
      vertex 0.830167 0.479297 4.618553
      vertex 0.000000 0.958595 4.730239
    endloop
  endfacet
  facet normal 0.500000 -0.866025 0.000000
    outer loop
      vertex 0.830167 -0.479297 4.730239
      vertex 0.000000 -0.958595 4.618553
      vertex 0.830167 -0.479297 4.618553
    endloop
  endfacet
  facet normal 0.500000 -0.866025 0.000000
    outer loop
      vertex 0.000000 -0.958595 4.730239
      vertex 0.000000 -0.958595 4.618553
      vertex 0.830167 -0.479297 4.730239
    endloop
  endfacet
  facet normal -0.500000 0.866025 0.000000
    outer loop
      vertex -0.830167 0.479297 4.730239
      vertex 0.000000 0.958595 4.618553
      vertex -0.830167 0.479297 4.618553
    endloop
  endfacet
  facet normal -0.500000 0.866025 0.000000
    outer loop
      vertex 0.000000 0.958595 4.730239
      vertex 0.000000 0.958595 4.618553
      vertex -0.830167 0.479297 4.730239
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex -0.830167 -0.479297 4.618553
      vertex -0.534364 0.308515 4.618553
      vertex -0.534364 -0.308515 4.618553
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex -0.830167 0.479297 4.618553
      vertex -0.534364 0.308515 4.618553
      vertex -0.830167 -0.479297 4.618553
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex 0.830167 -0.479297 4.730239
      vertex 0.777345 0.448801 4.730239
      vertex 0.777345 -0.448801 4.730239
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex 0.830167 0.479297 4.730239
      vertex 0.777345 0.448801 4.730239
      vertex 0.830167 -0.479297 4.730239
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex 0.000000 -0.958595 4.618553
      vertex -0.534364 -0.308515 4.618553
      vertex 0.000000 -0.617031 4.618553
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex -0.830167 -0.479297 4.618553
      vertex -0.534364 -0.308515 4.618553
      vertex 0.000000 -0.958595 4.618553
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex 0.000000 0.958595 4.618553
      vertex 0.534364 0.308515 4.618553
      vertex 0.000000 0.617031 4.618553
    endloop
  endfacet
  facet normal -0.000000 0.000000 -1.000000
    outer loop
      vertex 0.830167 0.479297 4.618553
      vertex 0.534364 0.308515 4.618553
      vertex 0.000000 0.958595 4.618553
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex 0.000000 0.958595 4.730239
      vertex -0.777345 0.448801 4.730239
      vertex 0.000000 0.897601 4.730239
    endloop
  endfacet
  facet normal -0.000000 0.000000 1.000000
    outer loop
      vertex -0.830167 0.479297 4.730239
      vertex -0.777345 0.448801 4.730239
      vertex 0.000000 0.958595 4.730239
    endloop
  endfacet
  facet normal -0.000000 0.000000 -1.000000
    outer loop
      vertex 0.830167 -0.479297 4.618553
      vertex 0.000000 -0.617031 4.618553
      vertex 0.534364 -0.308515 4.618553
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex 0.000000 -0.958595 4.618553
      vertex 0.000000 -0.617031 4.618553
      vertex 0.830167 -0.479297 4.618553
    endloop
  endfacet
  facet normal 0.000000 -0.000000 -1.000000
    outer loop
      vertex 0.000000 0.677073 5.407105
      vertex 0.534364 0.308515 5.407105
      vertex 0.000000 0.617031 5.407105
    endloop
  endfacet
  facet normal -0.000000 0.000000 -1.000000
    outer loop
      vertex 0.586363 0.338537 5.407105
      vertex 0.534364 0.308515 5.407105
      vertex 0.000000 0.677073 5.407105
    endloop
  endfacet
  facet normal -0.000000 0.000000 1.000000
    outer loop
      vertex 0.033825 0.559841 5.110269
      vertex 0.498340 0.329314 5.110269
      vertex 0.036024 0.596232 5.110269
    endloop
  endfacet
  facet normal 0.000000 -0.000000 1.000000
    outer loop
      vertex 0.467924 0.309214 5.110269
      vertex 0.498340 0.329314 5.110269
      vertex 0.033825 0.559841 5.110269
    endloop
  endfacet
  facet normal -0.446860 -0.894604 0.000000
    outer loop
      vertex -0.501749 0.250627 5.110269
      vertex -0.534364 0.266919 5.365509
      vertex -0.534364 0.266919 5.110269
    endloop
  endfacet
  facet normal -0.446860 -0.894604 0.000000
    outer loop
      vertex -0.501749 0.250627 5.365509
      vertex -0.534364 0.266919 5.365509
      vertex -0.501749 0.250627 5.110269
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex 0.467924 -0.309214 5.110269
      vertex 0.036024 -0.596232 5.110269
      vertex 0.498340 -0.329314 5.110269
    endloop
  endfacet
  facet normal -0.000000 0.000000 1.000000
    outer loop
      vertex 0.033825 -0.559841 5.110269
      vertex 0.036024 -0.596232 5.110269
      vertex 0.467924 -0.309214 5.110269
    endloop
  endfacet
  facet normal 0.446860 0.894604 -0.000000
    outer loop
      vertex 0.501749 -0.250627 5.110269
      vertex 0.534364 -0.266919 5.365509
      vertex 0.534364 -0.266919 5.110269
    endloop
  endfacet
  facet normal 0.446860 0.894604 -0.000000
    outer loop
      vertex 0.501749 -0.250627 5.365509
      vertex 0.534364 -0.266919 5.365509
      vertex 0.501749 -0.250627 5.110269
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex -0.501749 -0.250627 5.110269
      vertex -0.534364 0.266919 5.110269
      vertex -0.534364 -0.266919 5.110269
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex -0.501749 0.250627 5.110269
      vertex -0.534364 0.266919 5.110269
      vertex -0.501749 -0.250627 5.110269
    endloop
  endfacet
  facet normal -0.436078 0.755309 0.489229
    outer loop
      vertex -0.036784 0.021237 6.408817
      vertex 0.000000 0.617031 5.521773
      vertex -0.534364 0.308515 5.521773
    endloop
  endfacet
  facet normal -0.436078 0.755309 0.489229
    outer loop
      vertex 0.000000 0.042474 6.408817
      vertex 0.000000 0.617031 5.521773
      vertex -0.036784 0.021237 6.408817
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex 0.000000 0.677073 5.521773
      vertex -0.534364 0.308515 5.521773
      vertex 0.000000 0.617031 5.521773
    endloop
  endfacet
  facet normal -0.000000 0.000000 1.000000
    outer loop
      vertex -0.586362 0.338537 5.521773
      vertex -0.534364 0.308515 5.521773
      vertex 0.000000 0.677073 5.521773
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex 0.000000 -0.677073 5.407105
      vertex -0.534364 -0.308515 5.407105
      vertex 0.000000 -0.617031 5.407105
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex -0.586362 -0.338537 5.407105
      vertex -0.534364 -0.308515 5.407105
      vertex 0.000000 -0.677073 5.407105
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex 0.586363 -0.338537 5.521773
      vertex 0.534364 0.308515 5.521773
      vertex 0.534364 -0.308515 5.521773
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex 0.586363 0.338537 5.521773
      vertex 0.534364 0.308515 5.521773
      vertex 0.586363 -0.338537 5.521773
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex -0.586362 0.338537 5.521773
      vertex -0.534364 -0.308515 5.521773
      vertex -0.534364 0.308515 5.521773
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex -0.586362 -0.338537 5.521773
      vertex -0.534364 -0.308515 5.521773
      vertex -0.586362 0.338537 5.521773
    endloop
  endfacet
  facet normal -0.000000 0.000000 -1.000000
    outer loop
      vertex 0.586363 -0.338537 5.407105
      vertex 0.000000 -0.617031 5.407105
      vertex 0.534364 -0.308515 5.407105
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex 0.000000 -0.677073 5.407105
      vertex 0.000000 -0.617031 5.407105
      vertex 0.586363 -0.338537 5.407105
    endloop
  endfacet
  facet normal -0.500000 0.866025 0.000000
    outer loop
      vertex -0.586362 0.338537 5.521773
      vertex 0.000000 0.677073 5.407105
      vertex -0.586362 0.338537 5.407105
    endloop
  endfacet
  facet normal -0.500000 0.866025 -0.000000
    outer loop
      vertex 0.000000 0.677073 5.521773
      vertex 0.000000 0.677073 5.407105
      vertex -0.586362 0.338537 5.521773
    endloop
  endfacet
  facet normal -0.500000 -0.866025 -0.000000
    outer loop
      vertex 0.000000 -0.677073 5.521773
      vertex -0.586362 -0.338537 5.407105
      vertex 0.000000 -0.677073 5.407105
    endloop
  endfacet
  facet normal -0.500000 -0.866025 -0.000000
    outer loop
      vertex -0.586362 -0.338537 5.521773
      vertex -0.586362 -0.338537 5.407105
      vertex 0.000000 -0.677073 5.521773
    endloop
  endfacet
  facet normal 1.000000 0.000000 0.000000
    outer loop
      vertex 0.586363 0.338537 5.521773
      vertex 0.586363 -0.338537 5.407105
      vertex 0.586363 0.338537 5.407105
    endloop
  endfacet
  facet normal 1.000000 -0.000000 0.000000
    outer loop
      vertex 0.586363 -0.338537 5.521773
      vertex 0.586363 -0.338537 5.407105
      vertex 0.586363 0.338537 5.521773
    endloop
  endfacet
  facet normal -1.000000 0.000000 0.000000
    outer loop
      vertex -0.586362 -0.338537 5.521773
      vertex -0.586362 0.338537 5.407105
      vertex -0.586362 -0.338537 5.407105
    endloop
  endfacet
  facet normal -1.000000 -0.000000 -0.000000
    outer loop
      vertex -0.586362 0.338537 5.521773
      vertex -0.586362 0.338537 5.407105
      vertex -0.586362 -0.338537 5.521773
    endloop
  endfacet
  facet normal 0.500000 -0.866025 0.000000
    outer loop
      vertex 0.586363 -0.338537 5.521773
      vertex 0.000000 -0.677073 5.407105
      vertex 0.586363 -0.338537 5.407105
    endloop
  endfacet
  facet normal 0.500000 -0.866025 0.000000
    outer loop
      vertex 0.000000 -0.677073 5.521773
      vertex 0.000000 -0.677073 5.407105
      vertex 0.586363 -0.338537 5.521773
    endloop
  endfacet
  facet normal 0.500000 0.866025 0.000000
    outer loop
      vertex 0.000000 0.677073 5.521773
      vertex 0.586363 0.338537 5.407105
      vertex 0.000000 0.677073 5.407105
    endloop
  endfacet
  facet normal 0.500000 0.866025 0.000000
    outer loop
      vertex 0.586363 0.338537 5.521773
      vertex 0.586363 0.338537 5.407105
      vertex 0.000000 0.677073 5.521773
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex 0.000000 -0.677073 5.521773
      vertex 0.534364 -0.308515 5.521773
      vertex 0.000000 -0.617031 5.521773
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex 0.586363 -0.338537 5.521773
      vertex 0.534364 -0.308515 5.521773
      vertex 0.000000 -0.677073 5.521773
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex -0.586362 -0.338537 5.407105
      vertex -0.534364 0.308515 5.407105
      vertex -0.534364 -0.308515 5.407105
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex -0.586362 0.338537 5.407105
      vertex -0.534364 0.308515 5.407105
      vertex -0.586362 -0.338537 5.407105
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex 0.586363 0.338537 5.407105
      vertex 0.534364 -0.308515 5.407105
      vertex 0.534364 0.308515 5.407105
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex 0.586363 -0.338537 5.407105
      vertex 0.534364 -0.308515 5.407105
      vertex 0.586363 0.338537 5.407105
    endloop
  endfacet
  facet normal -0.000000 0.000000 1.000000
    outer loop
      vertex -0.586362 -0.338537 5.521773
      vertex 0.000000 -0.617031 5.521773
      vertex -0.534364 -0.308515 5.521773
    endloop
  endfacet
  facet normal 0.000000 -0.000000 1.000000
    outer loop
      vertex 0.000000 -0.677073 5.521773
      vertex 0.000000 -0.617031 5.521773
      vertex -0.586362 -0.338537 5.521773
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex -0.586362 0.338537 5.407105
      vertex 0.000000 0.617031 5.407105
      vertex -0.534364 0.308515 5.407105
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex 0.000000 0.677073 5.407105
      vertex 0.000000 0.617031 5.407105
      vertex -0.586362 0.338537 5.407105
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex 0.586363 0.338537 5.521773
      vertex 0.000000 0.617031 5.521773
      vertex 0.534364 0.308515 5.521773
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex 0.000000 0.677073 5.521773
      vertex 0.000000 0.617031 5.521773
      vertex 0.586363 0.338537 5.521773
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex 0.000000 -0.042474 6.408817
      vertex 0.036784 0.021237 6.408817
      vertex 0.000000 0.042474 6.408817
    endloop
  endfacet
  facet normal 0.000000 -0.000000 1.000000
    outer loop
      vertex 0.036784 -0.021237 6.408817
      vertex 0.036784 0.021237 6.408817
      vertex 0.000000 -0.042474 6.408817
    endloop
  endfacet
  facet normal -0.436078 -0.755309 0.489229
    outer loop
      vertex 0.000000 -0.042474 6.408817
      vertex -0.534364 -0.308515 5.521773
      vertex 0.000000 -0.617031 5.521773
    endloop
  endfacet
  facet normal -0.436077 -0.755309 0.489229
    outer loop
      vertex -0.036784 -0.021237 6.408817
      vertex -0.534364 -0.308515 5.521773
      vertex 0.000000 -0.042474 6.408817
    endloop
  endfacet
  facet normal 0.872155 0.000000 0.489229
    outer loop
      vertex 0.036784 0.021237 6.408817
      vertex 0.534364 -0.308515 5.521773
      vertex 0.534364 0.308515 5.521773
    endloop
  endfacet
  facet normal 0.872156 -0.000000 0.489229
    outer loop
      vertex 0.036784 -0.021237 6.408817
      vertex 0.534364 -0.308515 5.521773
      vertex 0.036784 0.021237 6.408817
    endloop
  endfacet
  facet normal -0.872155 0.000000 0.489229
    outer loop
      vertex -0.036784 -0.021237 6.408817
      vertex -0.534364 0.308515 5.521773
      vertex -0.534364 -0.308515 5.521773
    endloop
  endfacet
  facet normal -0.872155 0.000000 0.489229
    outer loop
      vertex -0.036784 0.021237 6.408817
      vertex -0.534364 0.308515 5.521773
      vertex -0.036784 -0.021237 6.408817
    endloop
  endfacet
  facet normal 0.436078 -0.755309 0.489229
    outer loop
      vertex 0.036784 -0.021237 6.408817
      vertex 0.000000 -0.617031 5.521773
      vertex 0.534364 -0.308515 5.521773
    endloop
  endfacet
  facet normal 0.436077 -0.755309 0.489229
    outer loop
      vertex 0.000000 -0.042474 6.408817
      vertex 0.000000 -0.617031 5.521773
      vertex 0.036784 -0.021237 6.408817
    endloop
  endfacet
  facet normal 0.436078 0.755309 0.489229
    outer loop
      vertex 0.000000 0.042474 6.408817
      vertex 0.534364 0.308515 5.521773
      vertex 0.000000 0.617031 5.521773
    endloop
  endfacet
  facet normal 0.436078 0.755309 0.489229
    outer loop
      vertex 0.036784 0.021237 6.408817
      vertex 0.534364 0.308515 5.521773
      vertex 0.000000 0.042474 6.408817
    endloop
  endfacet
  facet normal -0.500000 -0.866025 0.000000
    outer loop
      vertex 0.000000 -0.617031 5.068672
      vertex -0.534364 -0.308515 4.730239
      vertex 0.000000 -0.617031 4.730239
    endloop
  endfacet
  facet normal -0.500000 -0.866025 -0.000000
    outer loop
      vertex -0.534364 -0.308515 5.068672
      vertex -0.534364 -0.308515 4.730239
      vertex 0.000000 -0.617031 5.068672
    endloop
  endfacet
  facet normal -0.000000 0.000000 1.000000
    outer loop
      vertex -0.036784 0.021237 6.408817
      vertex 0.000000 -0.042474 6.408817
      vertex 0.000000 0.042474 6.408817
    endloop
  endfacet
  facet normal -0.000000 0.000000 1.000000
    outer loop
      vertex -0.036784 -0.021237 6.408817
      vertex 0.000000 -0.042474 6.408817
      vertex -0.036784 0.021237 6.408817
    endloop
  endfacet
  facet normal -0.500000 0.866025 0.000000
    outer loop
      vertex -0.534364 0.308515 5.068672
      vertex 0.000000 0.617031 4.730239
      vertex -0.534364 0.308515 4.730239
    endloop
  endfacet
  facet normal -0.500000 0.866025 0.000000
    outer loop
      vertex 0.000000 0.617031 5.068672
      vertex 0.000000 0.617031 4.730239
      vertex -0.534364 0.308515 5.068672
    endloop
  endfacet
  facet normal 0.500000 0.866025 -0.000000
    outer loop
      vertex 0.000000 0.617031 5.068672
      vertex 0.534364 0.308515 4.730239
      vertex 0.000000 0.617031 4.730239
    endloop
  endfacet
  facet normal 0.500000 0.866025 0.000000
    outer loop
      vertex 0.534364 0.308515 5.068672
      vertex 0.534364 0.308515 4.730239
      vertex 0.000000 0.617031 5.068672
    endloop
  endfacet
  facet normal 0.500000 -0.866025 0.000000
    outer loop
      vertex 0.534364 -0.308515 5.068672
      vertex 0.000000 -0.617031 4.730239
      vertex 0.534364 -0.308515 4.730239
    endloop
  endfacet
  facet normal 0.500000 -0.866025 -0.000000
    outer loop
      vertex 0.000000 -0.617031 5.068672
      vertex 0.000000 -0.617031 4.730239
      vertex 0.534364 -0.308515 5.068672
    endloop
  endfacet
  facet normal -1.000000 0.000000 0.000000
    outer loop
      vertex -0.534364 -0.308515 5.068672
      vertex -0.534364 0.308515 4.730239
      vertex -0.534364 -0.308515 4.730239
    endloop
  endfacet
  facet normal -1.000000 -0.000000 -0.000000
    outer loop
      vertex -0.534364 0.308515 5.068672
      vertex -0.534364 0.308515 4.730239
      vertex -0.534364 -0.308515 5.068672
    endloop
  endfacet
  facet normal 1.000000 0.000000 0.000000
    outer loop
      vertex 0.534364 0.308515 5.068672
      vertex 0.534364 -0.308515 4.730239
      vertex 0.534364 0.308515 4.730239
    endloop
  endfacet
  facet normal 1.000000 -0.000000 0.000000
    outer loop
      vertex 0.534364 -0.308515 5.068672
      vertex 0.534364 -0.308515 4.730239
      vertex 0.534364 0.308515 5.068672
    endloop
  endfacet
  facet normal 1.000000 0.000000 0.000000
    outer loop
      vertex 0.534364 0.266919 5.110269
      vertex 0.534364 -0.308515 5.068672
      vertex 0.534364 0.308515 5.068672
    endloop
  endfacet
  facet normal 1.000000 -0.000000 0.000000
    outer loop
      vertex 0.534364 -0.266919 5.110269
      vertex 0.534364 -0.308515 5.068672
      vertex 0.534364 0.266919 5.110269
    endloop
  endfacet
  facet normal 1.000000 0.000000 -0.000000
    outer loop
      vertex 0.534364 0.266919 5.365509
      vertex 0.534364 0.308515 5.068672
      vertex 0.534364 0.308515 5.407105
    endloop
  endfacet
  facet normal 1.000000 -0.000000 -0.000000
    outer loop
      vertex 0.534364 0.266919 5.110269
      vertex 0.534364 0.308515 5.068672
      vertex 0.534364 0.266919 5.365509
    endloop
  endfacet
  facet normal 1.000000 0.000000 -0.000000
    outer loop
      vertex 0.534364 -0.266919 5.365509
      vertex 0.534364 0.308515 5.407105
      vertex 0.534364 -0.308515 5.407105
    endloop
  endfacet
  facet normal 1.000000 0.000000 -0.000000
    outer loop
      vertex 0.534364 0.266919 5.365509
      vertex 0.534364 0.308515 5.407105
      vertex 0.534364 -0.266919 5.365509
    endloop
  endfacet
  facet normal 1.000000 0.000000 -0.000000
    outer loop
      vertex 0.534364 -0.266919 5.110269
      vertex 0.534364 -0.308515 5.407105
      vertex 0.534364 -0.308515 5.068672
    endloop
  endfacet
  facet normal 1.000000 -0.000000 -0.000000
    outer loop
      vertex 0.534364 -0.266919 5.365509
      vertex 0.534364 -0.308515 5.407105
      vertex 0.534364 -0.266919 5.110269
    endloop
  endfacet
  facet normal -1.000000 0.000000 -0.000000
    outer loop
      vertex -0.534364 -0.266919 5.110269
      vertex -0.534364 0.308515 5.068672
      vertex -0.534364 -0.308515 5.068672
    endloop
  endfacet
  facet normal -1.000000 -0.000000 -0.000000
    outer loop
      vertex -0.534364 0.266919 5.110269
      vertex -0.534364 0.308515 5.068672
      vertex -0.534364 -0.266919 5.110269
    endloop
  endfacet
  facet normal -1.000000 0.000000 0.000000
    outer loop
      vertex -0.534364 -0.266919 5.365509
      vertex -0.534364 -0.308515 5.068672
      vertex -0.534364 -0.308515 5.407105
    endloop
  endfacet
  facet normal -1.000000 -0.000000 0.000000
    outer loop
      vertex -0.534364 -0.266919 5.110269
      vertex -0.534364 -0.308515 5.068672
      vertex -0.534364 -0.266919 5.365509
    endloop
  endfacet
  facet normal -1.000000 0.000000 0.000000
    outer loop
      vertex -0.534364 0.266919 5.365509
      vertex -0.534364 -0.308515 5.407105
      vertex -0.534364 0.308515 5.407105
    endloop
  endfacet
  facet normal -1.000000 0.000000 0.000000
    outer loop
      vertex -0.534364 -0.266919 5.365509
      vertex -0.534364 -0.308515 5.407105
      vertex -0.534364 0.266919 5.365509
    endloop
  endfacet
  facet normal -1.000000 0.000000 0.000000
    outer loop
      vertex -0.534364 0.266919 5.110269
      vertex -0.534364 0.308515 5.407105
      vertex -0.534364 0.308515 5.068672
    endloop
  endfacet
  facet normal -1.000000 -0.000000 0.000000
    outer loop
      vertex -0.534364 0.266919 5.365509
      vertex -0.534364 0.308515 5.407105
      vertex -0.534364 0.266919 5.110269
    endloop
  endfacet
  facet normal 0.500000 -0.866025 -0.000000
    outer loop
      vertex 0.498340 -0.329314 5.110269
      vertex 0.000000 -0.617031 5.068672
      vertex 0.534364 -0.308515 5.068672
    endloop
  endfacet
  facet normal 0.500000 -0.866025 0.000000
    outer loop
      vertex 0.036024 -0.596232 5.110269
      vertex 0.000000 -0.617031 5.068672
      vertex 0.498340 -0.329314 5.110269
    endloop
  endfacet
  facet normal 0.500000 -0.866025 -0.000000
    outer loop
      vertex 0.498340 -0.329314 5.365509
      vertex 0.534364 -0.308515 5.068672
      vertex 0.534364 -0.308515 5.407105
    endloop
  endfacet
  facet normal 0.500000 -0.866025 -0.000000
    outer loop
      vertex 0.498340 -0.329314 5.110269
      vertex 0.534364 -0.308515 5.068672
      vertex 0.498340 -0.329314 5.365509
    endloop
  endfacet
  facet normal 0.500000 -0.866025 -0.000000
    outer loop
      vertex 0.036024 -0.596232 5.365509
      vertex 0.534364 -0.308515 5.407105
      vertex 0.000000 -0.617031 5.407105
    endloop
  endfacet
  facet normal 0.500000 -0.866025 0.000000
    outer loop
      vertex 0.498340 -0.329314 5.365509
      vertex 0.534364 -0.308515 5.407105
      vertex 0.036024 -0.596232 5.365509
    endloop
  endfacet
  facet normal 0.500000 -0.866025 -0.000000
    outer loop
      vertex 0.036024 -0.596232 5.110269
      vertex 0.000000 -0.617031 5.407105
      vertex 0.000000 -0.617031 5.068672
    endloop
  endfacet
  facet normal 0.500000 -0.866025 -0.000000
    outer loop
      vertex 0.036024 -0.596232 5.365509
      vertex 0.000000 -0.617031 5.407105
      vertex 0.036024 -0.596232 5.110269
    endloop
  endfacet
  facet normal 0.500000 0.866025 0.000000
    outer loop
      vertex 0.036024 0.596232 5.110269
      vertex 0.534364 0.308515 5.068672
      vertex 0.000000 0.617031 5.068672
    endloop
  endfacet
  facet normal 0.500000 0.866025 -0.000000
    outer loop
      vertex 0.498340 0.329314 5.110269
      vertex 0.534364 0.308515 5.068672
      vertex 0.036024 0.596232 5.110269
    endloop
  endfacet
  facet normal 0.500000 0.866025 -0.000000
    outer loop
      vertex 0.036024 0.596232 5.365509
      vertex 0.000000 0.617031 5.068672
      vertex 0.000000 0.617031 5.407105
    endloop
  endfacet
  facet normal 0.500000 0.866025 -0.000000
    outer loop
      vertex 0.036024 0.596232 5.110269
      vertex 0.000000 0.617031 5.068672
      vertex 0.036024 0.596232 5.365509
    endloop
  endfacet
  facet normal 0.500000 0.866025 0.000000
    outer loop
      vertex 0.498340 0.329314 5.365509
      vertex 0.000000 0.617031 5.407105
      vertex 0.534364 0.308515 5.407105
    endloop
  endfacet
  facet normal 0.500000 0.866025 -0.000000
    outer loop
      vertex 0.036024 0.596232 5.365509
      vertex 0.000000 0.617031 5.407105
      vertex 0.498340 0.329314 5.365509
    endloop
  endfacet
  facet normal 0.500000 0.866025 -0.000000
    outer loop
      vertex 0.498340 0.329314 5.110269
      vertex 0.534364 0.308515 5.407105
      vertex 0.534364 0.308515 5.068672
    endloop
  endfacet
  facet normal 0.500000 0.866025 -0.000000
    outer loop
      vertex 0.498340 0.329314 5.365509
      vertex 0.534364 0.308515 5.407105
      vertex 0.498340 0.329314 5.110269
    endloop
  endfacet
  facet normal -0.500000 0.866025 -0.000000
    outer loop
      vertex -0.498340 0.329314 5.110269
      vertex 0.000000 0.617031 5.068672
      vertex -0.534364 0.308515 5.068672
    endloop
  endfacet
  facet normal -0.500000 0.866026 0.000000
    outer loop
      vertex -0.036024 0.596232 5.110269
      vertex 0.000000 0.617031 5.068672
      vertex -0.498340 0.329314 5.110269
    endloop
  endfacet
  facet normal -0.500000 0.866025 0.000000
    outer loop
      vertex -0.498340 0.329314 5.365509
      vertex -0.534364 0.308515 5.068672
      vertex -0.534364 0.308515 5.407105
    endloop
  endfacet
  facet normal -0.500000 0.866025 0.000000
    outer loop
      vertex -0.498340 0.329314 5.110269
      vertex -0.534364 0.308515 5.068672
      vertex -0.498340 0.329314 5.365509
    endloop
  endfacet
  facet normal -0.500000 0.866025 -0.000000
    outer loop
      vertex -0.036024 0.596232 5.365509
      vertex -0.534364 0.308515 5.407105
      vertex 0.000000 0.617031 5.407105
    endloop
  endfacet
  facet normal -0.500000 0.866025 0.000000
    outer loop
      vertex -0.498340 0.329314 5.365509
      vertex -0.534364 0.308515 5.407105
      vertex -0.036024 0.596232 5.365509
    endloop
  endfacet
  facet normal -0.500000 0.866025 0.000000
    outer loop
      vertex -0.036024 0.596232 5.110269
      vertex 0.000000 0.617031 5.407105
      vertex 0.000000 0.617031 5.068672
    endloop
  endfacet
  facet normal -0.500000 0.866025 0.000000
    outer loop
      vertex -0.036024 0.596232 5.365509
      vertex 0.000000 0.617031 5.407105
      vertex -0.036024 0.596232 5.110269
    endloop
  endfacet
  facet normal -0.500000 -0.866025 0.000000
    outer loop
      vertex -0.036024 -0.596232 5.110269
      vertex -0.534364 -0.308515 5.068672
      vertex 0.000000 -0.617031 5.068672
    endloop
  endfacet
  facet normal -0.500000 -0.866026 -0.000000
    outer loop
      vertex -0.498340 -0.329314 5.110269
      vertex -0.534364 -0.308515 5.068672
      vertex -0.036024 -0.596232 5.110269
    endloop
  endfacet
  facet normal -0.500000 -0.866025 0.000000
    outer loop
      vertex -0.036024 -0.596232 5.365509
      vertex 0.000000 -0.617031 5.068672
      vertex 0.000000 -0.617031 5.407105
    endloop
  endfacet
  facet normal -0.500000 -0.866025 0.000000
    outer loop
      vertex -0.036024 -0.596232 5.110269
      vertex 0.000000 -0.617031 5.068672
      vertex -0.036024 -0.596232 5.365509
    endloop
  endfacet
  facet normal -0.500000 -0.866025 0.000000
    outer loop
      vertex -0.498340 -0.329314 5.365509
      vertex 0.000000 -0.617031 5.407105
      vertex -0.534364 -0.308515 5.407105
    endloop
  endfacet
  facet normal -0.500000 -0.866025 -0.000000
    outer loop
      vertex -0.036024 -0.596232 5.365509
      vertex 0.000000 -0.617031 5.407105
      vertex -0.498340 -0.329314 5.365509
    endloop
  endfacet
  facet normal -0.500000 -0.866025 0.000000
    outer loop
      vertex -0.498340 -0.329314 5.110269
      vertex -0.534364 -0.308515 5.407105
      vertex -0.534364 -0.308515 5.068672
    endloop
  endfacet
  facet normal -0.500000 -0.866025 0.000000
    outer loop
      vertex -0.498340 -0.329314 5.365509
      vertex -0.534364 -0.308515 5.407105
      vertex -0.498340 -0.329314 5.110269
    endloop
  endfacet
  facet normal 1.000000 0.000000 -0.000000
    outer loop
      vertex 0.501749 0.250627 5.365509
      vertex 0.501749 -0.250627 5.110269
      vertex 0.501749 0.250627 5.110269
    endloop
  endfacet
  facet normal 1.000000 0.000000 -0.000000
    outer loop
      vertex 0.501749 -0.250627 5.365509
      vertex 0.501749 -0.250627 5.110269
      vertex 0.501749 0.250627 5.365509
    endloop
  endfacet
  facet normal -1.000000 0.000000 0.000000
    outer loop
      vertex -0.501749 -0.250627 5.365509
      vertex -0.501749 0.250627 5.110269
      vertex -0.501749 -0.250627 5.110269
    endloop
  endfacet
  facet normal -1.000000 0.000000 0.000000
    outer loop
      vertex -0.501749 0.250627 5.365509
      vertex -0.501749 0.250627 5.110269
      vertex -0.501749 -0.250627 5.365509
    endloop
  endfacet
  facet normal 0.500000 -0.866025 -0.000000
    outer loop
      vertex 0.467924 -0.309214 5.365509
      vertex 0.033825 -0.559841 5.110269
      vertex 0.467924 -0.309214 5.110269
    endloop
  endfacet
  facet normal 0.500000 -0.866025 -0.000000
    outer loop
      vertex 0.033825 -0.559841 5.365509
      vertex 0.033825 -0.559841 5.110269
      vertex 0.467924 -0.309214 5.365509
    endloop
  endfacet
  facet normal 0.500000 0.866025 -0.000000
    outer loop
      vertex 0.033825 0.559841 5.365509
      vertex 0.467924 0.309214 5.110269
      vertex 0.033825 0.559841 5.110269
    endloop
  endfacet
  facet normal 0.500000 0.866025 -0.000000
    outer loop
      vertex 0.467924 0.309214 5.365509
      vertex 0.467924 0.309214 5.110269
      vertex 0.033825 0.559841 5.365509
    endloop
  endfacet
  facet normal -0.500000 0.866025 0.000000
    outer loop
      vertex -0.467924 0.309214 5.365509
      vertex -0.033825 0.559841 5.110269
      vertex -0.467924 0.309214 5.110269
    endloop
  endfacet
  facet normal -0.500000 0.866025 0.000000
    outer loop
      vertex -0.033825 0.559841 5.365509
      vertex -0.033825 0.559841 5.110269
      vertex -0.467924 0.309214 5.365509
    endloop
  endfacet
  facet normal -0.500000 -0.866025 0.000000
    outer loop
      vertex -0.033825 -0.559841 5.365509
      vertex -0.467924 -0.309214 5.110269
      vertex -0.033825 -0.559841 5.110269
    endloop
  endfacet
  facet normal -0.500000 -0.866025 0.000000
    outer loop
      vertex -0.467924 -0.309214 5.365509
      vertex -0.467924 -0.309214 5.110269
      vertex -0.033825 -0.559841 5.365509
    endloop
  endfacet
  facet normal 0.998180 0.060309 -0.000000
    outer loop
      vertex 0.033825 -0.559841 5.110269
      vertex 0.036024 -0.596232 5.365509
      vertex 0.036024 -0.596232 5.110269
    endloop
  endfacet
  facet normal 0.998180 0.060309 -0.000000
    outer loop
      vertex 0.033825 -0.559841 5.365509
      vertex 0.036024 -0.596232 5.365509
      vertex 0.033825 -0.559841 5.110269
    endloop
  endfacet
  facet normal 0.000000 -0.000000 1.000000
    outer loop
      vertex -0.467924 0.309214 5.110269
      vertex -0.036024 0.596232 5.110269
      vertex -0.498340 0.329314 5.110269
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex -0.033825 0.559841 5.110269
      vertex -0.036024 0.596232 5.110269
      vertex -0.467924 0.309214 5.110269
    endloop
  endfacet
  facet normal -0.446860 0.894604 0.000000
    outer loop
      vertex -0.501749 -0.250627 5.365509
      vertex -0.534364 -0.266919 5.110269
      vertex -0.534364 -0.266919 5.365509
    endloop
  endfacet
  facet normal -0.446860 0.894604 0.000000
    outer loop
      vertex -0.501749 -0.250627 5.110269
      vertex -0.534364 -0.266919 5.110269
      vertex -0.501749 -0.250627 5.365509
    endloop
  endfacet
  facet normal -0.551319 0.834295 0.000000
    outer loop
      vertex 0.467924 0.309214 5.110269
      vertex 0.498340 0.329314 5.365509
      vertex 0.498340 0.329314 5.110269
    endloop
  endfacet
  facet normal -0.551319 0.834295 0.000000
    outer loop
      vertex 0.467924 0.309214 5.365509
      vertex 0.498340 0.329314 5.365509
      vertex 0.467924 0.309214 5.110269
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex -0.033825 -0.559841 5.110269
      vertex -0.498340 -0.329314 5.110269
      vertex -0.036024 -0.596232 5.110269
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex -0.467924 -0.309214 5.110269
      vertex -0.498340 -0.329314 5.110269
      vertex -0.033825 -0.559841 5.110269
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex 0.501749 -0.250627 5.365509
      vertex 0.534364 0.266919 5.365509
      vertex 0.534364 -0.266919 5.365509
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex 0.501749 0.250627 5.365509
      vertex 0.534364 0.266919 5.365509
      vertex 0.501749 -0.250627 5.365509
    endloop
  endfacet
  facet normal -0.551319 -0.834295 0.000000
    outer loop
      vertex 0.467924 -0.309214 5.365509
      vertex 0.498340 -0.329314 5.110269
      vertex 0.498340 -0.329314 5.365509
    endloop
  endfacet
  facet normal -0.551319 -0.834295 0.000000
    outer loop
      vertex 0.467924 -0.309214 5.110269
      vertex 0.498340 -0.329314 5.110269
      vertex 0.467924 -0.309214 5.365509
    endloop
  endfacet
  facet normal -0.998180 -0.060309 0.000000
    outer loop
      vertex -0.033825 0.559841 5.110269
      vertex -0.036024 0.596232 5.365509
      vertex -0.036024 0.596232 5.110269
    endloop
  endfacet
  facet normal -0.998180 -0.060309 0.000000
    outer loop
      vertex -0.033825 0.559841 5.365509
      vertex -0.036024 0.596232 5.365509
      vertex -0.033825 0.559841 5.110269
    endloop
  endfacet
  facet normal -0.000000 0.000000 -1.000000
    outer loop
      vertex -0.501749 0.250627 5.365509
      vertex -0.534364 -0.266919 5.365509
      vertex -0.534364 0.266919 5.365509
    endloop
  endfacet
  facet normal -0.000000 0.000000 -1.000000
    outer loop
      vertex -0.501749 -0.250627 5.365509
      vertex -0.534364 -0.266919 5.365509
      vertex -0.501749 0.250627 5.365509
    endloop
  endfacet
  facet normal 0.998180 -0.060309 -0.000000
    outer loop
      vertex 0.033825 0.559841 5.365509
      vertex 0.036024 0.596232 5.110269
      vertex 0.036024 0.596232 5.365509
    endloop
  endfacet
  facet normal 0.998180 -0.060309 -0.000000
    outer loop
      vertex 0.033825 0.559841 5.110269
      vertex 0.036024 0.596232 5.110269
      vertex 0.033825 0.559841 5.365509
    endloop
  endfacet
  facet normal 0.551319 -0.834295 -0.000000
    outer loop
      vertex -0.467924 -0.309214 5.110269
      vertex -0.498340 -0.329314 5.365509
      vertex -0.498340 -0.329314 5.110269
    endloop
  endfacet
  facet normal 0.551319 -0.834295 -0.000000
    outer loop
      vertex -0.467924 -0.309214 5.365509
      vertex -0.498340 -0.329314 5.365509
      vertex -0.467924 -0.309214 5.110269
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex 0.033825 -0.559841 5.365509
      vertex 0.498340 -0.329314 5.365509
      vertex 0.036024 -0.596232 5.365509
    endloop
  endfacet
  facet normal 0.000000 -0.000000 -1.000000
    outer loop
      vertex 0.467924 -0.309214 5.365509
      vertex 0.498340 -0.329314 5.365509
      vertex 0.033825 -0.559841 5.365509
    endloop
  endfacet
  facet normal 0.551319 0.834295 -0.000000
    outer loop
      vertex -0.467924 0.309214 5.365509
      vertex -0.498340 0.329314 5.110269
      vertex -0.498340 0.329314 5.365509
    endloop
  endfacet
  facet normal 0.551319 0.834295 -0.000000
    outer loop
      vertex -0.467924 0.309214 5.110269
      vertex -0.498340 0.329314 5.110269
      vertex -0.467924 0.309214 5.365509
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex 0.467924 0.309214 5.365509
      vertex 0.036024 0.596232 5.365509
      vertex 0.498340 0.329314 5.365509
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex 0.033825 0.559841 5.365509
      vertex 0.036024 0.596232 5.365509
      vertex 0.467924 0.309214 5.365509
    endloop
  endfacet
  facet normal -0.998180 0.060309 0.000000
    outer loop
      vertex -0.033825 -0.559841 5.365509
      vertex -0.036024 -0.596232 5.110269
      vertex -0.036024 -0.596232 5.365509
    endloop
  endfacet
  facet normal -0.998180 0.060309 0.000000
    outer loop
      vertex -0.033825 -0.559841 5.110269
      vertex -0.036024 -0.596232 5.110269
      vertex -0.033825 -0.559841 5.365509
    endloop
  endfacet
  facet normal -0.000000 0.000000 -1.000000
    outer loop
      vertex -0.033825 0.559841 5.365509
      vertex -0.498340 0.329314 5.365509
      vertex -0.036024 0.596232 5.365509
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex -0.467924 0.309214 5.365509
      vertex -0.498340 0.329314 5.365509
      vertex -0.033825 0.559841 5.365509
    endloop
  endfacet
  facet normal 0.000000 -0.000000 -1.000000
    outer loop
      vertex -0.467924 -0.309214 5.365509
      vertex -0.036024 -0.596232 5.365509
      vertex -0.498340 -0.329314 5.365509
    endloop
  endfacet
  facet normal -0.000000 0.000000 -1.000000
    outer loop
      vertex -0.033825 -0.559841 5.365509
      vertex -0.036024 -0.596232 5.365509
      vertex -0.467924 -0.309214 5.365509
    endloop
  endfacet
  facet normal -0.000000 0.000000 1.000000
    outer loop
      vertex 0.501749 0.250627 5.110269
      vertex 0.534364 -0.266919 5.110269
      vertex 0.534364 0.266919 5.110269
    endloop
  endfacet
  facet normal -0.000000 0.000000 1.000000
    outer loop
      vertex 0.501749 -0.250627 5.110269
      vertex 0.534364 -0.266919 5.110269
      vertex 0.501749 0.250627 5.110269
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex 0.000000 0.897601 4.730239
      vertex -0.534364 0.308515 4.730239
      vertex 0.000000 0.617031 4.730239
    endloop
  endfacet
  facet normal -0.000000 0.000000 1.000000
    outer loop
      vertex -0.777345 0.448801 4.730239
      vertex -0.534364 0.308515 4.730239
      vertex 0.000000 0.897601 4.730239
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex 0.777345 -0.448801 4.730239
      vertex 0.534364 0.308515 4.730239
      vertex 0.534364 -0.308515 4.730239
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex 0.777345 0.448801 4.730239
      vertex 0.534364 0.308515 4.730239
      vertex 0.777345 -0.448801 4.730239
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex 0.000000 -0.897601 4.730239
      vertex 0.534364 -0.308515 4.730239
      vertex 0.000000 -0.617031 4.730239
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex 0.777345 -0.448801 4.730239
      vertex 0.534364 -0.308515 4.730239
      vertex 0.000000 -0.897601 4.730239
    endloop
  endfacet
  facet normal -0.000000 0.000000 1.000000
    outer loop
      vertex -0.777345 -0.448801 4.730239
      vertex 0.000000 -0.617031 4.730239
      vertex -0.534364 -0.308515 4.730239
    endloop
  endfacet
  facet normal 0.000000 -0.000000 1.000000
    outer loop
      vertex 0.000000 -0.897601 4.730239
      vertex 0.000000 -0.617031 4.730239
      vertex -0.777345 -0.448801 4.730239
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex 0.777345 0.448801 4.730239
      vertex 0.000000 0.617031 4.730239
      vertex 0.534364 0.308515 4.730239
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex 0.000000 0.897601 4.730239
      vertex 0.000000 0.617031 4.730239
      vertex 0.777345 0.448801 4.730239
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex -0.777345 0.448801 4.730239
      vertex -0.534364 -0.308515 4.730239
      vertex -0.534364 0.308515 4.730239
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex -0.777345 -0.448801 4.730239
      vertex -0.534364 -0.308515 4.730239
      vertex -0.777345 0.448801 4.730239
    endloop
  endfacet
  facet normal -0.497142 0.861075 0.106770
    outer loop
      vertex 0.000000 0.890675 2.411679
      vertex -0.830593 0.479543 1.859960
      vertex -0.771347 0.445338 2.411679
    endloop
  endfacet
  facet normal -0.497142 0.861075 0.106770
    outer loop
      vertex 0.000000 0.959086 1.859960
      vertex -0.830593 0.479543 1.859960
      vertex 0.000000 0.890675 2.411679
    endloop
  endfacet
  facet normal -0.497142 0.861075 0.106770
    outer loop
      vertex 0.000000 0.822264 2.963397
      vertex -0.771347 0.445338 2.411679
      vertex -0.712102 0.411132 2.963397
    endloop
  endfacet
  facet normal -0.497142 0.861075 0.106770
    outer loop
      vertex 0.000000 0.890675 2.411679
      vertex -0.771347 0.445338 2.411679
      vertex 0.000000 0.822264 2.963397
    endloop
  endfacet
  facet normal -0.497142 0.861075 0.106770
    outer loop
      vertex 0.000000 0.753853 3.515116
      vertex -0.712102 0.411132 2.963397
      vertex -0.652856 0.376926 3.515116
    endloop
  endfacet
  facet normal -0.497142 0.861075 0.106770
    outer loop
      vertex 0.000000 0.822264 2.963397
      vertex -0.712102 0.411132 2.963397
      vertex 0.000000 0.753853 3.515116
    endloop
  endfacet
  facet normal -0.497142 0.861075 0.106770
    outer loop
      vertex 0.000000 0.685442 4.066834
      vertex -0.652856 0.376926 3.515116
      vertex -0.593610 0.342721 4.066834
    endloop
  endfacet
  facet normal -0.497142 0.861075 0.106770
    outer loop
      vertex 0.000000 0.753853 3.515116
      vertex -0.652856 0.376926 3.515116
      vertex 0.000000 0.685442 4.066834
    endloop
  endfacet
  facet normal -0.994284 0.000000 0.106770
    outer loop
      vertex -0.771347 0.445338 2.411679
      vertex -0.830593 -0.479543 1.859960
      vertex -0.771347 -0.445338 2.411679
    endloop
  endfacet
  facet normal -0.994284 0.000000 0.106770
    outer loop
      vertex -0.830593 0.479543 1.859960
      vertex -0.830593 -0.479543 1.859960
      vertex -0.771347 0.445338 2.411679
    endloop
  endfacet
  facet normal -0.994284 0.000000 0.106770
    outer loop
      vertex -0.712102 0.411132 2.963397
      vertex -0.771347 -0.445338 2.411679
      vertex -0.712102 -0.411132 2.963397
    endloop
  endfacet
  facet normal -0.994284 0.000000 0.106770
    outer loop
      vertex -0.771347 0.445338 2.411679
      vertex -0.771347 -0.445338 2.411679
      vertex -0.712102 0.411132 2.963397
    endloop
  endfacet
  facet normal -0.994284 0.000000 0.106770
    outer loop
      vertex -0.652856 0.376926 3.515116
      vertex -0.712102 -0.411132 2.963397
      vertex -0.652856 -0.376926 3.515116
    endloop
  endfacet
  facet normal -0.994284 0.000000 0.106770
    outer loop
      vertex -0.712102 0.411132 2.963397
      vertex -0.712102 -0.411132 2.963397
      vertex -0.652856 0.376926 3.515116
    endloop
  endfacet
  facet normal -0.994284 0.000000 0.106770
    outer loop
      vertex -0.593610 0.342721 4.066834
      vertex -0.652856 -0.376926 3.515116
      vertex -0.593610 -0.342721 4.066834
    endloop
  endfacet
  facet normal -0.994284 0.000000 0.106770
    outer loop
      vertex -0.652856 0.376926 3.515116
      vertex -0.652856 -0.376926 3.515116
      vertex -0.593610 0.342721 4.066834
    endloop
  endfacet
  facet normal -0.497142 -0.861075 0.106770
    outer loop
      vertex -0.771347 -0.445338 2.411679
      vertex 0.000000 -0.959086 1.859960
      vertex 0.000000 -0.890675 2.411679
    endloop
  endfacet
  facet normal -0.497142 -0.861075 0.106770
    outer loop
      vertex -0.830593 -0.479543 1.859960
      vertex 0.000000 -0.959086 1.859960
      vertex -0.771347 -0.445338 2.411679
    endloop
  endfacet
  facet normal -0.497142 -0.861075 0.106770
    outer loop
      vertex -0.712102 -0.411132 2.963397
      vertex 0.000000 -0.890675 2.411679
      vertex 0.000000 -0.822264 2.963397
    endloop
  endfacet
  facet normal -0.497142 -0.861075 0.106770
    outer loop
      vertex -0.771347 -0.445338 2.411679
      vertex 0.000000 -0.890675 2.411679
      vertex -0.712102 -0.411132 2.963397
    endloop
  endfacet
  facet normal -0.497142 -0.861075 0.106770
    outer loop
      vertex -0.652856 -0.376926 3.515116
      vertex 0.000000 -0.822264 2.963397
      vertex 0.000000 -0.753853 3.515116
    endloop
  endfacet
  facet normal -0.497142 -0.861075 0.106770
    outer loop
      vertex -0.712102 -0.411132 2.963397
      vertex 0.000000 -0.822264 2.963397
      vertex -0.652856 -0.376926 3.515116
    endloop
  endfacet
  facet normal -0.497142 -0.861075 0.106770
    outer loop
      vertex -0.593610 -0.342721 4.066834
      vertex 0.000000 -0.753853 3.515116
      vertex 0.000000 -0.685442 4.066834
    endloop
  endfacet
  facet normal -0.497142 -0.861075 0.106770
    outer loop
      vertex -0.652856 -0.376926 3.515116
      vertex 0.000000 -0.753853 3.515116
      vertex -0.593610 -0.342721 4.066834
    endloop
  endfacet
  facet normal 0.497142 -0.861075 0.106770
    outer loop
      vertex 0.000000 -0.890675 2.411679
      vertex 0.830593 -0.479543 1.859960
      vertex 0.771347 -0.445338 2.411679
    endloop
  endfacet
  facet normal 0.497142 -0.861075 0.106770
    outer loop
      vertex 0.000000 -0.959086 1.859960
      vertex 0.830593 -0.479543 1.859960
      vertex 0.000000 -0.890675 2.411679
    endloop
  endfacet
  facet normal 0.497142 -0.861075 0.106770
    outer loop
      vertex 0.000000 -0.822264 2.963397
      vertex 0.771347 -0.445338 2.411679
      vertex 0.712102 -0.411132 2.963397
    endloop
  endfacet
  facet normal 0.497142 -0.861075 0.106770
    outer loop
      vertex 0.000000 -0.890675 2.411679
      vertex 0.771347 -0.445338 2.411679
      vertex 0.000000 -0.822264 2.963397
    endloop
  endfacet
  facet normal 0.497142 -0.861075 0.106770
    outer loop
      vertex 0.000000 -0.753853 3.515116
      vertex 0.712102 -0.411132 2.963397
      vertex 0.652856 -0.376926 3.515116
    endloop
  endfacet
  facet normal 0.497142 -0.861075 0.106770
    outer loop
      vertex 0.000000 -0.822264 2.963397
      vertex 0.712102 -0.411132 2.963397
      vertex 0.000000 -0.753853 3.515116
    endloop
  endfacet
  facet normal 0.497142 -0.861075 0.106770
    outer loop
      vertex 0.000000 -0.685442 4.066834
      vertex 0.652856 -0.376926 3.515116
      vertex 0.593610 -0.342721 4.066834
    endloop
  endfacet
  facet normal 0.497142 -0.861075 0.106770
    outer loop
      vertex 0.000000 -0.753853 3.515116
      vertex 0.652856 -0.376926 3.515116
      vertex 0.000000 -0.685442 4.066834
    endloop
  endfacet
  facet normal 0.994284 -0.000000 0.106770
    outer loop
      vertex 0.771347 -0.445338 2.411679
      vertex 0.830593 0.479543 1.859960
      vertex 0.771347 0.445338 2.411679
    endloop
  endfacet
  facet normal 0.994284 -0.000000 0.106770
    outer loop
      vertex 0.830593 -0.479543 1.859960
      vertex 0.830593 0.479543 1.859960
      vertex 0.771347 -0.445338 2.411679
    endloop
  endfacet
  facet normal 0.994284 -0.000000 0.106770
    outer loop
      vertex 0.712102 -0.411132 2.963397
      vertex 0.771347 0.445338 2.411679
      vertex 0.712102 0.411132 2.963397
    endloop
  endfacet
  facet normal 0.994284 -0.000000 0.106770
    outer loop
      vertex 0.771347 -0.445338 2.411679
      vertex 0.771347 0.445338 2.411679
      vertex 0.712102 -0.411132 2.963397
    endloop
  endfacet
  facet normal 0.994284 -0.000000 0.106770
    outer loop
      vertex 0.652856 -0.376926 3.515116
      vertex 0.712102 0.411132 2.963397
      vertex 0.652856 0.376926 3.515116
    endloop
  endfacet
  facet normal 0.994284 -0.000000 0.106770
    outer loop
      vertex 0.712102 -0.411132 2.963397
      vertex 0.712102 0.411132 2.963397
      vertex 0.652856 -0.376926 3.515116
    endloop
  endfacet
  facet normal 0.994284 -0.000000 0.106770
    outer loop
      vertex 0.593610 -0.342721 4.066834
      vertex 0.652856 0.376926 3.515116
      vertex 0.593610 0.342721 4.066834
    endloop
  endfacet
  facet normal 0.994284 -0.000000 0.106770
    outer loop
      vertex 0.652856 -0.376926 3.515116
      vertex 0.652856 0.376926 3.515116
      vertex 0.593610 -0.342721 4.066834
    endloop
  endfacet
  facet normal 0.497142 0.861075 0.106770
    outer loop
      vertex 0.771347 0.445338 2.411679
      vertex 0.000000 0.959086 1.859960
      vertex 0.000000 0.890675 2.411679
    endloop
  endfacet
  facet normal 0.497142 0.861075 0.106770
    outer loop
      vertex 0.830593 0.479543 1.859960
      vertex 0.000000 0.959086 1.859960
      vertex 0.771347 0.445338 2.411679
    endloop
  endfacet
  facet normal -0.861100 0.504742 -0.061175
    outer loop
      vertex 0.582265 0.445053 2.951558
      vertex 0.554207 0.449865 3.386209
      vertex 0.600462 0.476571 2.955466
    endloop
  endfacet
  facet normal -0.861100 0.504742 -0.061175
    outer loop
      vertex 0.536010 0.418347 3.382301
      vertex 0.554207 0.449865 3.386209
      vertex 0.582265 0.445053 2.951558
    endloop
  endfacet
  facet normal -0.053385 -0.092467 0.994284
    outer loop
      vertex 0.094295 0.778226 2.536677
      vertex 0.645013 0.502293 2.540585
      vertex 0.112492 0.809744 2.540586
    endloop
  endfacet
  facet normal -0.053385 -0.092467 0.994284
    outer loop
      vertex 0.626816 0.470775 2.536677
      vertex 0.645013 0.502293 2.540585
      vertex 0.094295 0.778226 2.536677
    endloop
  endfacet
  facet normal 0.497142 0.861075 0.106770
    outer loop
      vertex 0.593610 0.342721 4.066834
      vertex 0.000000 0.753853 3.515116
      vertex 0.000000 0.685442 4.066834
    endloop
  endfacet
  facet normal 0.497142 0.861075 0.106770
    outer loop
      vertex 0.652856 0.376926 3.515116
      vertex 0.000000 0.753853 3.515116
      vertex 0.593610 0.342721 4.066834
    endloop
  endfacet
  facet normal 0.994284 0.000000 0.106770
    outer loop
      vertex 0.534364 0.308515 4.618553
      vertex 0.545041 -0.214490 4.519125
      vertex 0.545041 0.214490 4.519125
    endloop
  endfacet
  facet normal 0.994284 -0.000000 0.106770
    outer loop
      vertex 0.534364 -0.308515 4.618553
      vertex 0.545041 -0.214490 4.519125
      vertex 0.534364 0.308515 4.618553
    endloop
  endfacet
  facet normal 0.994284 -0.000001 0.106770
    outer loop
      vertex 0.593610 0.342721 4.066834
      vertex 0.545041 0.214490 4.519125
      vertex 0.582933 0.236367 4.166263
    endloop
  endfacet
  facet normal 0.994284 -0.000000 0.106770
    outer loop
      vertex 0.534364 0.308515 4.618553
      vertex 0.545041 0.214490 4.519125
      vertex 0.593610 0.342721 4.066834
    endloop
  endfacet
  facet normal 0.994284 -0.000000 0.106770
    outer loop
      vertex 0.534364 -0.308515 4.618553
      vertex 0.582933 -0.236367 4.166263
      vertex 0.545041 -0.214490 4.519125
    endloop
  endfacet
  facet normal 0.994284 0.000000 0.106770
    outer loop
      vertex 0.593610 -0.342721 4.066834
      vertex 0.582933 -0.236367 4.166263
      vertex 0.534364 -0.308515 4.618553
    endloop
  endfacet
  facet normal 0.994284 0.000000 0.106771
    outer loop
      vertex 0.593610 -0.342721 4.066834
      vertex 0.582933 0.236367 4.166263
      vertex 0.582933 -0.236367 4.166263
    endloop
  endfacet
  facet normal 0.994284 0.000000 0.106771
    outer loop
      vertex 0.593610 0.342721 4.066834
      vertex 0.582933 0.236367 4.166263
      vertex 0.593610 -0.342721 4.066834
    endloop
  endfacet
  facet normal 0.106764 0.000000 -0.994284
    outer loop
      vertex 0.600094 0.167477 4.474749
      vertex 0.550380 -0.167477 4.469410
      vertex 0.550380 0.167477 4.469410
    endloop
  endfacet
  facet normal 0.106764 0.000000 -0.994284
    outer loop
      vertex 0.600094 -0.167477 4.474749
      vertex 0.550380 -0.167477 4.469410
      vertex 0.600094 0.167477 4.474749
    endloop
  endfacet
  facet normal 0.006569 0.998105 -0.061175
    outer loop
      vertex 0.600094 -0.167477 4.474749
      vertex 0.577594 -0.183190 4.215977
      vertex 0.550380 -0.167477 4.469410
    endloop
  endfacet
  facet normal 0.006569 0.998105 -0.061175
    outer loop
      vertex 0.627309 -0.183190 4.221315
      vertex 0.577594 -0.183190 4.215977
      vertex 0.600094 -0.167477 4.474749
    endloop
  endfacet
  facet normal -0.006569 0.998105 0.061175
    outer loop
      vertex 0.594755 0.214490 4.524463
      vertex 0.582933 0.236367 4.166263
      vertex 0.545041 0.214490 4.519125
    endloop
  endfacet
  facet normal -0.006569 0.998105 0.061175
    outer loop
      vertex 0.632647 0.236367 4.171601
      vertex 0.582933 0.236367 4.166263
      vertex 0.594755 0.214490 4.524463
    endloop
  endfacet
  facet normal 0.106773 0.000000 -0.994283
    outer loop
      vertex 0.632647 0.236367 4.171601
      vertex 0.582933 -0.236367 4.166263
      vertex 0.582933 0.236367 4.166263
    endloop
  endfacet
  facet normal 0.106773 0.000000 -0.994283
    outer loop
      vertex 0.632647 -0.236367 4.171601
      vertex 0.582933 -0.236367 4.166263
      vertex 0.632647 0.236367 4.171601
    endloop
  endfacet
  facet normal 0.994284 -0.000000 0.106770
    outer loop
      vertex 0.500666 -0.167477 4.464072
      vertex 0.527880 0.183190 4.210638
      vertex 0.500666 0.167477 4.464072
    endloop
  endfacet
  facet normal 0.994284 -0.000000 0.106770
    outer loop
      vertex 0.527880 -0.183190 4.210638
      vertex 0.527880 0.183190 4.210638
      vertex 0.500666 -0.167477 4.464072
    endloop
  endfacet
  facet normal 0.106773 0.000000 -0.994283
    outer loop
      vertex 0.500666 -0.167477 4.464072
      vertex 0.550380 0.167477 4.469410
      vertex 0.550380 -0.167477 4.469410
    endloop
  endfacet
  facet normal 0.106773 0.000000 -0.994283
    outer loop
      vertex 0.500666 0.167477 4.464072
      vertex 0.550380 0.167477 4.469410
      vertex 0.500666 -0.167477 4.464072
    endloop
  endfacet
  facet normal -0.106773 0.000000 0.994283
    outer loop
      vertex 0.527880 0.183190 4.210638
      vertex 0.577594 -0.183190 4.215977
      vertex 0.577594 0.183190 4.215977
    endloop
  endfacet
  facet normal -0.106773 0.000000 0.994283
    outer loop
      vertex 0.527880 -0.183190 4.210638
      vertex 0.577594 -0.183190 4.215977
      vertex 0.527880 0.183190 4.210638
    endloop
  endfacet
  facet normal 0.006569 -0.998105 -0.061175
    outer loop
      vertex 0.500666 0.167477 4.464072
      vertex 0.577594 0.183190 4.215977
      vertex 0.550380 0.167477 4.469410
    endloop
  endfacet
  facet normal 0.006569 -0.998105 -0.061175
    outer loop
      vertex 0.527880 0.183190 4.210638
      vertex 0.577594 0.183190 4.215977
      vertex 0.500666 0.167477 4.464072
    endloop
  endfacet
  facet normal 0.994284 0.000000 0.106769
    outer loop
      vertex 0.594755 0.214490 4.524463
      vertex 0.600094 -0.167477 4.474749
      vertex 0.600094 0.167477 4.474749
    endloop
  endfacet
  facet normal 0.994284 -0.000000 0.106769
    outer loop
      vertex 0.594755 -0.214490 4.524463
      vertex 0.600094 -0.167477 4.474749
      vertex 0.594755 0.214490 4.524463
    endloop
  endfacet
  facet normal 0.994284 0.000000 0.106770
    outer loop
      vertex 0.632647 0.236367 4.171601
      vertex 0.600094 0.167477 4.474749
      vertex 0.627309 0.183190 4.221315
    endloop
  endfacet
  facet normal 0.994284 -0.000001 0.106770
    outer loop
      vertex 0.594755 0.214490 4.524463
      vertex 0.600094 0.167477 4.474749
      vertex 0.632647 0.236367 4.171601
    endloop
  endfacet
  facet normal 0.994284 0.000001 0.106770
    outer loop
      vertex 0.594755 -0.214490 4.524463
      vertex 0.627309 -0.183190 4.221315
      vertex 0.600094 -0.167477 4.474749
    endloop
  endfacet
  facet normal 0.994284 -0.000000 0.106770
    outer loop
      vertex 0.632647 -0.236367 4.171601
      vertex 0.627309 -0.183190 4.221315
      vertex 0.594755 -0.214490 4.524463
    endloop
  endfacet
  facet normal 0.994284 0.000000 0.106770
    outer loop
      vertex 0.632647 -0.236367 4.171601
      vertex 0.627309 0.183190 4.221315
      vertex 0.627309 -0.183190 4.221315
    endloop
  endfacet
  facet normal 0.994284 0.000000 0.106770
    outer loop
      vertex 0.632647 0.236367 4.171601
      vertex 0.627309 0.183190 4.221315
      vertex 0.632647 -0.236367 4.171601
    endloop
  endfacet
  facet normal -0.006569 -0.998105 0.061175
    outer loop
      vertex 0.632647 -0.236367 4.171601
      vertex 0.545041 -0.214490 4.519125
      vertex 0.582933 -0.236367 4.166263
    endloop
  endfacet
  facet normal -0.006569 -0.998105 0.061175
    outer loop
      vertex 0.594755 -0.214490 4.524463
      vertex 0.545041 -0.214490 4.519125
      vertex 0.632647 -0.236367 4.171601
    endloop
  endfacet
  facet normal -0.106773 0.000000 0.994283
    outer loop
      vertex 0.627309 -0.183190 4.221315
      vertex 0.577594 0.183190 4.215977
      vertex 0.577594 -0.183190 4.215977
    endloop
  endfacet
  facet normal -0.106773 0.000000 0.994283
    outer loop
      vertex 0.627309 0.183190 4.221315
      vertex 0.577594 0.183190 4.215977
      vertex 0.627309 -0.183190 4.221315
    endloop
  endfacet
  facet normal -0.106773 0.000000 0.994283
    outer loop
      vertex 0.594755 -0.214490 4.524463
      vertex 0.545041 0.214490 4.519125
      vertex 0.545041 -0.214490 4.519125
    endloop
  endfacet
  facet normal -0.106773 0.000000 0.994283
    outer loop
      vertex 0.594755 0.214490 4.524463
      vertex 0.545041 0.214490 4.519125
      vertex 0.594755 -0.214490 4.524463
    endloop
  endfacet
  facet normal 0.006569 -0.998105 -0.061175
    outer loop
      vertex 0.627309 0.183190 4.221315
      vertex 0.550380 0.167477 4.469410
      vertex 0.577594 0.183190 4.215977
    endloop
  endfacet
  facet normal 0.006569 -0.998105 -0.061175
    outer loop
      vertex 0.600094 0.167477 4.474749
      vertex 0.550380 0.167477 4.469410
      vertex 0.627309 0.183190 4.221315
    endloop
  endfacet
  facet normal 0.497142 0.861075 0.106770
    outer loop
      vertex 0.000000 0.890675 2.411679
      vertex 0.069931 0.782501 2.958467
      vertex 0.069931 0.840364 2.491815
    endloop
  endfacet
  facet normal 0.497142 0.861075 0.106770
    outer loop
      vertex 0.000000 0.822264 2.963397
      vertex 0.069931 0.782501 2.958467
      vertex 0.000000 0.890675 2.411679
    endloop
  endfacet
  facet normal 0.497142 0.861075 0.106770
    outer loop
      vertex 0.000000 0.822264 2.963397
      vertex 0.069931 0.723415 3.434980
      vertex 0.069931 0.782501 2.958467
    endloop
  endfacet
  facet normal 0.497142 0.861075 0.106770
    outer loop
      vertex 0.000000 0.753853 3.515116
      vertex 0.069931 0.723415 3.434980
      vertex 0.000000 0.822264 2.963397
    endloop
  endfacet
  facet normal 0.497142 0.861075 0.106770
    outer loop
      vertex 0.652856 0.376926 3.515116
      vertex 0.642700 0.451813 2.958467
      vertex 0.591530 0.422270 3.434980
    endloop
  endfacet
  facet normal 0.497142 0.861075 0.106770
    outer loop
      vertex 0.712102 0.411132 2.963397
      vertex 0.642700 0.451813 2.958467
      vertex 0.652856 0.376926 3.515116
    endloop
  endfacet
  facet normal 0.497142 0.861075 0.106770
    outer loop
      vertex 0.712102 0.411132 2.963397
      vertex 0.692811 0.480744 2.491814
      vertex 0.642700 0.451813 2.958467
    endloop
  endfacet
  facet normal 0.497142 0.861075 0.106770
    outer loop
      vertex 0.771347 0.445338 2.411679
      vertex 0.692811 0.480744 2.491814
      vertex 0.712102 0.411132 2.963397
    endloop
  endfacet
  facet normal 0.497142 0.861075 0.106770
    outer loop
      vertex 0.771347 0.445338 2.411679
      vertex 0.069931 0.840364 2.491815
      vertex 0.692811 0.480744 2.491814
    endloop
  endfacet
  facet normal 0.497142 0.861075 0.106770
    outer loop
      vertex 0.000000 0.890675 2.411679
      vertex 0.069931 0.840364 2.491815
      vertex 0.771347 0.445338 2.411679
    endloop
  endfacet
  facet normal 0.497142 0.861075 0.106770
    outer loop
      vertex 0.000000 0.753853 3.515116
      vertex 0.591530 0.422270 3.434980
      vertex 0.069931 0.723415 3.434980
    endloop
  endfacet
  facet normal 0.497142 0.861075 0.106770
    outer loop
      vertex 0.652856 0.376926 3.515116
      vertex 0.591530 0.422270 3.434980
      vertex 0.000000 0.753853 3.515116
    endloop
  endfacet
  facet normal -0.053384 -0.092464 0.994284
    outer loop
      vertex 0.659146 0.526772 2.543621
      vertex 0.112492 0.809744 2.540586
      vertex 0.645013 0.502293 2.540585
    endloop
  endfacet
  facet normal -0.053384 -0.092464 0.994284
    outer loop
      vertex 0.126625 0.834224 2.543621
      vertex 0.112492 0.809744 2.540586
      vertex 0.659146 0.526772 2.543621
    endloop
  endfacet
  facet normal 0.861100 -0.504742 0.061175
    outer loop
      vertex 0.656833 0.476292 2.961502
      vertex 0.591530 0.422270 3.434980
      vertex 0.642700 0.451813 2.958467
    endloop
  endfacet
  facet normal 0.861100 -0.504742 0.061175
    outer loop
      vertex 0.605663 0.446749 3.438015
      vertex 0.591530 0.422270 3.434980
      vertex 0.656833 0.476292 2.961502
    endloop
  endfacet
  facet normal 0.867669 -0.493363 -0.061175
    outer loop
      vertex 0.126625 0.834224 2.543621
      vertex 0.112492 0.758300 2.955466
      vertex 0.112492 0.809744 2.540586
    endloop
  endfacet
  facet normal 0.867669 -0.493363 -0.061175
    outer loop
      vertex 0.126625 0.782780 2.958501
      vertex 0.112492 0.758300 2.955466
      vertex 0.126625 0.834224 2.543621
    endloop
  endfacet
  facet normal -0.053384 -0.092464 0.994284
    outer loop
      vertex 0.605663 0.446749 3.438015
      vertex 0.069931 0.723415 3.434980
      vertex 0.591530 0.422270 3.434980
    endloop
  endfacet
  facet normal -0.053384 -0.092464 0.994284
    outer loop
      vertex 0.084064 0.747894 3.438015
      vertex 0.069931 0.723415 3.434980
      vertex 0.605663 0.446749 3.438015
    endloop
  endfacet
  facet normal -0.861100 0.504742 -0.061175
    outer loop
      vertex 0.614595 0.501050 2.958501
      vertex 0.645013 0.502293 2.540585
      vertex 0.600462 0.476571 2.955466
    endloop
  endfacet
  facet normal -0.861100 0.504742 -0.061175
    outer loop
      vertex 0.659146 0.526772 2.543621
      vertex 0.645013 0.502293 2.540585
      vertex 0.614595 0.501050 2.958501
    endloop
  endfacet
  facet normal -0.867670 0.493363 0.061175
    outer loop
      vertex 0.084064 0.747894 3.438015
      vertex 0.069931 0.782501 2.958467
      vertex 0.069931 0.723415 3.434980
    endloop
  endfacet
  facet normal -0.867670 0.493363 0.061175
    outer loop
      vertex 0.084064 0.806980 2.961502
      vertex 0.069931 0.782501 2.958467
      vertex 0.084064 0.747894 3.438015
    endloop
  endfacet
  facet normal 0.497142 0.861075 0.106770
    outer loop
      vertex 0.582265 0.445053 2.951558
      vertex 0.094295 0.778226 2.536677
      vertex 0.094295 0.726782 2.951558
    endloop
  endfacet
  facet normal 0.497142 0.861075 0.106770
    outer loop
      vertex 0.626816 0.470775 2.536677
      vertex 0.094295 0.778226 2.536677
      vertex 0.582265 0.445053 2.951558
    endloop
  endfacet
  facet normal 0.497142 0.861075 0.106770
    outer loop
      vertex 0.536010 0.418347 3.382301
      vertex 0.094295 0.726782 2.951558
      vertex 0.094295 0.673372 3.382301
    endloop
  endfacet
  facet normal 0.497142 0.861075 0.106770
    outer loop
      vertex 0.582265 0.445053 2.951558
      vertex 0.094295 0.726782 2.951558
      vertex 0.536010 0.418347 3.382301
    endloop
  endfacet
  facet normal 0.867669 -0.493363 -0.061175
    outer loop
      vertex 0.094295 0.726782 2.951558
      vertex 0.112492 0.809744 2.540586
      vertex 0.112492 0.758300 2.955466
    endloop
  endfacet
  facet normal 0.867669 -0.493363 -0.061175
    outer loop
      vertex 0.094295 0.778226 2.536677
      vertex 0.112492 0.809744 2.540586
      vertex 0.094295 0.726782 2.951558
    endloop
  endfacet
  facet normal 0.053386 0.092467 -0.994284
    outer loop
      vertex 0.536010 0.418347 3.382301
      vertex 0.112492 0.704890 3.386209
      vertex 0.554207 0.449865 3.386209
    endloop
  endfacet
  facet normal 0.053386 0.092467 -0.994284
    outer loop
      vertex 0.094295 0.673372 3.382301
      vertex 0.112492 0.704890 3.386209
      vertex 0.536010 0.418347 3.382301
    endloop
  endfacet
  facet normal -0.861100 0.504742 -0.061175
    outer loop
      vertex 0.626816 0.470775 2.536677
      vertex 0.600462 0.476571 2.955466
      vertex 0.645013 0.502293 2.540585
    endloop
  endfacet
  facet normal -0.861100 0.504742 -0.061175
    outer loop
      vertex 0.582265 0.445053 2.951558
      vertex 0.600462 0.476571 2.955466
      vertex 0.626816 0.470775 2.536677
    endloop
  endfacet
  facet normal 0.867670 -0.493363 -0.061175
    outer loop
      vertex 0.094295 0.673372 3.382301
      vertex 0.112492 0.758300 2.955466
      vertex 0.112492 0.704890 3.386209
    endloop
  endfacet
  facet normal 0.867669 -0.493363 -0.061175
    outer loop
      vertex 0.094295 0.726782 2.951558
      vertex 0.112492 0.758300 2.955466
      vertex 0.094295 0.673372 3.382301
    endloop
  endfacet
  facet normal 0.497142 0.861075 0.106770
    outer loop
      vertex 0.084064 0.864843 2.494850
      vertex 0.126625 0.782780 2.958501
      vertex 0.126625 0.834224 2.543621
    endloop
  endfacet
  facet normal 0.497141 0.861075 0.106770
    outer loop
      vertex 0.084064 0.806980 2.961502
      vertex 0.126625 0.782780 2.958501
      vertex 0.084064 0.864843 2.494850
    endloop
  endfacet
  facet normal 0.497141 0.861075 0.106770
    outer loop
      vertex 0.084064 0.806980 2.961502
      vertex 0.126625 0.729369 3.389244
      vertex 0.126625 0.782780 2.958501
    endloop
  endfacet
  facet normal 0.497142 0.861075 0.106770
    outer loop
      vertex 0.084064 0.747894 3.438015
      vertex 0.126625 0.729369 3.389244
      vertex 0.084064 0.806980 2.961502
    endloop
  endfacet
  facet normal 0.497143 0.861075 0.106770
    outer loop
      vertex 0.605663 0.446749 3.438015
      vertex 0.614595 0.501050 2.958501
      vertex 0.568340 0.474345 3.389244
    endloop
  endfacet
  facet normal 0.497142 0.861075 0.106770
    outer loop
      vertex 0.656833 0.476292 2.961502
      vertex 0.614595 0.501050 2.958501
      vertex 0.605663 0.446749 3.438015
    endloop
  endfacet
  facet normal 0.497142 0.861075 0.106770
    outer loop
      vertex 0.656833 0.476292 2.961502
      vertex 0.659146 0.526772 2.543621
      vertex 0.614595 0.501050 2.958501
    endloop
  endfacet
  facet normal 0.497142 0.861075 0.106770
    outer loop
      vertex 0.706944 0.505224 2.494850
      vertex 0.659146 0.526772 2.543621
      vertex 0.656833 0.476292 2.961502
    endloop
  endfacet
  facet normal 0.497142 0.861075 0.106770
    outer loop
      vertex 0.706944 0.505224 2.494850
      vertex 0.126625 0.834224 2.543621
      vertex 0.659146 0.526772 2.543621
    endloop
  endfacet
  facet normal 0.497142 0.861075 0.106770
    outer loop
      vertex 0.084064 0.864843 2.494850
      vertex 0.126625 0.834224 2.543621
      vertex 0.706944 0.505224 2.494850
    endloop
  endfacet
  facet normal 0.497142 0.861075 0.106770
    outer loop
      vertex 0.084064 0.747894 3.438015
      vertex 0.568340 0.474345 3.389244
      vertex 0.126625 0.729369 3.389244
    endloop
  endfacet
  facet normal 0.497142 0.861075 0.106771
    outer loop
      vertex 0.605663 0.446749 3.438015
      vertex 0.568340 0.474345 3.389244
      vertex 0.084064 0.747894 3.438015
    endloop
  endfacet
  facet normal 0.867669 -0.493363 -0.061175
    outer loop
      vertex 0.126625 0.782780 2.958501
      vertex 0.112492 0.704890 3.386209
      vertex 0.112492 0.758300 2.955466
    endloop
  endfacet
  facet normal 0.867669 -0.493363 -0.061175
    outer loop
      vertex 0.126625 0.729369 3.389244
      vertex 0.112492 0.704890 3.386209
      vertex 0.126625 0.782780 2.958501
    endloop
  endfacet
  facet normal 0.861100 -0.504742 0.061175
    outer loop
      vertex 0.706944 0.505224 2.494850
      vertex 0.642700 0.451813 2.958467
      vertex 0.692811 0.480744 2.491814
    endloop
  endfacet
  facet normal 0.861100 -0.504742 0.061175
    outer loop
      vertex 0.656833 0.476292 2.961502
      vertex 0.642700 0.451813 2.958467
      vertex 0.706944 0.505224 2.494850
    endloop
  endfacet
  facet normal 0.053384 0.092464 -0.994284
    outer loop
      vertex 0.126625 0.729369 3.389244
      vertex 0.554207 0.449865 3.386209
      vertex 0.112492 0.704890 3.386209
    endloop
  endfacet
  facet normal 0.053384 0.092464 -0.994284
    outer loop
      vertex 0.568340 0.474345 3.389244
      vertex 0.554207 0.449865 3.386209
      vertex 0.126625 0.729369 3.389244
    endloop
  endfacet
  facet normal -0.867669 0.493363 0.061175
    outer loop
      vertex 0.084064 0.806980 2.961502
      vertex 0.069931 0.840364 2.491815
      vertex 0.069931 0.782501 2.958467
    endloop
  endfacet
  facet normal -0.867669 0.493363 0.061175
    outer loop
      vertex 0.084064 0.864843 2.494850
      vertex 0.069931 0.840364 2.491815
      vertex 0.084064 0.806980 2.961502
    endloop
  endfacet
  facet normal -0.861100 0.504742 -0.061175
    outer loop
      vertex 0.568340 0.474345 3.389244
      vertex 0.600462 0.476571 2.955466
      vertex 0.554207 0.449865 3.386209
    endloop
  endfacet
  facet normal -0.861100 0.504742 -0.061175
    outer loop
      vertex 0.614595 0.501050 2.958501
      vertex 0.600462 0.476571 2.955466
      vertex 0.568340 0.474345 3.389244
    endloop
  endfacet
  facet normal 0.053384 0.092464 -0.994284
    outer loop
      vertex 0.084064 0.864843 2.494850
      vertex 0.692811 0.480744 2.491814
      vertex 0.069931 0.840364 2.491815
    endloop
  endfacet
  facet normal 0.053384 0.092464 -0.994284
    outer loop
      vertex 0.706944 0.505224 2.494850
      vertex 0.692811 0.480744 2.491814
      vertex 0.084064 0.864843 2.494850
    endloop
  endfacet
  facet normal -0.497142 0.861075 0.106770
    outer loop
      vertex 0.000000 0.617031 4.618553
      vertex -0.086767 0.623018 4.166263
      vertex -0.086767 0.579265 4.519125
    endloop
  endfacet
  facet normal -0.497142 0.861075 0.106770
    outer loop
      vertex 0.000000 0.685442 4.066834
      vertex -0.086767 0.623018 4.166263
      vertex 0.000000 0.617031 4.618553
    endloop
  endfacet
  facet normal -0.497142 0.861075 0.106770
    outer loop
      vertex -0.534364 0.308515 4.618553
      vertex -0.086767 0.579265 4.519125
      vertex -0.458274 0.364775 4.519125
    endloop
  endfacet
  facet normal -0.497142 0.861075 0.106770
    outer loop
      vertex 0.000000 0.617031 4.618553
      vertex -0.086767 0.579265 4.519125
      vertex -0.534364 0.308515 4.618553
    endloop
  endfacet
  facet normal -0.497142 0.861075 0.106770
    outer loop
      vertex -0.593610 0.342721 4.066834
      vertex -0.458274 0.364775 4.519125
      vertex -0.496166 0.386651 4.166263
    endloop
  endfacet
  facet normal -0.497141 0.861075 0.106770
    outer loop
      vertex -0.534364 0.308515 4.618553
      vertex -0.458274 0.364775 4.519125
      vertex -0.593610 0.342721 4.066834
    endloop
  endfacet
  facet normal -0.497142 0.861075 0.106770
    outer loop
      vertex 0.000000 0.685442 4.066834
      vertex -0.496166 0.386651 4.166263
      vertex -0.086767 0.623018 4.166263
    endloop
  endfacet
  facet normal -0.497142 0.861075 0.106770
    outer loop
      vertex -0.593610 0.342721 4.066834
      vertex -0.496166 0.386651 4.166263
      vertex 0.000000 0.685442 4.066834
    endloop
  endfacet
  facet normal -0.053386 0.092467 -0.994284
    outer loop
      vertex -0.511896 0.413897 4.169641
      vertex -0.086767 0.623018 4.166263
      vertex -0.496166 0.386651 4.166263
    endloop
  endfacet
  facet normal -0.053386 0.092467 -0.994284
    outer loop
      vertex -0.102497 0.650264 4.169641
      vertex -0.086767 0.623018 4.166263
      vertex -0.511896 0.413897 4.169641
    endloop
  endfacet
  facet normal -0.053386 0.092467 -0.994284
    outer loop
      vertex -0.435960 0.420150 4.472789
      vertex -0.130150 0.560381 4.469410
      vertex -0.420229 0.392904 4.469410
    endloop
  endfacet
  facet normal -0.053386 0.092467 -0.994283
    outer loop
      vertex -0.145881 0.587627 4.472789
      vertex -0.130150 0.560381 4.469410
      vertex -0.435960 0.420150 4.472789
    endloop
  endfacet
  facet normal 0.867669 0.493363 0.061175
    outer loop
      vertex -0.102497 0.650264 4.169641
      vertex -0.086767 0.579265 4.519125
      vertex -0.086767 0.623018 4.166263
    endloop
  endfacet
  facet normal 0.867669 0.493363 0.061175
    outer loop
      vertex -0.102497 0.606510 4.522503
      vertex -0.086767 0.579265 4.519125
      vertex -0.102497 0.650264 4.169641
    endloop
  endfacet
  facet normal 0.053393 -0.092480 0.994282
    outer loop
      vertex -0.145881 0.619052 4.219356
      vertex -0.447444 0.408617 4.215977
      vertex -0.130150 0.591806 4.215977
    endloop
  endfacet
  facet normal 0.053385 -0.092468 0.994284
    outer loop
      vertex -0.463174 0.435862 4.219355
      vertex -0.447444 0.408617 4.215977
      vertex -0.145881 0.619052 4.219356
    endloop
  endfacet
  facet normal -0.497142 0.861075 0.106770
    outer loop
      vertex -0.115121 0.534349 4.466183
      vertex -0.432414 0.382585 4.212749
      vertex -0.405200 0.366872 4.466183
    endloop
  endfacet
  facet normal -0.497142 0.861075 0.106770
    outer loop
      vertex -0.115121 0.565774 4.212749
      vertex -0.432414 0.382585 4.212749
      vertex -0.115121 0.534349 4.466183
    endloop
  endfacet
  facet normal -0.053382 0.092461 -0.994284
    outer loop
      vertex -0.115121 0.534349 4.466183
      vertex -0.420229 0.392904 4.469410
      vertex -0.130150 0.560381 4.469410
    endloop
  endfacet
  facet normal -0.053382 0.092461 -0.994284
    outer loop
      vertex -0.405200 0.366872 4.466183
      vertex -0.420229 0.392904 4.469410
      vertex -0.115121 0.534349 4.466183
    endloop
  endfacet
  facet normal 0.861100 0.504741 -0.061175
    outer loop
      vertex -0.405200 0.366872 4.466183
      vertex -0.447444 0.408617 4.215977
      vertex -0.420229 0.392904 4.469410
    endloop
  endfacet
  facet normal 0.861100 0.504741 -0.061175
    outer loop
      vertex -0.432414 0.382585 4.212749
      vertex -0.447444 0.408617 4.215977
      vertex -0.405200 0.366872 4.466183
    endloop
  endfacet
  facet normal -0.867669 -0.493364 -0.061175
    outer loop
      vertex -0.115121 0.565774 4.212749
      vertex -0.130150 0.560381 4.469410
      vertex -0.130150 0.591806 4.215977
    endloop
  endfacet
  facet normal -0.867669 -0.493364 -0.061175
    outer loop
      vertex -0.115121 0.534349 4.466183
      vertex -0.130150 0.560381 4.469410
      vertex -0.115121 0.565774 4.212749
    endloop
  endfacet
  facet normal -0.497141 0.861075 0.106770
    outer loop
      vertex -0.102497 0.606510 4.522503
      vertex -0.145881 0.619052 4.219356
      vertex -0.145881 0.587627 4.472789
    endloop
  endfacet
  facet normal -0.497142 0.861075 0.106770
    outer loop
      vertex -0.102497 0.650264 4.169641
      vertex -0.145881 0.619052 4.219356
      vertex -0.102497 0.606510 4.522503
    endloop
  endfacet
  facet normal -0.497142 0.861075 0.106770
    outer loop
      vertex -0.474004 0.392020 4.522503
      vertex -0.145881 0.587627 4.472789
      vertex -0.435960 0.420150 4.472789
    endloop
  endfacet
  facet normal -0.497142 0.861075 0.106771
    outer loop
      vertex -0.102497 0.606510 4.522503
      vertex -0.145881 0.587627 4.472789
      vertex -0.474004 0.392020 4.522503
    endloop
  endfacet
  facet normal -0.497142 0.861075 0.106770
    outer loop
      vertex -0.511896 0.413897 4.169641
      vertex -0.435960 0.420150 4.472789
      vertex -0.463174 0.435862 4.219355
    endloop
  endfacet
  facet normal -0.497142 0.861075 0.106770
    outer loop
      vertex -0.474004 0.392020 4.522503
      vertex -0.435960 0.420150 4.472789
      vertex -0.511896 0.413897 4.169641
    endloop
  endfacet
  facet normal -0.497142 0.861075 0.106770
    outer loop
      vertex -0.102497 0.650264 4.169641
      vertex -0.463174 0.435862 4.219355
      vertex -0.145881 0.619052 4.219356
    endloop
  endfacet
  facet normal -0.497142 0.861075 0.106771
    outer loop
      vertex -0.511896 0.413897 4.169641
      vertex -0.463174 0.435862 4.219355
      vertex -0.102497 0.650264 4.169641
    endloop
  endfacet
  facet normal 0.053386 -0.092467 0.994284
    outer loop
      vertex -0.102497 0.606510 4.522503
      vertex -0.458274 0.364775 4.519125
      vertex -0.086767 0.579265 4.519125
    endloop
  endfacet
  facet normal 0.053386 -0.092467 0.994284
    outer loop
      vertex -0.474004 0.392020 4.522503
      vertex -0.458274 0.364775 4.519125
      vertex -0.102497 0.606510 4.522503
    endloop
  endfacet
  facet normal 0.861100 0.504742 -0.061175
    outer loop
      vertex -0.463174 0.435862 4.219355
      vertex -0.420229 0.392904 4.469410
      vertex -0.447444 0.408617 4.215977
    endloop
  endfacet
  facet normal 0.861100 0.504742 -0.061175
    outer loop
      vertex -0.435960 0.420150 4.472789
      vertex -0.420229 0.392904 4.469410
      vertex -0.463174 0.435862 4.219355
    endloop
  endfacet
  facet normal -0.867669 -0.493363 -0.061175
    outer loop
      vertex -0.145881 0.587627 4.472789
      vertex -0.130150 0.591806 4.215977
      vertex -0.130150 0.560381 4.469410
    endloop
  endfacet
  facet normal -0.867670 -0.493363 -0.061175
    outer loop
      vertex -0.145881 0.619052 4.219356
      vertex -0.130150 0.591806 4.215977
      vertex -0.145881 0.587627 4.472789
    endloop
  endfacet
  facet normal -0.861100 -0.504742 0.061175
    outer loop
      vertex -0.474004 0.392020 4.522503
      vertex -0.496166 0.386651 4.166263
      vertex -0.458274 0.364775 4.519125
    endloop
  endfacet
  facet normal -0.861100 -0.504743 0.061175
    outer loop
      vertex -0.511896 0.413897 4.169641
      vertex -0.496166 0.386651 4.166263
      vertex -0.474004 0.392020 4.522503
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex -0.830167 0.479297 5.063876
      vertex -0.777345 -0.448801 5.063876
      vertex -0.777345 0.448801 5.063876
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex -0.830167 -0.479297 5.063876
      vertex -0.777345 -0.448801 5.063876
      vertex -0.830167 0.479297 5.063876
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex 0.830167 0.479297 5.063876
      vertex 0.000000 0.897601 5.063876
      vertex 0.777345 0.448801 5.063876
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex 0.000000 0.958595 5.063876
      vertex 0.000000 0.897601 5.063876
      vertex 0.830167 0.479297 5.063876
    endloop
  endfacet
  facet normal -0.000000 0.000000 1.000000
    outer loop
      vertex -0.830167 -0.479297 5.063876
      vertex 0.000000 -0.897601 5.063876
      vertex -0.777345 -0.448801 5.063876
    endloop
  endfacet
  facet normal 0.000000 -0.000000 1.000000
    outer loop
      vertex 0.000000 -0.958595 5.063876
      vertex 0.000000 -0.897601 5.063876
      vertex -0.830167 -0.479297 5.063876
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex 0.000000 -0.958595 5.063876
      vertex 0.777345 -0.448801 5.063876
      vertex 0.000000 -0.897601 5.063876
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex 0.830167 -0.479297 5.063876
      vertex 0.777345 -0.448801 5.063876
      vertex 0.000000 -0.958595 5.063876
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex 0.830167 -0.479297 5.063876
      vertex 0.777345 0.448801 5.063876
      vertex 0.777345 -0.448801 5.063876
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex 0.830167 0.479297 5.063876
      vertex 0.777345 0.448801 5.063876
      vertex 0.830167 -0.479297 5.063876
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex 0.000000 0.958595 5.063876
      vertex -0.777345 0.448801 5.063876
      vertex 0.000000 0.897601 5.063876
    endloop
  endfacet
  facet normal -0.000000 0.000000 1.000000
    outer loop
      vertex -0.830167 0.479297 5.063876
      vertex -0.777345 0.448801 5.063876
      vertex 0.000000 0.958595 5.063876
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex -0.830168 0.479297 5.013876
      vertex -0.777346 -0.448801 5.013876
      vertex -0.830168 -0.479297 5.013876
    endloop
  endfacet
  facet normal -0.000000 -0.000000 -1.000000
    outer loop
      vertex -0.777346 0.448801 5.013876
      vertex -0.777346 -0.448801 5.013876
      vertex -0.830168 0.479297 5.013876
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex 0.830168 0.479297 5.013876
      vertex 0.000000 0.897601 5.013876
      vertex 0.000000 0.958595 5.013876
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex 0.777346 0.448801 5.013876
      vertex 0.000000 0.897601 5.013876
      vertex 0.830168 0.479297 5.013876
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex -0.830168 -0.479297 5.013876
      vertex 0.000000 -0.897601 5.013876
      vertex 0.000000 -0.958595 5.013876
    endloop
  endfacet
  facet normal 0.000000 -0.000000 -1.000000
    outer loop
      vertex -0.777346 -0.448801 5.013876
      vertex 0.000000 -0.897601 5.013876
      vertex -0.830168 -0.479297 5.013876
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex 0.000000 -0.958595 5.013876
      vertex 0.777346 -0.448801 5.013876
      vertex 0.830168 -0.479297 5.013876
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex 0.000000 -0.897601 5.013876
      vertex 0.777346 -0.448801 5.013876
      vertex 0.000000 -0.958595 5.013876
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex 0.830168 -0.479297 5.013876
      vertex 0.777346 0.448801 5.013876
      vertex 0.830168 0.479297 5.013876
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex 0.777346 -0.448801 5.013876
      vertex 0.777346 0.448801 5.013876
      vertex 0.830168 -0.479297 5.013876
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex 0.000000 0.958595 5.013876
      vertex -0.777346 0.448801 5.013876
      vertex -0.830168 0.479297 5.013876
    endloop
  endfacet
  facet normal -0.000000 0.000000 -1.000000
    outer loop
      vertex 0.000000 0.897601 5.013876
      vertex -0.777346 0.448801 5.013876
      vertex 0.000000 0.958595 5.013876
    endloop
  endfacet
  facet normal 0.500000 0.866025 0.000001
    outer loop
      vertex 0.830168 0.479297 5.013876
      vertex 0.000000 0.958595 5.063876
      vertex 0.830167 0.479297 5.063876
    endloop
  endfacet
  facet normal 0.500000 0.866025 -0.000000
    outer loop
      vertex 0.000000 0.958595 5.013876
      vertex 0.000000 0.958595 5.063876
      vertex 0.830168 0.479297 5.013876
    endloop
  endfacet
  facet normal 1.000000 0.000000 0.000002
    outer loop
      vertex 0.830168 -0.479297 5.013876
      vertex 0.830167 0.479297 5.063876
      vertex 0.830167 -0.479297 5.063876
    endloop
  endfacet
  facet normal 1.000000 0.000000 0.000002
    outer loop
      vertex 0.830168 0.479297 5.013876
      vertex 0.830167 0.479297 5.063876
      vertex 0.830168 -0.479297 5.013876
    endloop
  endfacet
  facet normal 0.500000 -0.866025 0.000000
    outer loop
      vertex 0.000000 -0.958595 5.013876
      vertex 0.830167 -0.479297 5.063876
      vertex 0.000000 -0.958595 5.063876
    endloop
  endfacet
  facet normal 0.500000 -0.866025 0.000001
    outer loop
      vertex 0.830168 -0.479297 5.013876
      vertex 0.830167 -0.479297 5.063876
      vertex 0.000000 -0.958595 5.013876
    endloop
  endfacet
  facet normal -0.500000 -0.866025 0.000001
    outer loop
      vertex -0.830168 -0.479297 5.013876
      vertex 0.000000 -0.958595 5.063876
      vertex -0.830167 -0.479297 5.063876
    endloop
  endfacet
  facet normal -0.500000 -0.866025 0.000000
    outer loop
      vertex 0.000000 -0.958595 5.013876
      vertex 0.000000 -0.958595 5.063876
      vertex -0.830168 -0.479297 5.013876
    endloop
  endfacet
  facet normal -1.000000 0.000000 0.000002
    outer loop
      vertex -0.830168 0.479297 5.013876
      vertex -0.830167 -0.479297 5.063876
      vertex -0.830167 0.479297 5.063876
    endloop
  endfacet
  facet normal -1.000000 0.000000 0.000002
    outer loop
      vertex -0.830168 -0.479297 5.013876
      vertex -0.830167 -0.479297 5.063876
      vertex -0.830168 0.479297 5.013876
    endloop
  endfacet
  facet normal -0.500000 0.866025 0.000000
    outer loop
      vertex 0.000000 0.958595 5.013876
      vertex -0.830167 0.479297 5.063876
      vertex 0.000000 0.958595 5.063876
    endloop
  endfacet
  facet normal -0.500000 0.866025 0.000001
    outer loop
      vertex -0.830168 0.479297 5.013876
      vertex -0.830167 0.479297 5.063876
      vertex 0.000000 0.958595 5.013876
    endloop
  endfacet
  facet normal 0.500000 -0.866025 -0.000001
    outer loop
      vertex -0.777346 0.448801 5.013876
      vertex 0.000000 0.897601 5.063876
      vertex -0.777345 0.448801 5.063876
    endloop
  endfacet
  facet normal 0.500000 -0.866025 0.000000
    outer loop
      vertex 0.000000 0.897601 5.013876
      vertex 0.000000 0.897601 5.063876
      vertex -0.777346 0.448801 5.013876
    endloop
  endfacet
  facet normal -1.000000 0.000000 -0.000002
    outer loop
      vertex 0.777346 0.448801 5.013876
      vertex 0.777345 -0.448801 5.063876
      vertex 0.777345 0.448801 5.063876
    endloop
  endfacet
  facet normal -1.000000 0.000000 -0.000002
    outer loop
      vertex 0.777346 -0.448801 5.013876
      vertex 0.777345 -0.448801 5.063876
      vertex 0.777346 0.448801 5.013876
    endloop
  endfacet
  facet normal -0.500000 0.866025 -0.000001
    outer loop
      vertex 0.777346 -0.448801 5.013876
      vertex 0.000000 -0.897601 5.063876
      vertex 0.777345 -0.448801 5.063876
    endloop
  endfacet
  facet normal -0.500000 0.866025 0.000000
    outer loop
      vertex 0.000000 -0.897601 5.013876
      vertex 0.000000 -0.897601 5.063876
      vertex 0.777346 -0.448801 5.013876
    endloop
  endfacet
  facet normal 0.500000 0.866025 -0.000000
    outer loop
      vertex 0.000000 -0.897601 5.013876
      vertex -0.777345 -0.448801 5.063876
      vertex 0.000000 -0.897601 5.063876
    endloop
  endfacet
  facet normal 0.500000 0.866025 -0.000001
    outer loop
      vertex -0.777346 -0.448801 5.013876
      vertex -0.777345 -0.448801 5.063876
      vertex 0.000000 -0.897601 5.013876
    endloop
  endfacet
  facet normal -0.500000 -0.866025 0.000000
    outer loop
      vertex 0.000000 0.897601 5.013876
      vertex 0.777345 0.448801 5.063876
      vertex 0.000000 0.897601 5.063876
    endloop
  endfacet
  facet normal -0.500000 -0.866025 -0.000001
    outer loop
      vertex 0.777346 0.448801 5.013876
      vertex 0.777345 0.448801 5.063876
      vertex 0.000000 0.897601 5.013876
    endloop
  endfacet
  facet normal 1.000000 0.000000 -0.000002
    outer loop
      vertex -0.777346 -0.448801 5.013876
      vertex -0.777345 0.448801 5.063876
      vertex -0.777345 -0.448801 5.063876
    endloop
  endfacet
  facet normal 1.000000 0.000000 -0.000002
    outer loop
      vertex -0.777346 0.448801 5.013876
      vertex -0.777345 0.448801 5.063876
      vertex -0.777346 -0.448801 5.013876
    endloop
  endfacet
  facet normal -1.000000 -0.000000 0.000000
    outer loop
      vertex 0.782009 -0.349086 5.013876
      vertex 0.782009 -0.381921 4.919331
      vertex 0.782009 -0.391500 5.013876
    endloop
  endfacet
  facet normal -1.000000 0.000000 0.000000
    outer loop
      vertex 0.782009 -0.358665 4.919331
      vertex 0.782009 -0.381921 4.919331
      vertex 0.782009 -0.349086 5.013876
    endloop
  endfacet
  facet normal 0.000000 0.994906 -0.100803
    outer loop
      vertex 0.824423 -0.349086 5.013876
      vertex 0.782009 -0.358665 4.919331
      vertex 0.782009 -0.349086 5.013876
    endloop
  endfacet
  facet normal 0.000000 0.994906 -0.100803
    outer loop
      vertex 0.824423 -0.358665 4.919331
      vertex 0.782009 -0.358665 4.919331
      vertex 0.824423 -0.349086 5.013876
    endloop
  endfacet
  facet normal 1.000000 -0.000000 0.000000
    outer loop
      vertex 0.824423 -0.391500 5.013876
      vertex 0.824423 -0.358665 4.919331
      vertex 0.824423 -0.349086 5.013876
    endloop
  endfacet
  facet normal 1.000000 0.000000 -0.000000
    outer loop
      vertex 0.824423 -0.381921 4.919331
      vertex 0.824423 -0.358665 4.919331
      vertex 0.824423 -0.391500 5.013876
    endloop
  endfacet
  facet normal 0.000000 -0.994906 -0.100803
    outer loop
      vertex 0.782009 -0.391500 5.013876
      vertex 0.824423 -0.381921 4.919331
      vertex 0.824423 -0.391500 5.013876
    endloop
  endfacet
  facet normal 0.000000 -0.994906 -0.100803
    outer loop
      vertex 0.782009 -0.381921 4.919331
      vertex 0.824423 -0.381921 4.919331
      vertex 0.782009 -0.391500 5.013876
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex 0.824423 -0.391500 4.730239
      vertex 0.782009 -0.349086 4.730239
      vertex 0.824423 -0.349086 4.730239
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex 0.782009 -0.391500 4.730239
      vertex 0.782009 -0.349086 4.730239
      vertex 0.824423 -0.391500 4.730239
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex 0.782009 -0.391500 5.013876
      vertex 0.824423 -0.349086 5.013876
      vertex 0.782009 -0.349086 5.013876
    endloop
  endfacet
  facet normal 0.000000 -0.000000 1.000000
    outer loop
      vertex 0.824423 -0.391500 5.013876
      vertex 0.824423 -0.349086 5.013876
      vertex 0.782009 -0.391500 5.013876
    endloop
  endfacet
  facet normal 0.000000 -0.994906 0.100803
    outer loop
      vertex 0.782009 -0.381921 4.824785
      vertex 0.824423 -0.391500 4.730239
      vertex 0.824423 -0.381921 4.824785
    endloop
  endfacet
  facet normal 0.000000 -0.994906 0.100803
    outer loop
      vertex 0.782009 -0.391500 4.730239
      vertex 0.824423 -0.391500 4.730239
      vertex 0.782009 -0.381921 4.824785
    endloop
  endfacet
  facet normal 0.000000 -1.000000 0.000000
    outer loop
      vertex 0.782009 -0.381921 4.919331
      vertex 0.824423 -0.381921 4.824785
      vertex 0.824423 -0.381921 4.919331
    endloop
  endfacet
  facet normal 0.000000 -1.000000 0.000000
    outer loop
      vertex 0.782009 -0.381921 4.824785
      vertex 0.824423 -0.381921 4.824785
      vertex 0.782009 -0.381921 4.919331
    endloop
  endfacet
  facet normal 1.000000 -0.000000 0.000000
    outer loop
      vertex 0.824423 -0.381921 4.824785
      vertex 0.824423 -0.349086 4.730239
      vertex 0.824423 -0.358665 4.824785
    endloop
  endfacet
  facet normal 1.000000 0.000000 0.000000
    outer loop
      vertex 0.824423 -0.391500 4.730239
      vertex 0.824423 -0.349086 4.730239
      vertex 0.824423 -0.381921 4.824785
    endloop
  endfacet
  facet normal 1.000000 -0.000000 0.000000
    outer loop
      vertex 0.824423 -0.381921 4.919331
      vertex 0.824423 -0.358665 4.824785
      vertex 0.824423 -0.358665 4.919331
    endloop
  endfacet
  facet normal 1.000000 0.000000 0.000000
    outer loop
      vertex 0.824423 -0.381921 4.824785
      vertex 0.824423 -0.358665 4.824785
      vertex 0.824423 -0.381921 4.919331
    endloop
  endfacet
  facet normal 0.000000 0.994906 0.100803
    outer loop
      vertex 0.824423 -0.358665 4.824785
      vertex 0.782009 -0.349086 4.730239
      vertex 0.782009 -0.358665 4.824785
    endloop
  endfacet
  facet normal 0.000000 0.994906 0.100803
    outer loop
      vertex 0.824423 -0.349086 4.730239
      vertex 0.782009 -0.349086 4.730239
      vertex 0.824423 -0.358665 4.824785
    endloop
  endfacet
  facet normal 0.000000 1.000000 0.000000
    outer loop
      vertex 0.824423 -0.358665 4.919331
      vertex 0.782009 -0.358665 4.824785
      vertex 0.782009 -0.358665 4.919331
    endloop
  endfacet
  facet normal 0.000000 1.000000 -0.000000
    outer loop
      vertex 0.824423 -0.358665 4.824785
      vertex 0.782009 -0.358665 4.824785
      vertex 0.824423 -0.358665 4.919331
    endloop
  endfacet
  facet normal -1.000000 -0.000000 0.000000
    outer loop
      vertex 0.782009 -0.358665 4.824785
      vertex 0.782009 -0.391500 4.730239
      vertex 0.782009 -0.381921 4.824785
    endloop
  endfacet
  facet normal -1.000000 0.000000 0.000000
    outer loop
      vertex 0.782009 -0.349086 4.730239
      vertex 0.782009 -0.391500 4.730239
      vertex 0.782009 -0.358665 4.824785
    endloop
  endfacet
  facet normal -1.000000 -0.000000 0.000000
    outer loop
      vertex 0.782009 -0.358665 4.919331
      vertex 0.782009 -0.381921 4.824785
      vertex 0.782009 -0.381921 4.919331
    endloop
  endfacet
  facet normal -1.000000 0.000000 0.000000
    outer loop
      vertex 0.782009 -0.358665 4.824785
      vertex 0.782009 -0.381921 4.824785
      vertex 0.782009 -0.358665 4.919331
    endloop
  endfacet
  facet normal -1.000000 -0.000000 0.000000
    outer loop
      vertex 0.782009 -0.200636 5.013876
      vertex 0.782009 -0.233471 4.919331
      vertex 0.782009 -0.243050 5.013876
    endloop
  endfacet
  facet normal -1.000000 0.000000 0.000000
    outer loop
      vertex 0.782009 -0.210215 4.919331
      vertex 0.782009 -0.233471 4.919331
      vertex 0.782009 -0.200636 5.013876
    endloop
  endfacet
  facet normal 0.000000 0.994906 -0.100803
    outer loop
      vertex 0.824423 -0.200636 5.013876
      vertex 0.782009 -0.210215 4.919331
      vertex 0.782009 -0.200636 5.013876
    endloop
  endfacet
  facet normal 0.000000 0.994906 -0.100803
    outer loop
      vertex 0.824423 -0.210215 4.919331
      vertex 0.782009 -0.210215 4.919331
      vertex 0.824423 -0.200636 5.013876
    endloop
  endfacet
  facet normal 1.000000 -0.000000 0.000000
    outer loop
      vertex 0.824423 -0.243050 5.013876
      vertex 0.824423 -0.210215 4.919331
      vertex 0.824423 -0.200636 5.013876
    endloop
  endfacet
  facet normal 1.000000 0.000000 -0.000000
    outer loop
      vertex 0.824423 -0.233471 4.919331
      vertex 0.824423 -0.210215 4.919331
      vertex 0.824423 -0.243050 5.013876
    endloop
  endfacet
  facet normal 0.000000 -0.994906 -0.100803
    outer loop
      vertex 0.782009 -0.243050 5.013876
      vertex 0.824423 -0.233471 4.919331
      vertex 0.824423 -0.243050 5.013876
    endloop
  endfacet
  facet normal 0.000000 -0.994906 -0.100803
    outer loop
      vertex 0.782009 -0.233471 4.919331
      vertex 0.824423 -0.233471 4.919331
      vertex 0.782009 -0.243050 5.013876
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex 0.824423 -0.243050 4.730239
      vertex 0.782009 -0.200636 4.730239
      vertex 0.824423 -0.200636 4.730239
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex 0.782009 -0.243050 4.730239
      vertex 0.782009 -0.200636 4.730239
      vertex 0.824423 -0.243050 4.730239
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex 0.782009 -0.243050 5.013876
      vertex 0.824423 -0.200636 5.013876
      vertex 0.782009 -0.200636 5.013876
    endloop
  endfacet
  facet normal 0.000000 -0.000000 1.000000
    outer loop
      vertex 0.824423 -0.243050 5.013876
      vertex 0.824423 -0.200636 5.013876
      vertex 0.782009 -0.243050 5.013876
    endloop
  endfacet
  facet normal 0.000000 -0.994906 0.100803
    outer loop
      vertex 0.782009 -0.233471 4.824785
      vertex 0.824423 -0.243050 4.730239
      vertex 0.824423 -0.233471 4.824785
    endloop
  endfacet
  facet normal 0.000000 -0.994906 0.100803
    outer loop
      vertex 0.782009 -0.243050 4.730239
      vertex 0.824423 -0.243050 4.730239
      vertex 0.782009 -0.233471 4.824785
    endloop
  endfacet
  facet normal 0.000000 -1.000000 0.000000
    outer loop
      vertex 0.782009 -0.233471 4.919331
      vertex 0.824423 -0.233471 4.824785
      vertex 0.824423 -0.233471 4.919331
    endloop
  endfacet
  facet normal 0.000000 -1.000000 0.000000
    outer loop
      vertex 0.782009 -0.233471 4.824785
      vertex 0.824423 -0.233471 4.824785
      vertex 0.782009 -0.233471 4.919331
    endloop
  endfacet
  facet normal 1.000000 -0.000000 0.000000
    outer loop
      vertex 0.824423 -0.233471 4.824785
      vertex 0.824423 -0.200636 4.730239
      vertex 0.824423 -0.210215 4.824785
    endloop
  endfacet
  facet normal 1.000000 0.000000 0.000000
    outer loop
      vertex 0.824423 -0.243050 4.730239
      vertex 0.824423 -0.200636 4.730239
      vertex 0.824423 -0.233471 4.824785
    endloop
  endfacet
  facet normal 1.000000 -0.000000 0.000000
    outer loop
      vertex 0.824423 -0.233471 4.919331
      vertex 0.824423 -0.210215 4.824785
      vertex 0.824423 -0.210215 4.919331
    endloop
  endfacet
  facet normal 1.000000 0.000000 0.000000
    outer loop
      vertex 0.824423 -0.233471 4.824785
      vertex 0.824423 -0.210215 4.824785
      vertex 0.824423 -0.233471 4.919331
    endloop
  endfacet
  facet normal 0.000000 0.994906 0.100803
    outer loop
      vertex 0.824423 -0.210215 4.824785
      vertex 0.782009 -0.200636 4.730239
      vertex 0.782009 -0.210215 4.824785
    endloop
  endfacet
  facet normal 0.000000 0.994906 0.100803
    outer loop
      vertex 0.824423 -0.200636 4.730239
      vertex 0.782009 -0.200636 4.730239
      vertex 0.824423 -0.210215 4.824785
    endloop
  endfacet
  facet normal 0.000000 1.000000 0.000000
    outer loop
      vertex 0.824423 -0.210215 4.919331
      vertex 0.782009 -0.210215 4.824785
      vertex 0.782009 -0.210215 4.919331
    endloop
  endfacet
  facet normal 0.000000 1.000000 -0.000000
    outer loop
      vertex 0.824423 -0.210215 4.824785
      vertex 0.782009 -0.210215 4.824785
      vertex 0.824423 -0.210215 4.919331
    endloop
  endfacet
  facet normal -1.000000 -0.000000 0.000000
    outer loop
      vertex 0.782009 -0.210215 4.824785
      vertex 0.782009 -0.243050 4.730239
      vertex 0.782009 -0.233471 4.824785
    endloop
  endfacet
  facet normal -1.000000 0.000000 0.000000
    outer loop
      vertex 0.782009 -0.200636 4.730239
      vertex 0.782009 -0.243050 4.730239
      vertex 0.782009 -0.210215 4.824785
    endloop
  endfacet
  facet normal -1.000000 -0.000000 0.000000
    outer loop
      vertex 0.782009 -0.210215 4.919331
      vertex 0.782009 -0.233471 4.824785
      vertex 0.782009 -0.233471 4.919331
    endloop
  endfacet
  facet normal -1.000000 0.000000 0.000000
    outer loop
      vertex 0.782009 -0.210215 4.824785
      vertex 0.782009 -0.233471 4.824785
      vertex 0.782009 -0.210215 4.919331
    endloop
  endfacet
  facet normal -1.000000 -0.000000 0.000000
    outer loop
      vertex 0.782009 -0.052187 5.013876
      vertex 0.782009 -0.085021 4.919331
      vertex 0.782009 -0.094601 5.013876
    endloop
  endfacet
  facet normal -1.000000 0.000000 0.000000
    outer loop
      vertex 0.782009 -0.061766 4.919331
      vertex 0.782009 -0.085021 4.919331
      vertex 0.782009 -0.052187 5.013876
    endloop
  endfacet
  facet normal 0.000000 0.994906 -0.100803
    outer loop
      vertex 0.824423 -0.052187 5.013876
      vertex 0.782009 -0.061766 4.919331
      vertex 0.782009 -0.052187 5.013876
    endloop
  endfacet
  facet normal 0.000000 0.994906 -0.100803
    outer loop
      vertex 0.824423 -0.061766 4.919331
      vertex 0.782009 -0.061766 4.919331
      vertex 0.824423 -0.052187 5.013876
    endloop
  endfacet
  facet normal 1.000000 -0.000000 0.000000
    outer loop
      vertex 0.824423 -0.094601 5.013876
      vertex 0.824423 -0.061766 4.919331
      vertex 0.824423 -0.052187 5.013876
    endloop
  endfacet
  facet normal 1.000000 0.000000 -0.000000
    outer loop
      vertex 0.824423 -0.085021 4.919331
      vertex 0.824423 -0.061766 4.919331
      vertex 0.824423 -0.094601 5.013876
    endloop
  endfacet
  facet normal 0.000000 -0.994906 -0.100803
    outer loop
      vertex 0.782009 -0.094601 5.013876
      vertex 0.824423 -0.085021 4.919331
      vertex 0.824423 -0.094601 5.013876
    endloop
  endfacet
  facet normal 0.000000 -0.994906 -0.100803
    outer loop
      vertex 0.782009 -0.085021 4.919331
      vertex 0.824423 -0.085021 4.919331
      vertex 0.782009 -0.094601 5.013876
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex 0.824423 -0.094601 4.730239
      vertex 0.782009 -0.052187 4.730239
      vertex 0.824423 -0.052187 4.730239
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex 0.782009 -0.094601 4.730239
      vertex 0.782009 -0.052187 4.730239
      vertex 0.824423 -0.094601 4.730239
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex 0.782009 -0.094601 5.013876
      vertex 0.824423 -0.052187 5.013876
      vertex 0.782009 -0.052187 5.013876
    endloop
  endfacet
  facet normal 0.000000 -0.000000 1.000000
    outer loop
      vertex 0.824423 -0.094601 5.013876
      vertex 0.824423 -0.052187 5.013876
      vertex 0.782009 -0.094601 5.013876
    endloop
  endfacet
  facet normal 0.000000 -0.994906 0.100803
    outer loop
      vertex 0.782009 -0.085021 4.824785
      vertex 0.824423 -0.094601 4.730239
      vertex 0.824423 -0.085021 4.824785
    endloop
  endfacet
  facet normal 0.000000 -0.994906 0.100803
    outer loop
      vertex 0.782009 -0.094601 4.730239
      vertex 0.824423 -0.094601 4.730239
      vertex 0.782009 -0.085021 4.824785
    endloop
  endfacet
  facet normal 0.000000 -1.000000 0.000000
    outer loop
      vertex 0.782009 -0.085021 4.919331
      vertex 0.824423 -0.085021 4.824785
      vertex 0.824423 -0.085021 4.919331
    endloop
  endfacet
  facet normal 0.000000 -1.000000 0.000000
    outer loop
      vertex 0.782009 -0.085021 4.824785
      vertex 0.824423 -0.085021 4.824785
      vertex 0.782009 -0.085021 4.919331
    endloop
  endfacet
  facet normal 1.000000 -0.000000 0.000000
    outer loop
      vertex 0.824423 -0.085021 4.824785
      vertex 0.824423 -0.052187 4.730239
      vertex 0.824423 -0.061766 4.824785
    endloop
  endfacet
  facet normal 1.000000 0.000000 0.000000
    outer loop
      vertex 0.824423 -0.094601 4.730239
      vertex 0.824423 -0.052187 4.730239
      vertex 0.824423 -0.085021 4.824785
    endloop
  endfacet
  facet normal 1.000000 -0.000000 0.000000
    outer loop
      vertex 0.824423 -0.085021 4.919331
      vertex 0.824423 -0.061766 4.824785
      vertex 0.824423 -0.061766 4.919331
    endloop
  endfacet
  facet normal 1.000000 0.000000 0.000000
    outer loop
      vertex 0.824423 -0.085021 4.824785
      vertex 0.824423 -0.061766 4.824785
      vertex 0.824423 -0.085021 4.919331
    endloop
  endfacet
  facet normal 0.000000 0.994906 0.100803
    outer loop
      vertex 0.824423 -0.061766 4.824785
      vertex 0.782009 -0.052187 4.730239
      vertex 0.782009 -0.061766 4.824785
    endloop
  endfacet
  facet normal 0.000000 0.994906 0.100803
    outer loop
      vertex 0.824423 -0.052187 4.730239
      vertex 0.782009 -0.052187 4.730239
      vertex 0.824423 -0.061766 4.824785
    endloop
  endfacet
  facet normal 0.000000 1.000000 0.000000
    outer loop
      vertex 0.824423 -0.061766 4.919331
      vertex 0.782009 -0.061766 4.824785
      vertex 0.782009 -0.061766 4.919331
    endloop
  endfacet
  facet normal 0.000000 1.000000 -0.000000
    outer loop
      vertex 0.824423 -0.061766 4.824785
      vertex 0.782009 -0.061766 4.824785
      vertex 0.824423 -0.061766 4.919331
    endloop
  endfacet
  facet normal -1.000000 -0.000000 0.000000
    outer loop
      vertex 0.782009 -0.061766 4.824785
      vertex 0.782009 -0.094601 4.730239
      vertex 0.782009 -0.085021 4.824785
    endloop
  endfacet
  facet normal -1.000000 0.000000 0.000000
    outer loop
      vertex 0.782009 -0.052187 4.730239
      vertex 0.782009 -0.094601 4.730239
      vertex 0.782009 -0.061766 4.824785
    endloop
  endfacet
  facet normal -1.000000 -0.000000 0.000000
    outer loop
      vertex 0.782009 -0.061766 4.919331
      vertex 0.782009 -0.085021 4.824785
      vertex 0.782009 -0.085021 4.919331
    endloop
  endfacet
  facet normal -1.000000 0.000000 0.000000
    outer loop
      vertex 0.782009 -0.061766 4.824785
      vertex 0.782009 -0.085021 4.824785
      vertex 0.782009 -0.061766 4.919331
    endloop
  endfacet
  facet normal -1.000000 -0.000000 0.000000
    outer loop
      vertex 0.782009 0.096263 5.013876
      vertex 0.782009 0.063428 4.919331
      vertex 0.782009 0.053849 5.013876
    endloop
  endfacet
  facet normal -1.000000 0.000000 0.000000
    outer loop
      vertex 0.782009 0.086684 4.919331
      vertex 0.782009 0.063428 4.919331
      vertex 0.782009 0.096263 5.013876
    endloop
  endfacet
  facet normal 0.000000 0.994906 -0.100803
    outer loop
      vertex 0.824423 0.096263 5.013876
      vertex 0.782009 0.086684 4.919331
      vertex 0.782009 0.096263 5.013876
    endloop
  endfacet
  facet normal 0.000000 0.994906 -0.100803
    outer loop
      vertex 0.824423 0.086684 4.919331
      vertex 0.782009 0.086684 4.919331
      vertex 0.824423 0.096263 5.013876
    endloop
  endfacet
  facet normal 1.000000 -0.000000 0.000000
    outer loop
      vertex 0.824423 0.053849 5.013876
      vertex 0.824423 0.086684 4.919331
      vertex 0.824423 0.096263 5.013876
    endloop
  endfacet
  facet normal 1.000000 0.000000 -0.000000
    outer loop
      vertex 0.824423 0.063428 4.919331
      vertex 0.824423 0.086684 4.919331
      vertex 0.824423 0.053849 5.013876
    endloop
  endfacet
  facet normal 0.000000 -0.994906 -0.100803
    outer loop
      vertex 0.782009 0.053849 5.013876
      vertex 0.824423 0.063428 4.919331
      vertex 0.824423 0.053849 5.013876
    endloop
  endfacet
  facet normal 0.000000 -0.994906 -0.100803
    outer loop
      vertex 0.782009 0.063428 4.919331
      vertex 0.824423 0.063428 4.919331
      vertex 0.782009 0.053849 5.013876
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex 0.824423 0.053849 4.730239
      vertex 0.782009 0.096263 4.730239
      vertex 0.824423 0.096263 4.730239
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex 0.782009 0.053849 4.730239
      vertex 0.782009 0.096263 4.730239
      vertex 0.824423 0.053849 4.730239
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex 0.782009 0.053849 5.013876
      vertex 0.824423 0.096263 5.013876
      vertex 0.782009 0.096263 5.013876
    endloop
  endfacet
  facet normal 0.000000 -0.000000 1.000000
    outer loop
      vertex 0.824423 0.053849 5.013876
      vertex 0.824423 0.096263 5.013876
      vertex 0.782009 0.053849 5.013876
    endloop
  endfacet
  facet normal 0.000000 -0.994906 0.100803
    outer loop
      vertex 0.782009 0.063428 4.824785
      vertex 0.824423 0.053849 4.730239
      vertex 0.824423 0.063428 4.824785
    endloop
  endfacet
  facet normal 0.000000 -0.994906 0.100803
    outer loop
      vertex 0.782009 0.053849 4.730239
      vertex 0.824423 0.053849 4.730239
      vertex 0.782009 0.063428 4.824785
    endloop
  endfacet
  facet normal 0.000000 -1.000000 0.000000
    outer loop
      vertex 0.782009 0.063428 4.919331
      vertex 0.824423 0.063428 4.824785
      vertex 0.824423 0.063428 4.919331
    endloop
  endfacet
  facet normal 0.000000 -1.000000 0.000000
    outer loop
      vertex 0.782009 0.063428 4.824785
      vertex 0.824423 0.063428 4.824785
      vertex 0.782009 0.063428 4.919331
    endloop
  endfacet
  facet normal 1.000000 -0.000000 0.000000
    outer loop
      vertex 0.824423 0.063428 4.824785
      vertex 0.824423 0.096263 4.730239
      vertex 0.824423 0.086684 4.824785
    endloop
  endfacet
  facet normal 1.000000 0.000000 0.000000
    outer loop
      vertex 0.824423 0.053849 4.730239
      vertex 0.824423 0.096263 4.730239
      vertex 0.824423 0.063428 4.824785
    endloop
  endfacet
  facet normal 1.000000 -0.000000 0.000000
    outer loop
      vertex 0.824423 0.063428 4.919331
      vertex 0.824423 0.086684 4.824785
      vertex 0.824423 0.086684 4.919331
    endloop
  endfacet
  facet normal 1.000000 0.000000 0.000000
    outer loop
      vertex 0.824423 0.063428 4.824785
      vertex 0.824423 0.086684 4.824785
      vertex 0.824423 0.063428 4.919331
    endloop
  endfacet
  facet normal 0.000000 0.994906 0.100803
    outer loop
      vertex 0.824423 0.086684 4.824785
      vertex 0.782009 0.096263 4.730239
      vertex 0.782009 0.086684 4.824785
    endloop
  endfacet
  facet normal 0.000000 0.994906 0.100803
    outer loop
      vertex 0.824423 0.096263 4.730239
      vertex 0.782009 0.096263 4.730239
      vertex 0.824423 0.086684 4.824785
    endloop
  endfacet
  facet normal 0.000000 1.000000 0.000000
    outer loop
      vertex 0.824423 0.086684 4.919331
      vertex 0.782009 0.086684 4.824785
      vertex 0.782009 0.086684 4.919331
    endloop
  endfacet
  facet normal 0.000000 1.000000 -0.000000
    outer loop
      vertex 0.824423 0.086684 4.824785
      vertex 0.782009 0.086684 4.824785
      vertex 0.824423 0.086684 4.919331
    endloop
  endfacet
  facet normal -1.000000 -0.000000 0.000000
    outer loop
      vertex 0.782009 0.086684 4.824785
      vertex 0.782009 0.053849 4.730239
      vertex 0.782009 0.063428 4.824785
    endloop
  endfacet
  facet normal -1.000000 0.000000 0.000000
    outer loop
      vertex 0.782009 0.096263 4.730239
      vertex 0.782009 0.053849 4.730239
      vertex 0.782009 0.086684 4.824785
    endloop
  endfacet
  facet normal -1.000000 -0.000000 0.000000
    outer loop
      vertex 0.782009 0.086684 4.919331
      vertex 0.782009 0.063428 4.824785
      vertex 0.782009 0.063428 4.919331
    endloop
  endfacet
  facet normal -1.000000 0.000000 0.000000
    outer loop
      vertex 0.782009 0.086684 4.824785
      vertex 0.782009 0.063428 4.824785
      vertex 0.782009 0.086684 4.919331
    endloop
  endfacet
  facet normal -1.000000 -0.000000 0.000000
    outer loop
      vertex 0.782009 0.244713 5.013876
      vertex 0.782009 0.211878 4.919331
      vertex 0.782009 0.202298 5.013876
    endloop
  endfacet
  facet normal -1.000000 0.000000 0.000000
    outer loop
      vertex 0.782009 0.235133 4.919331
      vertex 0.782009 0.211878 4.919331
      vertex 0.782009 0.244713 5.013876
    endloop
  endfacet
  facet normal 0.000000 0.994906 -0.100803
    outer loop
      vertex 0.824423 0.244713 5.013876
      vertex 0.782009 0.235133 4.919331
      vertex 0.782009 0.244713 5.013876
    endloop
  endfacet
  facet normal 0.000000 0.994906 -0.100803
    outer loop
      vertex 0.824423 0.235133 4.919331
      vertex 0.782009 0.235133 4.919331
      vertex 0.824423 0.244713 5.013876
    endloop
  endfacet
  facet normal 1.000000 -0.000000 0.000000
    outer loop
      vertex 0.824423 0.202298 5.013876
      vertex 0.824423 0.235133 4.919331
      vertex 0.824423 0.244713 5.013876
    endloop
  endfacet
  facet normal 1.000000 0.000000 -0.000000
    outer loop
      vertex 0.824423 0.211878 4.919331
      vertex 0.824423 0.235133 4.919331
      vertex 0.824423 0.202298 5.013876
    endloop
  endfacet
  facet normal 0.000000 -0.994906 -0.100803
    outer loop
      vertex 0.782009 0.202298 5.013876
      vertex 0.824423 0.211878 4.919331
      vertex 0.824423 0.202298 5.013876
    endloop
  endfacet
  facet normal 0.000000 -0.994906 -0.100803
    outer loop
      vertex 0.782009 0.211878 4.919331
      vertex 0.824423 0.211878 4.919331
      vertex 0.782009 0.202298 5.013876
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex 0.824423 0.202298 4.730239
      vertex 0.782009 0.244713 4.730239
      vertex 0.824423 0.244713 4.730239
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex 0.782009 0.202298 4.730239
      vertex 0.782009 0.244713 4.730239
      vertex 0.824423 0.202298 4.730239
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex 0.782009 0.202298 5.013876
      vertex 0.824423 0.244713 5.013876
      vertex 0.782009 0.244713 5.013876
    endloop
  endfacet
  facet normal 0.000000 -0.000000 1.000000
    outer loop
      vertex 0.824423 0.202298 5.013876
      vertex 0.824423 0.244713 5.013876
      vertex 0.782009 0.202298 5.013876
    endloop
  endfacet
  facet normal 0.000000 -0.994906 0.100803
    outer loop
      vertex 0.782009 0.211878 4.824785
      vertex 0.824423 0.202298 4.730239
      vertex 0.824423 0.211878 4.824785
    endloop
  endfacet
  facet normal 0.000000 -0.994906 0.100803
    outer loop
      vertex 0.782009 0.202298 4.730239
      vertex 0.824423 0.202298 4.730239
      vertex 0.782009 0.211878 4.824785
    endloop
  endfacet
  facet normal 0.000000 -1.000000 0.000000
    outer loop
      vertex 0.782009 0.211878 4.919331
      vertex 0.824423 0.211878 4.824785
      vertex 0.824423 0.211878 4.919331
    endloop
  endfacet
  facet normal 0.000000 -1.000000 0.000000
    outer loop
      vertex 0.782009 0.211878 4.824785
      vertex 0.824423 0.211878 4.824785
      vertex 0.782009 0.211878 4.919331
    endloop
  endfacet
  facet normal 1.000000 -0.000000 0.000000
    outer loop
      vertex 0.824423 0.211878 4.824785
      vertex 0.824423 0.244713 4.730239
      vertex 0.824423 0.235133 4.824785
    endloop
  endfacet
  facet normal 1.000000 0.000000 0.000000
    outer loop
      vertex 0.824423 0.202298 4.730239
      vertex 0.824423 0.244713 4.730239
      vertex 0.824423 0.211878 4.824785
    endloop
  endfacet
  facet normal 1.000000 -0.000000 0.000000
    outer loop
      vertex 0.824423 0.211878 4.919331
      vertex 0.824423 0.235133 4.824785
      vertex 0.824423 0.235133 4.919331
    endloop
  endfacet
  facet normal 1.000000 0.000000 0.000000
    outer loop
      vertex 0.824423 0.211878 4.824785
      vertex 0.824423 0.235133 4.824785
      vertex 0.824423 0.211878 4.919331
    endloop
  endfacet
  facet normal 0.000000 0.994906 0.100803
    outer loop
      vertex 0.824423 0.235133 4.824785
      vertex 0.782009 0.244713 4.730239
      vertex 0.782009 0.235133 4.824785
    endloop
  endfacet
  facet normal 0.000000 0.994906 0.100803
    outer loop
      vertex 0.824423 0.244713 4.730239
      vertex 0.782009 0.244713 4.730239
      vertex 0.824423 0.235133 4.824785
    endloop
  endfacet
  facet normal 0.000000 1.000000 0.000000
    outer loop
      vertex 0.824423 0.235133 4.919331
      vertex 0.782009 0.235133 4.824785
      vertex 0.782009 0.235133 4.919331
    endloop
  endfacet
  facet normal 0.000000 1.000000 -0.000000
    outer loop
      vertex 0.824423 0.235133 4.824785
      vertex 0.782009 0.235133 4.824785
      vertex 0.824423 0.235133 4.919331
    endloop
  endfacet
  facet normal -1.000000 -0.000000 0.000000
    outer loop
      vertex 0.782009 0.235133 4.824785
      vertex 0.782009 0.202298 4.730239
      vertex 0.782009 0.211878 4.824785
    endloop
  endfacet
  facet normal -1.000000 0.000000 0.000000
    outer loop
      vertex 0.782009 0.244713 4.730239
      vertex 0.782009 0.202298 4.730239
      vertex 0.782009 0.235133 4.824785
    endloop
  endfacet
  facet normal -1.000000 -0.000000 0.000000
    outer loop
      vertex 0.782009 0.235133 4.919331
      vertex 0.782009 0.211878 4.824785
      vertex 0.782009 0.211878 4.919331
    endloop
  endfacet
  facet normal -1.000000 0.000000 0.000000
    outer loop
      vertex 0.782009 0.235133 4.824785
      vertex 0.782009 0.211878 4.824785
      vertex 0.782009 0.235133 4.919331
    endloop
  endfacet
  facet normal -1.000000 -0.000000 0.000000
    outer loop
      vertex 0.782009 0.393162 5.013876
      vertex 0.782009 0.360327 4.919331
      vertex 0.782009 0.350748 5.013876
    endloop
  endfacet
  facet normal -1.000000 0.000000 0.000000
    outer loop
      vertex 0.782009 0.383583 4.919331
      vertex 0.782009 0.360327 4.919331
      vertex 0.782009 0.393162 5.013876
    endloop
  endfacet
  facet normal 0.000000 0.994906 -0.100803
    outer loop
      vertex 0.824423 0.393162 5.013876
      vertex 0.782009 0.383583 4.919331
      vertex 0.782009 0.393162 5.013876
    endloop
  endfacet
  facet normal 0.000000 0.994906 -0.100803
    outer loop
      vertex 0.824423 0.383583 4.919331
      vertex 0.782009 0.383583 4.919331
      vertex 0.824423 0.393162 5.013876
    endloop
  endfacet
  facet normal 1.000000 -0.000000 0.000000
    outer loop
      vertex 0.824423 0.350748 5.013876
      vertex 0.824423 0.383583 4.919331
      vertex 0.824423 0.393162 5.013876
    endloop
  endfacet
  facet normal 1.000000 0.000000 -0.000000
    outer loop
      vertex 0.824423 0.360327 4.919331
      vertex 0.824423 0.383583 4.919331
      vertex 0.824423 0.350748 5.013876
    endloop
  endfacet
  facet normal 0.000000 -0.994906 -0.100803
    outer loop
      vertex 0.782009 0.350748 5.013876
      vertex 0.824423 0.360327 4.919331
      vertex 0.824423 0.350748 5.013876
    endloop
  endfacet
  facet normal 0.000000 -0.994906 -0.100803
    outer loop
      vertex 0.782009 0.360327 4.919331
      vertex 0.824423 0.360327 4.919331
      vertex 0.782009 0.350748 5.013876
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex 0.824423 0.350748 4.730239
      vertex 0.782009 0.393162 4.730239
      vertex 0.824423 0.393162 4.730239
    endloop
  endfacet
  facet normal 0.000000 0.000000 -1.000000
    outer loop
      vertex 0.782009 0.350748 4.730239
      vertex 0.782009 0.393162 4.730239
      vertex 0.824423 0.350748 4.730239
    endloop
  endfacet
  facet normal 0.000000 0.000000 1.000000
    outer loop
      vertex 0.782009 0.350748 5.013876
      vertex 0.824423 0.393162 5.013876
      vertex 0.782009 0.393162 5.013876
    endloop
  endfacet
  facet normal 0.000000 -0.000000 1.000000
    outer loop
      vertex 0.824423 0.350748 5.013876
      vertex 0.824423 0.393162 5.013876
      vertex 0.782009 0.350748 5.013876
    endloop
  endfacet
  facet normal 0.000000 -0.994906 0.100803
    outer loop
      vertex 0.782009 0.360327 4.824785
      vertex 0.824423 0.350748 4.730239
      vertex 0.824423 0.360327 4.824785
    endloop
  endfacet
  facet normal 0.000000 -0.994906 0.100803
    outer loop
      vertex 0.782009 0.350748 4.730239
      vertex 0.824423 0.350748 4.730239
      vertex 0.782009 0.360327 4.824785
    endloop
  endfacet
  facet normal 0.000000 -1.000000 0.000000
    outer loop
      vertex 0.782009 0.360327 4.919331
      vertex 0.824423 0.360327 4.824785
      vertex 0.824423 0.360327 4.919331
    endloop
  endfacet
  facet normal 0.000000 -1.000000 0.000000
    outer loop
      vertex 0.782009 0.360327 4.824785
      vertex 0.824423 0.360327 4.824785
      vertex 0.782009 0.360327 4.919331
    endloop
  endfacet
  facet normal 1.000000 -0.000000 0.000000
    outer loop
      vertex 0.824423 0.360327 4.824785
      vertex 0.824423 0.393162 4.730239
      vertex 0.824423 0.383583 4.824785
    endloop
  endfacet
  facet normal 1.000000 0.000000 0.000000
    outer loop
      vertex 0.824423 0.350748 4.730239
      vertex 0.824423 0.393162 4.730239
      vertex 0.824423 0.360327 4.824785
    endloop
  endfacet
  facet normal 1.000000 -0.000000 0.000000
    outer loop
      vertex 0.824423 0.360327 4.919331
      vertex 0.824423 0.383583 4.824785
      vertex 0.824423 0.383583 4.919331
    endloop
  endfacet
  facet normal 1.000000 0.000000 0.000000
    outer loop
      vertex 0.824423 0.360327 4.824785
      vertex 0.824423 0.383583 4.824785
      vertex 0.824423 0.360327 4.919331
    endloop
  endfacet
  facet normal 0.000000 0.994906 0.100803
    outer loop
      vertex 0.824423 0.383583 4.824785
      vertex 0.782009 0.393162 4.730239
      vertex 0.782009 0.383583 4.824785
    endloop
  endfacet
  facet normal 0.000000 0.994906 0.100803
    outer loop
      vertex 0.824423 0.393162 4.730239
      vertex 0.782009 0.393162 4.730239
      vertex 0.824423 0.383583 4.824785
    endloop
  endfacet
  facet normal 0.000000 1.000000 0.000000
    outer loop
      vertex 0.824423 0.383583 4.919331
      vertex 0.782009 0.383583 4.824785
      vertex 0.782009 0.383583 4.919331
    endloop
  endfacet
  facet normal 0.000000 1.000000 -0.000000
    outer loop
      vertex 0.824423 0.383583 4.824785
      vertex 0.782009 0.383583 4.824785
      vertex 0.824423 0.383583 4.919331
    endloop
  endfacet
  facet normal -1.000000 -0.000000 0.000000
    outer loop
      vertex 0.782009 0.383583 4.824785
      vertex 0.782009 0.350748 4.730239
      vertex 0.782009 0.360327 4.824785
    endloop
  endfacet
  facet normal -1.000000 0.000000 0.000000
    outer loop
      vertex 0.782009 0.393162 4.730239
      vertex 0.782009 0.350748 4.730239
      vertex 0.782009 0.383583 4.824785
    endloop
  endfacet
  facet normal -1.000000 -0.000000 0.000000
    outer loop
      vertex 0.782009 0.383583 4.919331
      vertex 0.782009 0.360327 4.824785
      vertex 0.782009 0.360327 4.919331
    endloop
  endfacet
  facet normal -1.000000 0.000000 0.000000
    outer loop
      vertex 0.782009 0.383583 4.824785
      vertex 0.782009 0.360327 4.824785
      vertex 0.782009 0.383583 4.919331
    endloop
  endfacet
endsolid Mesh

```
Modelo de un faro realizado por mí en Blender (aprovechando la PEC2 de Gráficos 3D) exportado `.stl`, formato que Markdown permite incrustar como un bloque de código y mostrar con un vistor interactivo
</details>

Un render de una escena de Blender donde la luz se calcula con trazado de rayos, la textura se genera con pintura digital y el encuadre responde a una decisión cinematográfica ya se acerca más al concepto de hibridación. 

Si todo esto lo añadimos a una experiencia interactiva en Godot, pasamos de ver una previsualización de un proyecto a poderlo visitar, pasear por sus habitaciones, tener noción de la escala real, de la incidencia de la luz... nos permite vivir dentro de nuestro proyecto arquitectónico.

![Previsualización en GIF de Architectural visualization in Godot](recursos/Architectural_visualisation_in_Godot.gif)
[Ver "Architectural visualization in Godot" en YouTube](https://www.youtube.com/watch?v=w0Z65WTY2yA)

Antes del software, cada medio tenía su hardware y sus técnicas estaban atadas a él: la fotografía dependía de la película, el dibujo arquitectónico del papel y lo más parecido a adelantar una previsualización de un proyecto de arquitectura pasaba por realizar una maqueta física. 

El software rompe esa atadura porque lo que se simula no es el medio en sí, sino "sus herramientas e interfaces". Cuando Blender ofrece un motor de path tracing (Cycles), con shaders e iluminación HDR, traduce a algoritmos técnicas de la fotografía de arquitectura. 

Cuando Godot importa ese modelo, genera geometría de colisión y definimos unos controles de movimiento y de cámara para que el entorno sea navegable, traduce a algoritmos la experiencia corporal de recorrer un edificio. 

### El entorno arquitectónico interactivo como "especie" nueva

Manovich advierte que la hibridación no produce una suma mecánica: produce **nuevas especies**. 

El render fotorrealista no es una fotografía de un edificio inexistente, ni un dibujo coloreado, ni un fotograma de cine. La combinación Blender + Godot produce una especie aún más extraña: el **entorno arquitectónico interactivo**, un espacio que responde al usuario. Esto es mucho más que la suma de sus partes.

Volvamos a tomar como ejemplo la "geometría de colisión" como el "eje técnico" que permite esa interacción, algo que no existe en un modelo *CAD* de un edificio, pero es indispensable para definir que no nos caigamos por el suelo o evitar que atravesemos paredes. Esa geometría no pertenece ni a la arquitectura, ni a la fotografía, ni al cine: pertenece a la nueva especie híbrida. 

Un estudio sobre Archviz en fachadas encontró que el 80% de los profesionales usa renders estáticos para interactuar con clientes y que el realismo mejora la percepción de materialidad en un 80% de los casos (Aliaga Contreras, 2023: 80). Godot no elimina esa función, la amplía.


La tesis de Manovich es que el software ha reemplazado un sinfín de tecnologías físicas y se ha convertido en el motor universal de la cultura contemporánea (Manovich, 2013). 
El arquitecto de Archviz que hoy crea una visita virtual ya no dibuja ni fotografía, **edita técnicas**. Selecciona un algoritmo de iluminación en Cycles, otro de materiales, otro de colisión en Godot, y los combina en una escena que no existía antes de esa combinación. Manovich habla de "remezclabilidad": la remezcla se aplica "tanto a los contenidos como a las técnicas, métodos de trabajo y vías de representación y expresión" (Manovich, 2013). El proceso Blender → Godot es remezcla profunda aplicada a la arquitectura. El resultado no es la suma de los medios que entraron en su creación, sino una especie nueva que ya no puede reducirse a ninguno de ellos.

### Diagrama de la hibridación en el Archviz

En el siguiente diagrama, aprovechando las posibilidades de Markdown para incrustar diagramas escritos en código _Mermaid_, intento ilustrar los conceptos comentados anteriormente sobre proceso de hibridación descrito por Manovich aplicado al proceso Blender → Godot. Los medios "padre" (arquitectura, fotografía, cine, programación) no se suman sin más: sus técnicas se liberan del hardware, se traducen a software y se fusionan en una nueva especie (el entorno arquitectónico interactivo). 

```mermaid
flowchart TD
    subgraph MEDIOS_PADRE["Medios padre (técnicas atadas a hardware)"]
        A[Arquitectura<br/>geometría, CAD, escala]
        B[Fotografía<br/>iluminación, materiales PBR, cámara]
        C[Cine<br/>encuadre, narrativa espacial, movimiento]
        D[Programación<br/>lógica, interacción, tiempo real]
    end

    subgraph LIBERACION["Liberación del hardware → traducción a software"]
        A --> A1[Modelado paramétrico<br/>Blender / Python]
        B --> B1[Path tracing Cycles<br/>PBR shaders / HDR]
        C --> C1[Encuadre y cámara<br/>escena 3D / animación]
        D --> D1[Scripting GDScript<br/>física / colisiones]
    end

    subgraph FUSION["Fusión en el meta-medio (Blender → Godot)"]
        A1 --> E[Escena híbrida<br/>modelo + materiales + luz + lógica]
        B1 --> E
        C1 --> E
        D1 --> E
    end

    E --> F[Nueva especie:<br/>entorno arquitectónico interactivo]
    F --> G[Render estático<br/>fotorrealista]
    F --> H[Entorno navegable<br/>en tiempo real]
    F --> I[Geometría de colisión<br/>eje técnico de la interacción]

    
```
---
## Uso de IA
- Se ha hecho uso del LLM DeepSeek como soporte en la búsqueda de entrevistas, artículos y trabajos relacionados con los dos temas tratados.
---

## Referencias y Bibliografía

- Manovich, Lev. (2013). **El Software toma el mando**. Barcelona: Editorial UOC. 

- Gea, Miguel. (2022). **Herramientas y metodología crowdsourcing para la participación y creación colectiva de conocimiento abierto**. https://github.com/mgea/CCpapers/tree/main/MetodologiaCrowdsourcing

- Aliaga Contreras, F. R. (2023) *Archviz como herramienta proyectual y de interacción para el diseño de fachadas residenciales caso "Urbanización Alto La Merced" - Huancayo*. Tesis de grado. Universidad Peruana Los Andes. https://hdl.handle.net/20.500.12848/5304

- SoundCloud Stories (2026). Sound Advice: DJ_Dave. https://soundcloud.com/stories/post/dj-dave-interview-sound-advice

- NPR (2026). DJ_Dave's Hardcore Software is code you can dance to. https://www.npr.org/2026/10/05/nx-s1-5904548/dj-daves-hardcore-software-is-code-you-can-dance-to
