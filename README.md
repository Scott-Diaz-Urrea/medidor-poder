# Medidor de Poder

Mide la fuerza de un golpe con Arduino y la muestra en el navegador como un juego, con récord, insignias y sonido.

**Abrir:** https://scott-diaz-urrea.github.io/medidor-poder/

Sin el equipo también se puede probar con el botón **Simular golpe**.

## Materiales

- Una placa Arduino.
- Un módulo HX711.
- Cuatro celdas de carga conectadas en puente.

| HX711 | Arduino |
|---|---|
| DT | D2 |
| SCK | D3 |
| VCC | 5V |
| GND | GND |

Las celdas van a E+, E-, A- y A+.

## Puesta en marcha

1. Carga `arduino/fuerza_hx711/fuerza_hx711.ino` en la placa. No necesita librerías externas.
2. Abre el Monitor Serie a 115200 baudios. Sin carga, envía `t` para dejarlo en cero.
3. Pon un peso conocido y envía `c` con los gramos, por ejemplo `c 500`. La calibración queda guardada en la placa.
4. Cierra el Monitor Serie, abre la página en Chrome o Edge de computador y pulsa **Conectar Arduino**.

## Carpetas

- `fuerza/`: página web, conectada a la placa con Web Serial.
- `arduino/fuerza_hx711/`: programa del Arduino.
