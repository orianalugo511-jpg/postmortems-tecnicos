Post-mortem: notificaciones nocturnas repetitivas (“corte de alarma”)
Contexto
Durante la madrugada, un cliente de FitSoft recibió mensajes repetitivos con el estado “corte de alarma”. Se trataba de falsos positivos: las notificaciones no correspondían a una falla real en la plataforma, pero el sistema las reportaba de forma insistente a lo largo de la noche.

Impacto
La repetición generó ruido operativo y distrajo la atención del cliente. En particular, se registraron 11 notificaciones con el mensaje “abrió contacto”, todas vinculadas al mismo comportamiento anómalo: la primera ocurrió a las 07:57:38 del 01-06-2026, y las restantes se emitieron con una separación aproximada de 2 segundos entre cada envío. Luego del despliegue del ajuste, el problema se corrigió y dejó de ocurrir.

Análisis
Al revisar la trazabilidad en logs y el comportamiento del sistema de notificaciones, identifiqué que, ante la detección del evento asociado a “corte de alarma”, el sistema ejecutaba reintentos y/o reenvíos automáticos sin una política de control de frecuencia. Como consecuencia, cada nueva evaluación del estado podía disparar un envío adicional, aun cuando no existiera un cambio real del estado (lo que amplificaba los falsos positivos).

Decisión y acciones
Implementé un mecanismo de deduplicación / debounce para el tipo de alerta “corte de alarma”, estableciendo un tiempo mínimo de 15 minutos entre alarmas del mismo tipo.
Apliqué la corrección sobre el backend y ajusté la configuración/lógica del job de notificaciones, considerando que la repetición podía originarse por ciclos de evaluación y/o reintentos automáticos.
Validé el comportamiento del sistema en iteraciones:
Intento 1: se incorporó el debounce, pero la repetición no se eliminó por completo.
Intento 2: se ajustó nuevamente la configuración del flujo de notificaciones; persistían algunos envíos reiterados.
Intento 3: al corregir la configuración del job (y estabilizar la lógica), el sistema quedó estable y el envío repetitivo dejó de ocurrir durante el período observado.
Registré el cambio mediante versionado (commit con mensaje descriptivo) para documentar motivo y alcance.
Resultado
Luego de aplicar el debounce (15 minutos) y estabilizar la lógica en el backend/jop de notificaciones, la alerta dejó de enviarse de forma repetitiva durante la madrugada. Como resultado, las 11 notificaciones asociadas a “abrió contacto” (comenzando a las 07:57:38 del 01-06-2026) no volvieron a reproducirse en el período donde antes se generaba el ruido.

Causa raíz (Root Cause)
El sistema de alertas no contaba con un mecanismo suficiente de control de frecuencia para este tipo de evento, por lo que cada ciclo de evaluación podía generar nuevas notificaciones aun sin cambios reales del estado. Esto permitió que los reintentos/reenvíos amplificaran un falso positivo.

Aprendizaje
Cualquier sistema de monitoreo y notificación requiere políticas explícitas de:

deduplicación,
cooldown / debounce por tipo de alerta,
y validación de cambios de estado para evitar ruido operativo.
Próximas acciones
Como mejora evolutiva, propongo centralizar la configuración de alertas por tipo (frecuencia mínima, ventanas de supresión y condiciones de reenvío) para reducir futuros falsos positivos repetitivos y mejorar la confiabilidad del monitoreo.

Feedback constructivo e iteración
En una revisión inicial se me solicitó reforzar el documento con más claridad sobre el impacto real y la evidencia del cambio. En esta versión incorporé los detalles observados (las 11 notificaciones, el mensaje exacto “abrió contacto”, la hora y la separación aproximada de 2 segundos), además del ajuste concreto (debounce de 15 minutos y estabilización del job) y el resultado verificable (el problema dejó de ocurrir).
