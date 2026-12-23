# Reloj Reposo

Reloj despertador de cabecera. Funciona en iOS 15.8 (iPhone 7) como app web instalada en la pantalla de inicio.

## Uso

- Una sola pantalla: hora, fecha y alarma.
- Un toque muestra los controles: hora de la alarma, encendido y **Pantalla siempre activa**.
- La alarma suena todos los días mientras esté encendida. Al sonar: **Posponer** (9 minutos) o **Detener**.
- Deslizar arriba o abajo cambia el brillo.
- Celeste de día; rojo de 22:00 a 07:00.

## Para que suene

La app debe estar abierta, al frente y con la pantalla encendida. Después de abrirla hay que tocar la pantalla una vez para activar el sonido. Conviene dejar el iPhone cargando y con Bloqueo automático en «Nunca».

## Detalles

- Ajustes en `localStorage` (`reposo.v2`).
- La pantalla se mantiene encendida con Wake Lock y, donde no existe, con `keepawake.mp4`.
- Versión anterior (varias alarmas y ronquidos): commit `1394821`.

Fuente Antonio (SIL Open Font License, ver `fonts/OFL-Antonio.txt`).
