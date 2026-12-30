# Te guardé un lugar

**Plega.Movel · Sofía, vocera digital**

Coderhouse · Creación de contenido con AI · Módulo 4 · Ejercicio práctico de creación de voceros digitales personalizados

[**Descargar el video final (MP4)**](output/sofia-te-guarde-un-lugar.mp4?raw=true) · [Ver el archivo en GitHub](output/sofia-te-guarde-un-lugar.mp4)

**42.432 segundos · 720 × 1280 px · 9:16 · 24 fps · 1,018 fotogramas**

<p align="center">
  <a href="assets/sofia.png"><img src="assets/sofia.png" width="244" alt="Sofía mira a cámara en una terraza, con la jarra de jamaica y los vasos amarillos al fondo."></a>
</p>

¿Qué haces cuando llegan más invitados de los que esperabas? Elegí que Sofía nos recibiera con un lugar ya reservado. Ese gesto explica lo que tienen en común una comida familiar, un salón de eventos y un negocio de renta. En los tres casos, alguien quiere que todos puedan sentarse. Plega.Movel ayuda a elegir las sillas, mesas y tablones para que nadie se quede sin lugar.

## Archivos del ejercicio

| Archivo | Qué se puede revisar |
| --- | --- |
| [Retrato de Sofía](assets/sofia.png) | PNG de 936 × 1664 px. Es la imagen de referencia que usé en las dos tomas. |
| [Locución sin música](assets/sofia-voz.wav?raw=true) | WAV, 42.432 s. Conserva la voz sintética, las respiraciones y el ambiente del patio después de la edición. |
| [Guitarra de Sound](assets/sound-guitarra.wav?raw=true) | WAV, 42.417 s. Es la pista que entró en CapCut, ya recortada y antes del ajuste de volumen. |
| [Video final](output/sofia-te-guarde-un-lugar.mp4) | MP4 con la actuación, la voz y la música integradas. |

## Del guion del módulo 2 a la bienvenida

El guion nació de la narrativa maestra de la Biblia de contenidos. Lo revisé en varias etapas. Conservé estas tres indicaciones de escritura y revisión, resumidas a partir de las distintas versiones.

1. **Conservar la historia.** Mantener la narrativa de Plega.Movel y sus tres públicos. Retirar la oración sobre condiciones comerciales para centrar el mensaje en cómo hacerle lugar a alguien más.
2. **Darle una entrada a Sofía.** Abrir con un saludo breve en primera persona. Hacer que quien mira se sienta recibido antes de plantear el problema.
3. **Ajustar el tiempo.** Unir el saludo directamente con la situación familiar. Dejar un momento para sonreír al citar al invitado y una pausa al pasar del salón al negocio de renta.

Conservé 89 palabras de la narrativa y añadí ocho de bienvenida. El texto final, de **97 palabras**, se escucha a un promedio de 137 palabras por minuto, incluidas las pausas.

### Guion narrado

> ¡Hola, soy Sofía! Pásale, te guardé un lugar.
>
> Cuando invitas a tu familia a comer, lo último que quieres escuchar es «yo como parado».
>
> En tu salón de eventos, apenas terminas de montar la última mesa y te preguntan si caben diez invitados más.
>
> Y en tu negocio de renta, ese cliente importante te pide el triple de las sillas que tienes en bodega.
>
> En Plega.Movel te ayudamos a que nadie se quede sin lugar.
>
> Te escuchamos y te ayudamos a elegir las sillas, mesas y tablones que necesitas para transformar tu espacio en eso que imaginas.

## Cómo construí a la vocera

**Imagen y actuación.** Usé el retrato de estudio, el plano medio y las vistas de cuerpo completo del módulo 3 para mantener los rasgos de Sofía. La coleta despeja los ojos y las arracadas de rombo. La blusa negra destaca contra el muro claro. La cámara a la altura de los ojos y la luz lateral dejan ver la boca y los pequeños gestos. El agua de jamaica y los dos vasos amarillos sugieren que alguien ya esperaba a la visita.

**Voz.** Busqué un registro medio, cálido y claro, con acento de la Ciudad de México. Quería una sonrisa al decir «Pásale», humor al citar «yo como parado» y seguridad al ofrecer ayuda. Al escuchar las primeras pruebas de locución por separado, sentí que cambiaba poco la intención entre esas frases. Elegí generar el habla y los gestos juntos.

