# Aire como a 30 FPS

[English](README.md) | **Español**

Mod para **CTR Nitro-Fueled** (PS4 USA, CUSA13795 v1.21) en el port de PC 0.9.9.

Hace que tu kart gane y pierda velocidad en el aire igual que a 30 FPS, como en consola, aunque juegues a 60, 120, 144 o más FPS.

> **Versión de prueba (0.1.0).** Se probó fuera del juego, con su función real de velocidad. Todavía falta confirmarlo jugando. Úsalo solo en **modo local**.

## El problema

Mientras tu kart está en el aire, el juego sigue calculando su velocidad en cada cuadro. Esos cambios son muy pequeños y el juego los redondea.

- **A 30 FPS**, cada cambio es lo bastante grande para contar.
- **Arriba de unos 34 FPS**, el cambio es más pequeño que el redondeo y se pierde. Tu velocidad casi se congela en el aire.
- **Si vas muy por encima de tu máxima sin turbo**, el redondeo hace lo contrario: pierdes la velocidad extra más rápido.

## Cómo te afecta jugar a más FPS

Comparado con 30 FPS, sin el mod:

| En el aire | Efecto | Qué pasa |
|---|---|---|
| Aceleras por debajo de tu máxima | Desventaja | No recuperas velocidad |
| Vas muy por encima de tu máxima, sin turbo | Desventaja | Pierdes más rápido la velocidad extra |
| Sueltas el acelerador o frenas | Ventaja | Casi no pierdes velocidad |
| Vas a tu máxima o con turbo, acelerando | Igual | Sin diferencia |

## Qué hace el mod

En el aire, calcula la velocidad **30 veces por segundo**, sin importar tus FPS. El juego se sigue viendo y moviendo a todos tus FPS.

Quita tanto las desventajas como la ventaja. También se aplica a los karts de la computadora.

## Resultados

Velocidad después de 1 segundo en el aire, con un kart tipo Velocidad (máxima de 2425):

| Caso | Velocidad inicial | 30 FPS | 60 FPS sin mod | 144 FPS sin mod | 60 y 144 FPS con mod |
|---|---|---|---|---|---|
| Acelerar | 1940 | 2124 | 1940 | 1939 | **2124** |
| Soltar o frenar | 1940 | 1510 | 1936 | 1939 | **1510** |
| Muy por encima de la máxima, sin turbo | 3638 | 3133 | 2991 | 2625 | **3133** |
| Con turbo de +800, acelerando | 3225 | 3225 | 3225 | 3225 | **3225** |

Con otros FPS puede haber una diferencia muy pequeña, de un solo cálculo.

**Se nota más** en saltos largos, sobre todo si despegas lento. **Casi no se nota** en brincos cortos, o si ya vas a tu máxima o con turbo.

## Qué no cambia

- La velocidad en el suelo: aceleración, frenado, derrapes y turbos.
- La altura del salto y la gravedad.
- El juego a 34 FPS o menos.

## Limitaciones

- No corrige la espera antes de despegar, que puede variar un cuadro.
- No cambia cómo despega el kart en rampas y crestas.
- No cubre algunos saltos especiales durante los 2 segundos después de un efecto que te frena.

## Instalación

1. Descarga `Aire-Como-30FPS-0.1.0.zip`. No lo descomprimas.
2. Agrégalo desde la sección de mods del launcher del port.
3. Actívalo e inicia el juego.

Para quitarlo, desactívalo en el launcher. No modifica los archivos del juego.

## Cómo comprobar que funciona

En Contrarreloj, busca un salto largo y repítelo con el mod y sin él. Es más fácil si puedes ver la velocidad en pantalla.

- **Acelera** durante todo el salto, saliendo lento y sin turbo: con el mod, tu velocidad debe **subir**.
- **Suelta el acelerador o frena** a medio vuelo: con el mod, tu velocidad debe **bajar bastante**.

## Juego en línea

No se ha probado y no se recomienda. El mod no bloquea el juego en línea, pero cambia la velocidad de tu kart.

## Pruebas realizadas

Con la función real del juego, ejecutada fuera de él:

- 20,000 vuelos al azar de 60 a 240 FPS: todos a un cálculo o menos del resultado a 30 FPS.
- 600,000 casos que no debían cambiar (en el suelo, en reversa y a 34 FPS o menos): ningún cambio.
