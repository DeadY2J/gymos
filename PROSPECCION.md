# Prospección · GymOS

Fase 6 del flujo de la Fábrica. Los candidatos salen de Radar Pyme (sector gimnasios).
Mensajes siempre uno a uno, enviados a mano por una persona; nunca envíos masivos ni automáticos.

## Perfil de cliente ideal

- **Negocio**: gimnasio independiente o box de entrenamiento funcional, de 100 a 600 socios, una o dos sedes,
  en una ciudad grande de Latinoamérica.
- **Señales** (las detecta Radar Pyme): sin web o solo con redes sociales, sin pago en línea, reseñas que mencionan
  cobros, colas en recepción o «nadie te hace seguimiento».
- **Dolor**: socios que dejan de venir y se dan de baja sin que nadie lo note, cuotas vencidas que se cobran tarde,
  control de acceso con planillas o tarjetas que se prestan.
- **Quién decide**: el dueño, a menudo también entrenador.
- **Descartar**: cadenas con sistema propio y gimnasios que ya usan una app de gestión con cobro recurrente.

## Mensaje de primer contacto (WhatsApp, uno a uno)

> Hola, [NOMBRE]. Soy Jorge, desarrollo software para gimnasios independientes. Preparé una demo pensada para
> [NOMBRE_GIMNASIO]: detecta qué socios están empezando a faltar semanas antes de que se den de baja y te deja listo
> el mensaje para escribirles. También controla el acceso con un QR que cambia cada minuto y avisa de las cuotas vencidas.
>
> Puedes verla aquí en un minuto: [ENLACE_DEMO]
>
> Si te parece útil, te cuento cómo quedaría con tus socios. Si no te interesa, dímelo y no vuelvo a escribirte.

Reglas: un solo mensaje por gimnasio, personalizado con algo real de su ficha, sin adjuntos y con la frase de baja.
Si no hay respuesta en 7 días, como mucho un recordatorio breve; después, nada más.

## Guion de la demo (60 segundos)

| Tiempo | Pantalla | Voz en off |
|---|---|---|
| 0-5 s | Panel de Forja Gym | «La mayoría de los socios de un gimnasio se van en silencio.» |
| 5-15 s | Vista del socio en el móvil, QR con la cuenta atrás; recepción escanea y sale verde | «Entran con un QR que cambia cada minuto: una captura no sirve.» |
| 15-20 s | Escanear a Lucía: rojo, «tu cuota está vencida» | «Si la cuota venció, no pasa.» |
| 20-40 s | Pulsar «Avanzar semanas»: los socios en riesgo se encienden en rojo uno a uno | «GymOS mira cuánto venía cada socio y detecta al que empieza a faltar, semanas antes de que se dé de baja.» |
| 40-50 s | «Preparar WhatsApp» en Valentina, mensaje personalizado, «Abrir WhatsApp» | «Y te deja el mensaje listo para escribirle, uno a uno, con el motivo real.» |
| 50-60 s | Ranking del mes y una rutina generada | «Ranking por constancia y rutinas en un segundo. GymOS, de la Fábrica.» |

Es el mismo guion del README.

## Piloto de 7 días

Oferta de cierre para quien respondió y vio la demo: probarlo una semana con su negocio real antes de decidir.
Se ofrece en la segunda conversación, nunca en el primer mensaje.

**Reglas comunes**
- Día 0 (30 minutos con el dueño): se acuerdan **una sola cosa que medir**, cómo está hoy y **qué cifra decide si
  sigue**. Se apunta antes de empezar; si no hay datos de partida, se dice y se mide desde cero.
- Mensajes a clientes del negocio: siempre uno a uno, revisados y enviados a mano por una persona.
- Día 7 (20 minutos): se miran los números juntos. Si se alcanzó la cifra, se pasa al presupuesto en PDF (fase 5).
  Si no, se termina sin compromiso: se entregan sus datos exportados y se borran de la demo.
- Límite de preparación por parte de Jorge: [HORAS_MAX_PILOTO] h. Precio del piloto: [PRECIO_PILOTO]
  (gratis o descontado del presupuesto si sigue).

**Qué se prueba**: el radar de bajas y las cuotas vencidas con los socios reales. El acceso con QR queda fuera del piloto
(necesita instalar un lector y que cada socio inicie sesión).

| Qué se mide | Cifra que decide (ejemplo, se ajusta el día 0) |
|---|---|
| Socios en riesgo detectados y contactados uno a uno | todos los que el dueño apruebe |
| Socios contactados que vuelven a entrenar en la semana | 3 o más |
| Cuotas vencidas cobradas tras el aviso | 20 % o más del importe vencido |

Texto para ofrecerlo:

> Si te parece, lo probamos 7 días con tus socios: me pasas la asistencia de las últimas 8 semanas y la lista de cuotas,
> y GymOS te marca quién está empezando a faltar y te deja listo el mensaje para cada uno. Al final de la semana vemos
> cuántos volvieron y decides.

**Antes de ofrecerlo (interno)**: importar asistencias y cuotas desde una hoja de cálculo y guardarlas en Supabase.
Sin al menos 4 semanas de historial por socio, el radar dice «sin datos»: avisar al dueño el día 0.
