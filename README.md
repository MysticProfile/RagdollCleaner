# RagdollCleaner

Plugin para **SCP: Secret Laboratory** (EXILED) que limpia ragdolls (cuerpos) del mapa para mejorar el rendimiento.

## Funcionalidad

- Elimina ragdolls después de un tiempo configurable.
- Diferentes duraciones para cuerpos de SCP y humanos.
- Umbral de cuerpos para activar limpieza automática.
- Muestra mensaje HUD cuando se limpian cuerpos.
- Mejora el rendimiento del servidor en rounds largos.

## Configuración

| Opción | Descripción | Default |
|--------|-------------|---------|
| `IsEnabled` | Activa/desactiva el plugin | `true` |
| `Debug` | Muestra logs de depuración | `false` |
| `BodyThreshold` | Cantidad de cuerpos para activar limpieza | `20` |
| `ScpBodyDuration` | Duración de cuerpos de SCP en segundos | `300` |
| `HumanBodyDuration` | Duración de cuerpos humanos en segundos | `180` |

## Compilación

```bash
dotnet build .\RagdollCleaner\RagdollCleaner.csproj -c EXILED
```

## Instalación

Copiar `RagdollCleaner-EXILED.dll` a `EXILED/Plugins/` y reiniciar el servidor.