**Sincronización.** Usé Seedance 2.6 estándar en Scenario como herramienta equivalente para el avatar con voz nativa. En las dos tomas activé `Generate Audio`, cargué la misma foto en `Reference Images` y dejé vacío `Reference Audio`. El texto y la duración guiaron el ritmo. No cloné voces ni usé ElevenLabs o HeyGen. Extraje el WAV de la narración ya corregida, antes de añadir la música, para poder evaluar la dicción y compararla con el video.

| Toma | Duración original | Dirección |
| --- | ---: | --- |
| 1 | 20 s | Recibir a la visita, reconocer el apuro familiar y levantar apenas las cejas ante «diez invitados más». |
| 2 | 24 s | Retomar con una media sonrisa, destacar «el triple» y cerrar mirando al objetivo. |

### Qué ajusté al unir las tomas

- **Pronunciación.** En el segundo prompt separé y acentué el nombre para guiar su lectura. Después corregí tres sonidos con fragmentos de la propia actuación. Tomé la d de «negocio de renta» para «bodega», la sílaba «ve» de «eventos» para Plega.Movel y la n de «nadie» para «tablones». Mantuve la duración de las frases y la animación original de los labios.
- **Continuidad.** Amplié la primera toma un 2.1 % para igualar el encuadre. En Penumbra Studio retiré 38 fotogramas de la pausa entre las dos tomas. Para suavizar el cambio de postura entre F445 y F446, a los 18.58 s, compensé el movimiento por zonas durante 11 fotogramas. Revisé a velocidad normal y cuadro a cuadro la mirada, el parpadeo y la boca. En cámara lenta aún se aprecia una pequeña variación en la sonrisa.
- **Música.** Pedí a Sound una pieza instrumental de 44 segundos en 4/4 a 90 pulsos por minuto. La guitarra de nylon responde al saludo sin ocupar cada pausa. Recorté la cola tras el último acorde, mantuve la voz a su nivel original y ajusté el volumen de la pista musical a **−12 dB** en CapCut. Usé la recomendación de volumen del ejercicio como orientación y comprobé el balance por escucha y medición.
- **Salida.** Exporté la mezcla en WAV desde CapCut y la integré con FFmpeg en AAC estéreo a 48 kHz. Copié el flujo de video H.264 sin recomprimirlo. El montaje conserva los 1,018 fotogramas de la edición corta.

### Cómo comprobé la mezcla

Escuché el saludo, el corte, el nombre de la marca cerca del segundo 27 y la frase final. La voz con ambiente midió −18.0 LUFS integrados y la música ajustada, −34.8 LUFS. Esa diferencia de 16.8 LU deja la narración al frente. La mezcla tiene un pico real de −1.5 dBTP. Comprobé en cinco puntos que la voz no se desplazara al añadir la música.

## Prompts originales de producción

Los apartados desplegables reproducen las solicitudes de imagen, voz, actuación y música. En los prompts de video, `@image1` corresponde al [retrato de Sofía](assets/sofia.png). La escritura fonética del segundo diálogo solo guía la pronunciación. La grafía de la marca es **Plega.Movel**.

<details>
<summary>Imagen de Sofía · ImageGen · retrato vertical</summary>

