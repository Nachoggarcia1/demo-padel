# Chacra Pádel: web para un club de pádel

Estética de cartel de torneo, con un partido jugable contra la máquina en la portada.

**[Probala online](https://nachoggarcia1.github.io/demo-padel/)**

![Captura de la página](captura.png)

## Qué tiene

- Juego de pádel en una cancha en perspectiva: gana el primero que llega a 5.
- Reserva por día, duración, horario y cancha.
- El turno se arma como una entrada, con talón y código.

## Cómo verla

Entrá a [nachoggarcia1.github.io/demo-padel/](https://nachoggarcia1.github.io/demo-padel/), o descargá el repositorio y abrí `index.html` en el navegador. No hay que instalar nada.

## Reservas

Es una demo: el negocio y los precios son inventados. Los turnos se leen y se guardan de verdad en [TurnoYA](https://reservaya-3wy8.onrender.com), con nombre, WhatsApp y un PIN de 4 números; las reservas de prueba se borran de la agenda al día siguiente. Si TurnoYA no responde, la página sigue funcionando con turnos simulados.

Para usarla con otro negocio alcanza con cambiar `slug` en el objeto `CLUB`, al principio del script. Las canchas, los precios y la seña se cargan desde el panel de TurnoYA.

## Tecnología

HTML, CSS y JavaScript sin frameworks, en un solo archivo.
