# kernel_xiaomi_spes_5.15 (WIP port)

Objetivo: portar Xiaomi Redmi Note 11 (spes/spesn, SM6225 / Snapdragon 680) a una base de kernel Linux 5.15.

## Contexto
- SD680 (SM6225) y SD685 (SM6225-AD) son de la misma familia/plataforma (Kryo 265 / Adreno 610). El 685 es basicamente un 680 a mayor clock; por eso existen bases 5.15 cercanas (ej. Redmi Note 12 4G topaz/tapas, SM6225).
- No es viable "actualizar" la fuente 4.19 a 5.15 cambiando version: hay que portar el device (DTS/defconfig/drivers especificos) a una base 5.15 de la misma plataforma.
- Riesgo principal: compatibilidad con el vendor/ROM de spes (muchas ROMs de spes se construyeron para 4.19). Un 5.15 puede compilar pero no bootear si el vendor/HAL no es compatible.

## Base recomendada (punto de partida)
- Fuente 5.15 SM6225 (CodeLinaro/msm-5.15): https://github.com/topnotchfreaks/kernel_msm-5.15 rama `codelinaro` (topaz/tapas/sapphire/xun, familia bengal/khaje).
- Referencia 685 5.15: tapas/topaz (SM6225).

## Estado
- [x] Repo creado
- [x] Workflow de compilacion base 5.15 (CI) anadido
- [ ] Defconfig especifica spes para 5.15
- [ ] Port de DTS de spes (desde `JDev09/kernel_xiaomi_spes` 4.19 -> 5.15)
- [ ] Ajustes de display/touch/audio/power/camera/fingerprint
- [ ] Boot test en dispositivo real

## Que se puede hacer desde CI
- Compilar imagen/kernel y empaquetar automaticamente.
- Iterar errores de compilacion.

## Que NO se puede garantizar sin hardware
- Boot, panel/touch, modem, audio, camara, fingerprint, estabilidad.

## Proximos pasos tecnicos
1. Tomar `gki_defconfig` + fragmentos bengal/khaje como base.
2. Crear defconfig `spes` (partiendo de 4.19 `vendor/spes-perf_defconfig` y opciones 5.15).
3. Portar DTS: adaptar nodos de panel/touch/battery/audio especificos de spes.
4. Compilar, corregir, y probar boot.
