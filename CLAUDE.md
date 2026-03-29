# CLAUDE.md — Proyectos AMET (Process Engineering)

## Contexto operativo
Región: UAE, KSA, EGY. Próximamente TR.
Rol: Process Engineering Manager — identificar y lanzar mejoras de proceso que aumenten capacidad de procesamiento 1P.

## Mecanismo de valor central
Capacidad 1P limitada → bleed-off a 3P → coste 3P > coste 1P.
Cada proyecto que aumenta capacidad 1P permite recuperar parte del volumen 3P.
El impacto económico = volumen recuperado × (unit cost 3P - unit cost 1P).

## Tipos de proyecto
- Optimización de tiempo/paquete
- Optimización de capacidad de carga (cubic utilization)
- Optimización de layout y flujo de operaciones
- Estandarización y design standards para procesos no auditados

## Métricas clave
- SPR: stops per route
- Cubic utilization: % capacidad volumétrica de van usada
- Routes per wave: rutas por oleada de carga
- 3P bleed-off rate: % del volumen que va a operadores 3P
- 1P recovery: volumen recuperado de 3P post-implementación
- Eligible stations: DS que cumplen criterios para implementar un proyecto

## Estructura de un business case
1. Baseline: situación actual (capacidad, bleed-off rate)
2. Entitlement: qué es posible (best station benchmarked + theoretical max)
3. Gap: diferencia cuantificada
4. Solución: qué proceso cambia y cómo
5. Impacto: capacidad adicional → volumen 3P recuperable → cost delta
6. Rollout: qué estaciones son elegibles, en qué países, en qué orden
7. Aprobación: requiere manager + multi-stakeholder antes de expansión

## Ciclo de proyecto
Detección → análisis → propuesta → aprobación (manager + stakeholders)
→ piloto → expansión por estaciones elegibles → rollout regional.
Duración típica: meses. No todos los proyectos son expandibles a
todas las DS ni a todos los países.

## Reglas de datos
- Nunca datos reales. Siempre sintéticos calibrados a rangos realistas AMET.
- Los datasets deben incluir: station_id, country (UAE/KSA/EGY),
  project_eligible (bool por tipo de proyecto), capacity_metrics,
  bleed_off_rate, 3p_recovery_post_implementation.
- Cuando se comparen países: normalizar primero.

## Output esperado
Siempre: número que soporte la narrativa.
Métrica operativa (capacidad) + métrica económica (cost avoidance 3P).
Sin ambos números, el business case está incompleto.
