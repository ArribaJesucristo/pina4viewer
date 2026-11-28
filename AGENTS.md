# Piña4Viewer

## Operativa de ahorro
- Trabaja siempre en el hilo principal y usa las skills de `.agents/skills/` (`adb-device-testing`, `agenda-pipeline`, `build-and-package`, `ota-release`) solo bajo demanda.
- NO lances subagentes ni crees nuevas skills, reglas o agentes salvo petición explícita.
- Lee solo rangos concretos de archivos y evita volcar logs completos en el contexto.
