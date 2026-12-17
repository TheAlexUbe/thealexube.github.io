# METAR — Notas del orador

Guía visual · 14 láminas · ≈11 minutos  
Para presentar a compañeras sobrecargos

[Abrir presentación](./) · [PDF](./METAR-guia-visual.pdf)

---

## 1 · Portada — «El cielo, escrito en código» · 45 s

Buenos días, compañeras. Les voy a confesar algo: la primera vez que vi un `METAR` pensé que era un mensaje cifrado de otro planeta. Una línea de letras y números, sin un solo verbo: `METAR MMMX 171447Z 00000KT 10SM SCT220 15/05 A3043`. Hoy quiero que en los próximos diez minutos esa línea les diga lo mismo que a mí: si hay viento, si la visibilidad está fea, si vienen nubes que van a sacudir la cabina y hasta si el altímetro va bien ajustado. Ustedes viven el clima desde adentro; yo apenas estoy aprendiendo a leerlo antes de despegar. Esto es para que la próxima vez que oigan “va a estar movido”, sepan exactamente de dónde salió esa frase.

## 2 · ¿Qué es un METAR? · 40 s

`METAR` es el informe meteorológico que se hace en tierra, en el aeródromo, cada hora, todos los días. Es una fotografía del cielo en este momento, no un pronóstico. Existe también el `SPECI`, que es el mismo informe pero especial: se emite cuando algo cambia de golpe —la visibilidad se cae, el viento cambia, aparece una nube peligrosa—. Así que cuando el piloto dice “voy a checar el METAR”, está viendo cómo está el cielo ahora mismo en nuestra salida y en nuestro destino.

## 3 · Anatomía: diez grupos, siempre en el mismo orden · 45 s

Parece caos, pero no: son diez grupos y siempre van en el mismo orden. Primero el tipo de informe, luego la estación, la hora, el viento, la visibilidad, las nubes, la temperatura y el rocío, la presión, la tendencia y al final las observaciones. Si lo ven como formulario, da miedo; si lo ven como una frase, se lee de corrido: “en tal aeropuerto, a tal hora, hay tal viento, se ve hasta tal punto, hay tales nubes y la presión es tal”. El orden nunca cambia. Eso es lo que lo hace fácil.

## 4 · Estación y hora · 35 s

`MMMX`: cuatro letras, código OACI, Aeropuerto Benito Juárez de la Ciudad de México. No es el `MEX` del boleto; ese es el código IATA, el de pasajeros. Y la hora: `171447Z` significa día 17 del mes, 14:47 UTC. La `Z` es de Zulu, que es UTC. Aquí en México son las 08:47 de la mañana. En aviación todos los aeropuertos usan el mismo reloj para que nadie se confunda con zonas horarias.

## 5 · Viento: de dónde sopla y con cuánta fuerza · 50 s

`04012G22KT`. Se lee así: viento de los 040°, o sea del noreste —la dirección siempre dice de dónde viene—, a 12 nudos, con rachas de hasta 22. La `G` es de ráfaga. Los nudos son la unidad: un nudo es 1.85 kilómetros por hora, así que 12 nudos son unos 22 km/h y las rachas unos 40. Si ven `00000KT`, calma total. Si ven `VRB`, dirección variable. Esto es la racha que se siente justo cuando el avión cruza la pista: el viento manda en la pista, se despega y se aterriza de frente a él, y una racha en el momento equivocado se siente como un golpe en el asiento.

## 6 · Visibilidad: ¿hasta dónde alcanza la vista? · 55 s

Es la distancia horizontal a la que se alcanzan a distinguir los objetos. `10SM` son diez millas estatutarias, unos 16 kilómetros: visibilidad buena. `8000` son 8,000 metros; `9999` es 10 kilómetros o más. `CAVOK` quiere decir que la visibilidad es de 10 km o más, que no hay nubes debajo de 5,000 pies ni tiempo significativo: es el “todo bien” del METAR. Y `RVR` es el alcance visual de la pista: cuánto se ve a lo largo de la pista. Cuando el piloto dice “por visibilidad no alcanzamos los mínimos”, está leyendo exactamente esto. Y cuando hay niebla o baja visibilidad, la operación se puede ir a espera, a desvío o a una aproximación más lenta. Ese retraso que anuncian por clima empieza en este número.

## 7 · Nubosidad: cuánto cielo y a qué altura · 55 s

Las nubes se describen en octas, o sea en octavos del cielo. `FEW` son pocas, 1 o 2 octavos. `SCT`, dispersas, 3 o 4. `BKN`, nubladas, 5 a 7, y `OVC`, cubierto: 8 de 8. `BKN` y `OVC` son las que forman techo. El número que va junto al código son cientos de pies sobre el terreno: `SCT020` son nubes a 2,000 pies; `BKN080`, a 8,000. Y cuando al final ven `CB` o `TCU`, hablamos de cumulonimbus o cúmulo congestus: nubes de tormenta. Si el METAR trae un `CB`, ya saben por qué el comandante pone la señal de cinturón antes de entrar a la nube. Esa sacudida no es casualidad; está anunciada en la línea.

## 8 · Tiempo presente: ¿qué está cayendo o tapando el cielo? · 40 s

