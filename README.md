# DTF Studio Pro · Canal Oficial de Actualizaciones

Este repositorio público **no contiene código fuente**. Solo aloja:
- `updates.json`: versión vigente y novedades que consulta la app **DTF Studio Pro + Actualizaciones** al iniciarse.
- Modelos 3D (`.glb`) del catálogo mensual descargable dentro de la app.

## Cómo avisar a todos los clientes Pro cuando subas una actualización a Gumroad
1. Sube el nuevo instalador (`.exe` / `.dmg`) a tu producto **DTF Studio Pro + Actualizaciones** en Gumroad.
2. Haz clic en `updates.json` arriba → icono del lápiz (**Edit**) y cambia:
   - `"latest_version"` (ej. de `"2.0.3"` a `"2.1.0"`)
   - `"notes"` (qué trae la nueva versión)
3. Guarda (**Commit changes**).
4. La próxima vez que tus clientes con **Pro + Actualizaciones** abran la app, les aparecerá automáticamente la ventana **"Actualización disponible · v2.1.0"** con botón directo a su librería de **Gumroad** para descargarla.
