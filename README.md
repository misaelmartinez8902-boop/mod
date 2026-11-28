# Ashen World (Fabric 1.21.1)

Mod que convierte cualquier mundo -incluidos los de mods de superbiomas- en un yermo postapocaliptico.

## Que hace
- **Todos los biomas** (vanilla y de otros mods, excepto Nether/End): se quitan arboles, flores y hierba alta; cielo, niebla,
  agua, hierba y follaje apagados; ceniza cayendo; parches de tierra quemada; troncos muertos, arbustos secos y escombros.
- **Ciudades en ruinas**: se ensamblan por distritos de 65x65 (hasta 3x3 distritos). Rascacielos derrumbados, edificios bajos,
  coches quemados, crateres, parques secos y calles agrietadas. Botin en cofres.
- **Aldeas abandonadas**: casas medio caidas, pozo seco, huertos secos, zombie aldeanos. Las aldeas vanilla estan desactivadas.
- **Resistencia de aldeanos**: campamentos con empalizada y torres de vigia, y fortalezas de piedra dentro de las ciudades.
  Tienen aldeanos con profesion, golems de hierro, huerto, tiendas, hoguera, campana y cofres con suministros.
- Mas **husks, zombie aldeanos y pillagers** (bandidos) en la superficie.

## Compilar
1. Necesitas JDK 21.
2. Lo mas facil: genera una plantilla en https://fabricmc.net/develop/template/ (1.21.1) y copia en ella las carpetas `src/` y `tools/`
   (o copia `gradlew`, `gradlew.bat` y `gradle/` de la plantilla a esta carpeta).
3. `./gradlew build` -> el .jar queda en `build/libs/ashen-world-1.0.0.jar`.
4. Ponlo en `mods/` junto a Fabric API y a tu mod de superbiomas.

## Probar
- Crea un **mundo nuevo** (los chunks ya generados no cambian).
- `/locate structure ashenworld:ruined_city`, `ashenworld:abandoned_village`, `ashenworld:resistance_camp`
- `/place structure ashenworld:resistance_camp ~ ~ ~` para verlas sin buscar.

## Ajustar
- Colores, spawns y vegetacion: `src/main/java/com/ashenworld/AshenWorld.java`.
- Frecuencia, tamanos y diseno de estructuras: `tools/generate_content.py` (editar y ejecutar `python3 tools/generate_content.py`).
- Biomas donde aparecen estructuras: `data/ashenworld/tags/worldgen/biome/habitable_land.json` (anade ahi los biomas de tu mod).
- Si las estructuras quedan 1 bloque hundidas o flotando, cambia `start_height` en `worldgen/structure/*.json` (-3 por defecto).

## Compilar sin instalar nada (GitHub)
1. Crea una cuenta en github.com y un repositorio nuevo (New repository).
2. Sube todo el contenido de esta carpeta (Add file > Upload files), incluida la carpeta `.github`.
3. Entra a la pestana **Actions**, espera a que termine (unos 3-5 min) y descarga **ashen-world-mod** (el .jar, sin `-sources`).