> Haz una sola fotografía vertical 9:16, a toda sangre, en alta resolución. Un fotograma editorial realista de Sofía, la única persona en la escena, en el corredor abierto de una terraza familiar en México. Es el instante en que reconoce a quien acaba de llegar y está a punto de saludarlo. Queremos sentir que nos ha guardado un lugar. Sin palabras impresas.
>
> Identidad de Sofía. Las tres imágenes adjuntas muestran a la misma mujer adulta. Usa exclusivamente su identidad y vestuario. La primera, especialmente el rostro grande de la izquierda en el retrato de estudio, manda sobre todo lo demás para la geometría de la cara, las facciones y las arracadas. La segunda precisa el pelo y la caída de la ropa, la tercera las proporciones y el corte de las prendas. Preserva el parecido exacto, edad, óvalo, pómulos y barbilla, cejas oscuras bien definidas, ojos avellana en forma de almendra con delineado fino, nariz y forma de la sonrisa. Pecas naturales sobre puente de la nariz y mejillas, textura de piel real. Cabello castaño muy oscuro, coleta alta con fleco lateral, dos mechones finos junto al rostro y el largo de la coleta cae detrás de su hombro izquierdo. Despeja las dos orejas. De cada lóbulo cuelga exactamente una arracada pequeña de oro, una bolita de oro unida a la punta superior de un único rombo de contorno fino y centro completamente hueco. Ambas enteras y visibles, del mismo tamaño que en el retrato. Sin otros accesorios. Blusa negra ajustada de punto mate de cuello alto corto y mangas tres cuartos, fajada en la falda negra de cintura alta con exactamente dos hebillas rectangulares pequeñas una sobre otra al costado derecho de Sofía, a la izquierda del espectador.
>
> Plano medio auténtico desde la cintura. El encuadre termina un poco debajo de la segunda hebilla, por la cadera alta. Deja un 8 % de aire libre por encima del punto más alto de la coleta, toda la cabeza dentro del cuadro y margen a los lados de los hombros. Cámara a la altura de sus ojos, perspectiva natural de un 50 mm. Su rostro ligeramente a la izquierda del eje, casi frontal, mira directo al objetivo con la complicidad de quien acaba de ver a una amiga. Se ha vuelto al escucharla, conserva un hombro suavemente adelantado, brazos sueltos abajo, manos fuera de cuadro. Sonrisa pequeña que empieza en la mirada, comisuras apenas elevadas, labios relajados y apenas entreabiertos al tomar aire antes de hablar. Boca, mejillas y mandíbula totalmente despejadas. Expresión viva, muy cercana y tranquila.
>
> Lugar inédito. Al fondo, el costado de una azotea habitable entre dos construcciones bajas, un pasillo en diagonal con un tramo de escalera exterior de barro cocido que se pierde hacia la izquierda y un pretil ancho de cal color arena a la derecha. En profundidad asoman las copas verde olivo de un árbol de guayaba y una pared lejana de arcilla asoleada. En la franja libre a la derecha de Sofía, a la altura del codo, sobre el pretil y con escala discreta, una jarra de vidrio soplado medio llena de agua de jamaica fucsia a contraluz y dos vasitos de peltre amarillo juntos, uno aún boca abajo, reservado para quien llega. Este pequeño rastro de la reunión se intuye suavemente fuera de foco. Una hoja desenfocada en una esquina inferior. Arquitectura y fondo completamente nuevos, sin muebles, sin personas adicionales, sin flores, adornos ni letreros.
>
> Luz de una tarde clara que entra de lado por la izquierda, rebote suave de la cal que ilumina el otro lado de la cara. Ambos ojos nítidos con un reflejo de luz, matices neutros de piel sin dominante rojiza. Un filo cálido sobre el pelo lo separa del fondo. Las sombras fuertes y diagonales caen solo en la arquitectura. Detalle en las telas negras, luz contenida, fondo con distancia y desenfoque óptico moderado. Una sola toma en un solo espacio, sin duplicar a Sofía, sin divisiones, sin recuadros, sin marcas ni logotipos.
>
> Fotografía editorial con la intimidad de una foto familiar en México. Dale al espacio tanto peso como al mueble. Sobre tonos de arcilla, arena y verde olivo, junta el amarillo de Plega.Movel (#FFB821) con rosa bugambilia, fucsia o violeta en un detalle que cuente qué pasó en la fiesta. Luz natural cálida y lateral, con sombras profundas que tiñen pisos y muros. Encuadre espontáneo y descentrado, diagonales y primer plano desenfocado. Texturas de cal y barro, grano fino y acabado natural, sin texto.

</details>

<details>
<summary>Toma 1 · Seedance 2.6 · 20 s · bienvenida, hogar y salón</summary>

> Sofía habla a cámara en un solo plano medio vertical 9:16 de 20 segundos. @image1 define a Sofía y la terraza durante toda la toma. Cámara fija a la altura de los ojos. Conserva el encuadre, la coleta alta completa y el fleco lateral, pecas, ojos avellana, arracadas de rombo hueco bajo una bolita de oro, blusa negra de manga tres cuartos y falda negra de dos hebillas. Mantén la escalera a la izquierda, jarra de jamaica y vasos amarillos a la derecha, luz lateral estable, sin mobiliario. Ella sola. Boca despejada, manos abajo, movimiento mínimo.
>
> Voz nativa de Sofía en español de México. Joven adulta de la Ciudad de México, voz cálida de registro medio, clara, espontánea y expresiva. Habla con la confianza de una anfitriona que recibe a una amiga. Solo se escucha a Sofía en un ambiente silencioso, con labios perfectamente sincronizados. Ritmo conversacional con pausas naturales, dicción clara. Dice exactamente una vez todo el diálogo entre llaves.
> {¡Hola, soy Sofía! Pásale, te guardé un lugar. Cuando invitas a tu familia a comer, lo último que quieres escuchar es «yo como parado». En tu salón de eventos, apenas terminas de montar la última mesa y te preguntan si caben diez invitados más.}
>
> Al inicio reconoce a su visita y sonríe al invitarla a pasar. Da un leve matiz de humor a la frase de comer de pie sin cambiar de voz. Levanta apenas las cejas ante los diez invitados. Termina la frase con mirada directa, hombros relajados y una media sonrisa, en una breve pausa para enlazar.
> Mantén la continuidad de los elementos de la escena durante la toma. Aplica el bloque de estilo a todos los fotogramas.
>
> Fotografía editorial con la intimidad de una foto familiar en México. Dale al espacio tanto peso como al mueble. Sobre tonos de arcilla, arena y verde olivo, junta el amarillo de Plega.Movel (#FFB821) con rosa bugambilia, fucsia o violeta en un detalle que cuente qué pasó en la fiesta. Luz natural cálida y lateral, con sombras profundas que tiñen pisos y muros. Encuadre espontáneo y descentrado, diagonales y primer plano desenfocado. Texturas de cal y barro, grano fino y acabado natural, sin texto.

</details>

<details>
<summary>Toma 2 · Seedance 2.6 · 24 s · negocio de renta y cierre</summary>

> Sofía habla a cámara en un solo plano medio vertical 9:16 de 24 segundos. @image1 define a Sofía y la terraza durante toda la toma. Cámara fija a la altura de los ojos. Conserva el encuadre, la coleta alta completa y el fleco lateral, pecas, ojos avellana, arracadas de rombo hueco bajo una bolita de oro, blusa negra de manga tres cuartos y falda negra de dos hebillas. Mantén la escalera a la izquierda, jarra de jamaica y vasos amarillos a la derecha, luz lateral estable, sin mobiliario. Ella sola. Boca despejada, manos abajo, movimiento mínimo.
>
> Voz nativa de Sofía en español de México. Joven adulta de la Ciudad de México, voz cálida de registro medio, clara, espontánea y expresiva. Habla con la confianza de una anfitriona que recibe a una amiga. Solo se escucha a Sofía en un ambiente silencioso, con labios perfectamente sincronizados. Ritmo conversacional con pausas naturales, dicción clara. Dice exactamente una vez todo el diálogo entre llaves.
> {Y en tu negocio de renta, ese cliente importante te pide el triple de las sillas que tienes en bodega. En PLega MóvEl te ayudamos a que nadie se quede sin lugar. Te escuchamos y te ayudamos a elegir las sillas, mesas y tablones que necesitas para transformar tu espacio en eso que imaginas.}
>
> Empieza de inmediato, retomando la conversación con mirada directa, hombros relajados y una media sonrisa. Al mencionar el triple levanta apenas las cejas. Sonríe con calidez al decir el nombre de la marca, articúlalo con claridad y termina la invitación mirando al objetivo. Deja respirar la última palabra.
> Mantén la continuidad de los elementos de la escena durante la toma. Aplica el bloque de estilo a todos los fotogramas.
>
> Fotografía editorial con la intimidad de una foto familiar en México. Dale al espacio tanto peso como al mueble. Sobre tonos de arcilla, arena y verde olivo, junta el amarillo de Plega.Movel (#FFB821) con rosa bugambilia, fucsia o violeta en un detalle que cuente qué pasó en la fiesta. Luz natural cálida y lateral, con sombras profundas que tiñen pisos y muros. Encuadre espontáneo y descentrado, diagonales y primer plano desenfocado. Texturas de cal y barro, grano fino y acabado natural, sin texto.

</details>

<details>
<summary>Música · Sound · instrumental original de 44 s</summary>

> Instrumental original para acompañar a una vocera mexicana en una casa durante la sobremesa. Pulso relajado y luminoso de 90 BPM en 4/4. Guitarra acústica de cuerdas de nylon, un motivo corto de bienvenida tocado con los dedos, bajo de madera muy suave y un roce de semillas a contratiempo. Arreglo íntimo, limpio y ligero con espacio en el centro para la narración. La melodía deja silencios al entrar el bajo, vuelve al final y resuelve en un acorde cálido que se apaga en el último segundo. Sin voces, coros ni efectos ambientales.

</details>
