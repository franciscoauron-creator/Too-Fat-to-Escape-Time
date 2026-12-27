# Too Fat to Escape Time: diseño de la primera versión

Aprobado por el autor el 27-12-2026 ("Sí, los 5 mapas / lo quiero en unity").

## Qué es y para qué
Roguelike 2D de vista lateral, estilo retro de 32 bits. Los dioses acabaron con toda la vida
menos la de un ratoncito, que se enfrenta a grandes entidades fuera del tiempo.
Supuesto (sin confirmar): es para jugarlo y enseñarlo.

## Reglas
- 25 dimensiones en total. Esta versión trae 5 y deja sitio para las otras 20.
- Ganar una dimensión: pasas a la siguiente empezando de cero (sin mejoras).
- Morir (sin vida o sin oxígeno): repites la misma dimensión.
- El fondo se mueve de alguna manera al ritmo de la música.

## Dimensiones
1. Cordones de Plata Enredados: cuerdas astrales; bichos con látigo que te arrastran; el tirón del nudo te devuelve al principio.
2. Umbral del Bostezo Cósmico: violeta; parkour a contrarreloj, solo se avanza exhalando; burbujas de oxígeno; bichos.
3. Nebulosa del Ego Hinchado: senda arcoíris; bichos que lanzan meteoritos; los pensamientos se solidifican en asteroides que bloquean.
4. Registros Akáshicos (Sección de Quejas): pergaminos flotantes; enemigos de pergamino de bambú; caen tomos de karma.
5. Mar de la Parálisis del Sueño: vas más lento; suelo de queso muy espeso; enemigos bolas de queso podrido.

## Propuestas de Claude, aceptadas con el diseño (se pueden cambiar)
- Teclado: correr, saltar, atacar.
- Una gran entidad como jefe al final de cada dimensión.
- El ratón usa sprites pixelados sacados del modelo 3D.
- Las dos pistas de música entregadas se alternan.

## Material recibido
- Modelo GLB: 37 huesos, sin animaciones, sin textura de color (solo relieve). Hay que animarlo y colorearlo.
- Música: un WAV (64 s) y un MP3 (79 s).

## Enfoques
- Navegador (Phaser): se podría probar desde la nube y compartir con un enlace. Descartado.
- **Unity (elegido por el autor).** Contrapartida: en la nube no hay editor de Unity, así que
  compilar y probar tiene que hacerse en el ordenador del autor.

## Fuera de esta versión
Las otras 20 dimensiones, móvil, multijugador, mejoras permanentes.

## A criterio de quien lo construya
Unity 6 con URP 2D y cámara pixel perfect; destino PC. Arquitectura, números de equilibrio y arte provisional.
