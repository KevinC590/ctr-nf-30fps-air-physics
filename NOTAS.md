# Aire como a 30 FPS — notas (2026-12-18)

Estado: **v0.1.0 de prueba**. Probada solo fuera del juego; falta jugarla (local) y en línea.
Direcciones = offset image (Address del XML = image + 0x400000).

- Causa: las curvas de aire duran 60 s y la búsqueda 0xA98CC0 redondea a 1/1024; arriba de 34 FPS el avance se pierde.
- Arreglo: gancho 0xE4A3E4 (7 bytes) -> código 0x2335B00 (148 bytes). En el aire, con curva de más de 30 s y cuadro de menos de 240 ticks, se da un paso de 1/30 s solo cuando el reloj cruza un treintavo de segundo; entre pasos la velocidad no se toca.
- Cubre acelerar, soltar, frenar y exceso sobre la máxima sin turbo. También al volar hacia atrás con el freno presionado.
- No cubre: salto especial dentro de los 2 s de un efecto (ruta 0xE468DE), espera antes de despegar, rampas, gravedad.
- `fuente/`: `codigo.py`, `prueba.c` (usa `karts.bin` del otro mod), `construir.py`, `verificar.py mod.zip [otros.zip]`.
- Prueba: 200 000 casos a 34 FPS o menos, en suelo y en reversa: 0 cambios. 20 000 vuelos a 60–240 FPS: todos a un paso o menos de 30 FPS. Igual junto con polswid_remove.
