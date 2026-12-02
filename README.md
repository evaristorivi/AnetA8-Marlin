# Configuraciones de Marlin — Anet A8

Este repositorio conserva las configuraciones que se han usado en la Anet A8 a lo largo de sus actualizaciones.

## Historial de configuraciones

| Carpeta | Descripción |
| --- | --- |
| `Anet 8 original` | Configuración original de la Anet A8 con su placa electrónica de serie. |
| `Anet 8 con SKR 1.4 Turbo y final carrera Z` | Configuración posterior a instalar la placa BTT SKR 1.4 Turbo, manteniendo el final de carrera físico de Z. |
| `Anet 8 con SKR 1.4 Turbo y 3dTouch [ACTUAL]` | Configuración actual: SKR 1.4 Turbo, sin final de carrera físico en Z y con sonda 3DTouch / BLTouch para el homing y la nivelación de la cama. |

## Cura

La carpeta `G-codes Start and Stop` contiene los G-code de inicio y final preparados para la configuración actual con 3DTouch / BLTouch.

El G-code de inicio realiza el homing de X, Y y Z, alinea los dos motores Z con `G34` y después puede crear o cargar la malla de nivelación según el perfil de impresión.