Aquí dicen qué está cayendo o qué está tapando el cielo. `−RA` es lluvia ligera; sin signo, moderada; `+RA`, fuerte. `TS` es tormenta eléctrica. `FG` es niebla; `BR`, neblina; `HZ`, calima. Y ojo con `−TSRA`: ese guion no significa “lluvia ligerita nada más”; significa lluvia ligera **con tormenta**. El `TS` es lo importante: hay actividad eléctrica, hay turbulencia, hay potencial de engelamiento en niveles altos. Cuando lo vean en el METAR de destino, piensen en demoras en rampa y en un vuelo movido en descenso.

## 9 · Temperatura, rocío y presión · 55 s

`15/05`: 15 grados de temperatura y 5 grados de punto de rocío. Si esos dos números se acercan, el aire está saturado y aparece niebla o rocío: por eso hay mañanas en que el aeropuerto amanece tapado. La `M` delante quiere decir bajo cero: `M02/M05` son menos 2 y menos 5. Y la presión: `A3043` es 30.43 pulgadas de mercurio, que es como se usa en México y Estados Unidos; `Q1013` es 1,013 hectopascales, la forma europea. Ese número es el `QNH`, el ajuste que el piloto pone en el altímetro. Con el valor equivocado, la altitud que anuncia el altímetro no es la real. No lo ven en la cabina, pero va con nosotros todo el vuelo.

## 10 · Tendencia y observaciones (RMK) · 35 s

Al final viene la tendencia: `NOSIG` significa “sin cambios significativos en las próximas dos horas”. `BECMG` es un cambio gradual y `TEMPO` son variaciones temporales, algo que va a subir y bajar. Es un pronóstico corto pegado a la observación. Y luego `RMK`, las observaciones suplementarias: son añadidos de la estación o del país, opcionales. `SLP157` es presión a nivel del mar, 1,015.7 hectopascales; `HZY`, calima. Son datos extra; si no los conocen, no los interpreten y ya.

## 11 · Ejemplo real: así se lee, de corrido · 45 s

Este es un METAR real de la Ciudad de México, del 17 de diciembre a las 14:47 UTC. Lo leemos completo: `METAR MMMX 171447Z 00000KT 10SM SCT220 15/05 A3043 NOSIG`. Traducción: reporte rutinario de Ciudad de México, día 17 a las 14:47 UTC, viento en calma, visibilidad de 10 millas —unos 16 kilómetros—, nubes dispersas a 22,000 pies, temperatura 15 grados, rocío 5, presión 30.43 y sin cambios significativos. Listo. En quince segundos ya saben cómo está el cielo en el aeropuerto más grande del país. Y el `RMK` añade presión al nivel del mar y calima.

## 12 · Por qué importa: METAR y TAF · 45 s

Una diferencia que vale la pena grabarse: el METAR describe cómo está el cielo ahora; el `TAF` pronostica cómo va a estar en las próximas 24 o 30 horas. El METAR es la foto, el TAF es el video. Con el METAR el piloto decide cosas concretas: con el viento, qué pista y cómo despega; con la visibilidad y el techo, si vuela visual o por instrumentos; con el `QNH`, su altímetro; y con el tiempo significativo, si se vuela o se espera. Por eso lo revisa antes de salir y lo vuelve a checar en el vuelo. Se consulta en aviationweather.gov o en el briefing de la aerolínea.

## 13 · Reto: ahora te toca leerlo a ti · 50 s

Ahora les toca a ustedes. Aquí tengo otro, didáctico: `METAR MMMX 172045Z 04012G22KT 3SM −TSRA BKN020CB 21/15 A3015`. Tienen veinte segundos. Cuatro preguntas: ¿de dónde sopla el viento y con qué fuerza? ¿Cuánta visibilidad hay? ¿Qué tiempo está ocurriendo y qué nube lo produce? ¿Cuál es el techo y a qué altura está?

> *[Pausa. Que contesten. Si nadie se anima, pídele a una compañera el viento y a otra la visibilidad.]*

## 14 · Respuestas y cierre · 60 s

Vamos con las respuestas. Viento: de los 040°, noreste, a 12 nudos con rachas de 22. Visibilidad: 3 millas estatutarias, unos 4.8 kilómetros. Tiempo: lluvia ligera con tormenta, `−TSRA`, y la nube que lo produce es un cumulonimbus. Techo: 2,000 pies, `BKN020CB`. Con tormenta, rachas y un cumulonimbus a 2,000 pies, no es día de volar a la vista. Y me gustaría cerrar con esto: un METAR bien leído no adivina el futuro. Te dice con precisión cómo está el cielo **ahora**, para que la decisión de volar sea tuya y no una apuesta. Pero esa decisión no es solo del piloto. Ustedes son mis ojos y mis oídos en la cabina: si sienten un golpe de viento, si ven un rayo, si la turbulencia cambia, díganlo. Ese reporte completa el panorama que empezó con una línea de letras. Gracias, compañeras.

---

## Tips para la entrega

- No leas las láminas: señala la línea de código y tradúcela como si contaras una historia.
- El reto de la lámina 13 es el momento de mayor energía; dales el tiempo completo y reconoce sus respuestas antes de pasar a la 14.
- Si vienen cortos de tiempo, puedes saltar el detalle de RMK (lámina 10); el ejemplo real se lee igual de bien.
- Cierra mirando a las compañeras en la frase “ustedes son mis ojos y mis oídos en la cabina”: ahí el speech deja de ser de meteorología y se vuelve de trabajo en equipo.

---

Presentación: https://thealexube.github.io/metar/  ·  PDF: https://thealexube.github.io/metar/METAR-guia-visual.pdf
