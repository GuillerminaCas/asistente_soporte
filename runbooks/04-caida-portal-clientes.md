# Runbook 04 — Caída del Portal de Clientes

## Alcance
Equipo de Soporte y guardia técnica. Aplica cuando los asegurados no pueden ingresar al Portal de Clientes.

## Diagnóstico inicial
1. Abrir el portal desde una ventana de incógnito para descartar problemas de caché.
2. Revisar el tablero de monitoreo (Grafana > "Portal Clientes"): latencia, errores 5xx y estado de la base de datos.
3. Consultar #estado-servicios por si hay un mantenimiento programado.

## Acciones según el síntoma
- **Errores 502/503**: reiniciar el servicio `portal-web` desde la consola de despliegue (Jenkins > Portal > Reiniciar). Esperar 5 minutos y verificar.
- **Lentitud general**: revisar el uso de CPU de la base de datos. Si supera el 90% por más de 10 minutos, escalar al equipo de Base de Datos.
- **Error de certificado SSL**: escalar directamente al equipo de Infraestructura; no intentar renovarlo manualmente.

## Comunicación
- Si la caída supera los 15 minutos, publicar un aviso en #estado-servicios.
- Si supera los 30 minutos, notificar al líder de guardia por teléfono.

## Cierre
Documentar el incidente en el registro de incidentes con: hora de inicio, causa, acciones tomadas y hora de resolución.
