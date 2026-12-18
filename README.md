# Autos Realistas — mod para Minecraft 1.20.1 (Forge 47.x)

Autos con física propia hechos a partir de tu `lowpoly_car_pack_free.glb`:
**Sedán eléctrico**, **Pickup angular**, **SUV todoterreno** y **Deportivo GT**.

## Cómo compilar
1. Descarga el **Forge MDK 1.20.1 (47.2.0 o más nuevo)** de https://files.minecraftforge.net
2. Copia de ese MDK las carpetas/archivos `gradle/`, `gradlew` y `gradlew.bat` dentro de esta carpeta.
3. Necesitas **JDK 17**. Ejecuta:
   - `./gradlew genIntellijRuns` (o `genEclipseRuns`) y abre el proyecto en IntelliJ, **o**
   - `./gradlew build` → el `.jar` queda en `build/libs/`. Ponlo en la carpeta `mods` de Forge 1.20.1.
4. Prueba con `./gradlew runClient`.

## Controles
- **W / S**: acelerar / frenar y reversa · **A / D**: dirección · **Espacio**: freno de mano (derrape)
- **Clic derecho** al auto: subir · **Shift**: bajar · **Clic derecho con tinte**: cambiar el color de pintura
- Golpear el auto lo rompe (se queda con su color en el ítem). Pestaña creativa: *Autos Realistas*.

## Qué incluye
**Física** (`CarEntity.java`): modelo de bicicleta con neumáticos tipo Pacejka, transferencia de peso al acelerar/frenar,
círculo de fricción (patinaje de llantas, sobreviraje en tracción trasera, derrape con freno de mano), curva de potencia
con límite de velocidad, caja de cambios automática, reparto de tracción por auto, superficies (hielo, nieve, arena, tierra),
lluvia (menos agarre), aquaplaning en agua baja, flotación en agua profunda y hundimiento tras unos segundos,
atropello de entidades y daño por choque.

**Animaciones** (`CarRenderer.java`): ruedas que giran y giran más al patinar o se bloquean con el freno de mano, dirección
visible, suspensión independiente por rueda sobre el terreno, cabeceo al frenar/acelerar, alabeo en curvas.

**Realismo visual**: reflejos por vértice con cielo/horizonte/suelo/sol y efecto Fresnel (cambia con la hora y la lluvia),
vidrio translúcido, luces de freno, luces de reversa, faros automáticos de noche o con lluvia.

**Efectos**: salpicaduras y "cola de gallo" al pasar por agua, ola de proa, burbujas al hundirse, rocío con lluvia,
polvo en tierra/arena/nieve, humo de llantas al derrapar, humo de escape; sonido de motor con tono según RPM y chirrido de llantas.

**HUD**: velocímetro, marcha y RPM.

## Ajustes
- `CarVariant.java`: masa, potencia, agarre, peso delantero, altura del centro de gravedad, tracción, velocidad máxima…
- Config (`config/autosrealistas-common.toml`): límite de velocidad, atropello, daño por choque, agua realista.
- Para cambiar un modelo: edita el GLB y corre `python3 tools/convert_glb.py tu.glb src/main/resources/assets/autosrealistas/carmodels`.

## Limitaciones conocidas (sé honesto con tu proyecto)
- Minecraft vanilla **no tiene reflejos en tiempo real**: aquí son un reflejo simulado del cielo. Para reflejos reales y
  haces de luz de faros usa un shader pack (Iris + Complementary/BSL); el mod es compatible porque usa los render types de entidad estándar.
- La hitbox de Minecraft es un rectángulo que no gira: es de 2.3×1.6 bloques, así que en diagonal el auto se ve más largo que su colisión.
- El motor y el chirrido son sonidos sintetizados (`sounds/*.ogg`); puedes reemplazarlos por grabaciones reales con el mismo nombre.
- Los modelos tienen colores planos (sin texturas), por eso la pintura se tiñe por color.
- **No pude compilar el mod en mi entorno** (sin acceso a las librerías de Forge). El código está revisado, pero es posible
  que aparezcan pequeños errores de nombres de métodos al compilar; si pasa, pega el error y se corrige.

## Créditos y licencia del modelo
Modelos 3D: **"LowPoly Car Pack (Free)"** por *ehabjundi5* — https://sketchfab.com/3d-models/lowpoly-car-pack-free-f431bdea263d4481b52336a68ebd7671
Licencia **CC-BY-4.0**: si publicas el mod debes dar este crédito (ya está en `mods.toml`).

## Compilar en GitHub (sin instalar nada)
1. Crea un repositorio en github.com y sube **todo el contenido** de esta carpeta (incluida `.github/`).
2. Ve a la pestaña **Actions**. El flujo "Compilar mod" corre solo en cada subida (o pulsa *Run workflow*).
3. Cuando termine (palomita verde), abre la ejecución y descarga **autosrealistas-jar** en la sección *Artifacts*.
4. Descomprime el zip y pon el `.jar` en la carpeta `mods` de Forge 1.20.1.
Si sale una X roja, abre el paso "Compilar" y copia el error.
