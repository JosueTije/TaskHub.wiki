# 3 Requisitos funcionales y no funcionales

## Autenticación

### Descripción de requisitos del software

| ID | Requerimiento | Historia de Usuario | Criterios de Aceptación |
|---|---|---|---|
| AUTH-001 | Login con identificación de rol (Admin, PM, Developer) | Como usuario de TaskHub, quiero iniciar sesión seleccionando mi rol para acceder a las funcionalidades correspondientes a mi perfil. | 1. El formulario muestra campos de email, contraseña y selector de rol.<br>2. El sistema valida credenciales y rol seleccionado.<br>3. Redirige al dashboard correspondiente al rol.<br>4. Mensaje de error sin revelar qué campo falló. |
| AUTH-002 | Función de recuperación de contraseña (Forgot Password) | Como usuario, quiero recuperar mi contraseña para no perder acceso. | 1. Enlace 'Olvidé mi contraseña' en login.<br>2. Envío de correo con enlace de recuperación.<br>3. El enlace expira en 24 horas.<br>4. Nueva contraseña cumple requisitos de seguridad. |
| AUTH-003 | Función de recordar sesión (Remember Me) | Como usuario, quiero que recuerde mi sesión para no iniciar sesión cada vez. | 1. Checkbox 'Recordarme' en el formulario.<br>2. Sesión persiste 30 días si está marcado.<br>3. Sesión expira al cerrar navegador si no está marcado.<br>4. Logout manual disponible. |
| AUTH-004 | Selector de rol en la barra lateral | Como usuario, quiero cambiar la vista de rol desde la barra lateral. | 1. Selector con roles disponibles en sidebar.<br>2. Interfaz se actualiza al seleccionar rol.<br>3. Rol activo resaltado visualmente.<br>4. No requiere cerrar sesión. |

## Dashboard

### Descripción de requisitos del software

| ID | Requerimiento | Historia de Usuario | Criterios de Aceptación |
|---|---|---|---|
| DASH-001 | Métricas globales: avance, tiempo real vs estimado, hitos, riesgo | Como Admin, quiero un resumen ejecutivo de todos los proyectos. | 1. Tarjetas con avance global %, tiempo real vs estimado, hitos atrasados, nivel de riesgo.<br>2. Riesgo como Low/Medium/High con color.<br>3. Datos en tiempo real.<br>4. Tendencia respecto a periodo anterior. |
| DASH-002 | Gráfica de tiempo planeado vs actual | Como Admin, quiero comparar tiempo planeado vs actual. | 1. Gráfica de líneas: Planificado y Real.<br>2. Eje X: tiempo, Y: % avance.<br>3. Colores diferenciados.<br>4. Tooltip con valor exacto. |
| DASH-003 | Tabla de proyectos activos con % avance, riesgo, SV, estado | Como Admin, quiero una tabla de proyectos activos con métricas clave. | 1. Columnas: nombre, % avance, riesgo, SV, estado, acción.<br>2. Indicadores de color para riesgo.<br>3. Botón ver detalles.<br>4. Ordenable por columna. |

## Proyectos

### Descripción de requisitos del software

| ID | Requerimiento | Historia de Usuario | Criterios de Aceptación |
|---|---|---|---|
| PROJ-001 | KPIs estratégicos: % avance, SV, SPI, hitos, bloqueados, riesgo | Como Admin/PM, quiero ver KPIs del proyecto. | 1. Tarjetas con % avance, SV, SPI, hitos atrasados, tickets bloqueados, riesgo.<br>2. Tendencia con flecha y delta.<br>3. Valores críticos en rojo.<br>4. Estado actual del proyecto. |
| PROJ-002 | Visualizar miembros y agregar developers | Como Admin/PM, quiero gestionar miembros del equipo. | 1. Lista de miembros con avatar, nombre, rol.<br>2. Botón agregar developer.<br>3. Búsqueda por nombre o email.<br>4. Opción de remover miembros. |
| PROJ-003 | Resumen equipo: totales, activos, tareas, performance | Como Admin/PM, quiero métricas resumen del equipo. | 1. Contadores: totales, activos, tareas asignadas, performance.<br>2. Activos = con tickets en progreso.<br>3. Performance = tasa de completado.<br>4. Actualización al modificar tickets. |
| PROJ-004 | Gráfica progreso vs tiempo planeado/actual | Como Admin/PM, quiero ver evolución del progreso. | 1. Gráfica líneas: Planificado y Real.<br>2. Eje X: fechas, Y: % (0-100%).<br>3. Identificación visual adelanto/retraso.<br>4. Leyenda con colores. |
| PROJ-005 | Cerrar/archivar proyectos (Admin) | Como Admin, quiero cerrar proyectos completados. | 1. Solo Admin ve botón cerrar.<br>2. Confirmación requerida.<br>3. Proyecto se mueve a Archivo.<br>4. Datos históricos intactos. |
| PROJ-006 | Registro de usuarios (nombre, email, rol, depto) | Como Admin, quiero registrar usuarios. | 1. Formulario: nombre, email, rol, departamento.<br>2. Email único.<br>3. Validación de formato.<br>4. Email con credenciales.<br>5. Solo Admin. |
| PROJ-007 | Crear proyectos con toda la información | Como Admin, quiero crear proyectos. | 1. Formulario completo: nombre, desc, fechas, PM, presupuesto, prioridad, riesgo.<br>2. PM de lista de usuarios PM.<br>3. Fecha fin > fecha inicio.<br>4. Solo Admin. |
| PROJ-008 | Lista de proyectos con portafolio y alertas | Como Admin/PM, quiero lista de proyectos con alertas. | 1. Lista con nombre, estado, avance, riesgo.<br>2. Alerta visual en riesgo alto.<br>3. PM ve solo asignados; Admin ve todos.<br>4. Búsqueda y filtros. |
| PROJ-009 | Acciones rápidas | Como Admin/PM, quiero accesos directos. | 1. Botones/tarjetas de acceso rápido.<br>2. Resumen ejecutivo, métricas, IA.<br>3. Redirige a sección correspondiente. |

## Archivo

| ID | Requerimiento | Historia de Usuario | Criterios de Aceptación |
|---|---|---|---|
| ARCH-001 | Sección Archivo con datos históricos completos | Como Admin, quiero acceder a proyectos cerrados. | 1. Sección exclusiva Admin.<br>2. Acceso completo: sprints, tickets, métricas, etc.<br>3. Solo lectura.<br>4. Mensaje informativo. |
| ARCH-002 | Búsqueda por nombre o PM | Como Admin, quiero buscar en archivo. | 1. Campo de búsqueda.<br>2. Por nombre de proyecto o PM.<br>3. Filtrado en tiempo real.<br>4. Mensaje si no hay resultados. |
| ARCH-003 | Contadores resumen | Como Admin, quiero resumen cuantitativo. | 1. 4 tarjetas: Archivados, Completados 100%, Miembros, Tickets.<br>2. Valores agregados.<br>3. Actualizados al archivar. |
| ARCH-004 | Botón volver a Activos | Como Admin, quiero regresar fácilmente. | 1. Botón visible 'Volver a Proyectos Activos'.<br>2. Redirige a lista activos. |

## Gestión Ágil

| ID | Requerimiento | Historia de Usuario | Criterios de Aceptación |
|---|---|---|---|
| AGILE-001 | Crear sprints | Como Admin/PM, quiero crear sprints. | 1. Formulario: nombre, fechas, horas, estado, nota.<br>2. Fechas dentro del rango del proyecto.<br>3. No dos sprints activos simultáneamente. |
| AGILE-002 | Concluir sprints | Como Admin/PM, quiero cerrar sprints. | 1. Solo sprint 'Activo'.<br>2. Estado → 'Completado'.<br>3. Tickets no terminados arrastrados.<br>4. Resumen con métricas finales. |
| AGILE-003 | Crear tickets | Como Admin/PM, quiero crear tickets en sprints. | 1. Formulario: título, desc, responsable, SP, prioridad, estado, sprint.<br>2. Responsable de miembros del proyecto.<br>3. SP numéricos positivos.<br>4. Aparece en tabla y Kanban. |
| AGILE-004 | Vista tabla de tickets | Como Admin/PM, quiero vista estructurada. | 1. Tabla: ID, título, responsable, SP, prioridad, estado, acciones.<br>2. Ordenable.<br>3. Filtrable.<br>4. Por sprint seleccionado. |
| AGILE-005 | Vista Kanban | Como Admin/PM, quiero gestión visual. | 1. Columnas: Backlog, In Progress, Done, Blocked.<br>2. Tarjetas con título, responsable, prioridad.<br>3. Drag & drop entre columnas.<br>4. Estado se actualiza automáticamente. |
| AGILE-006 | Actualizar tickets | Como Admin/PM, quiero actualizar atributos. | 1. Cambiar estado, prioridad, asignado, SP.<br>2. Cada cambio en log de actividad. |
| AGILE-007 | Time tracking por ticket | Como Admin/PM, quiero comparar estimado vs real. | 1. Horas estimadas y reales por ticket.<br>2. Actualización con time entries.<br>3. Indicador si excede estimado.<br>4. % de desviación. |
| AGILE-008 | Descripción, bloqueo, comentarios | Como Admin/PM, quiero gestionar detalles. | 1. Editar descripción.<br>2. Toggle bloqueado.<br>3. Descripción del bloqueador.<br>4. Comentarios con autor y timestamp.<br>5. Orden cronológico. |
| AGILE-009 | Dashboard sprint actual | Como Admin/PM, quiero dashboard del sprint. | 1. Progreso general %.<br>2. Capacidad: horas usadas vs disponibles.<br>3. Tickets por estado.<br>4. Tiempo real. |
| AGILE-010 | Burndown Chart | Como Admin/PM, quiero burndown del sprint. | 1. Línea ideal y real.<br>2. Eje X: días, Y: SP restantes.<br>3. Actualización diaria.<br>4. Líneas diferenciadas. |
| AGILE-011 | Diagrama de Gantt (opcional) | Como usuario, quiero ver Gantt del proyecto. | 1. Tickets como barras horizontales.<br>2. Fecha inicio/fin.<br>3. Color por estado/prioridad.<br>4. Scroll horizontal. |
| AGILE-012 | Visualizar bloqueadores | Como Admin/PM, quiero ver bloqueadores activos. | 1. Lista con descripción.<br>2. Quién reportó y cuándo.<br>3. Filtro activos vs resueltos.<br>4. Resaltar los más antiguos. |
| AGILE-013 | Feed de actividad | Como Admin/PM, quiero feed cronológico. | 1. Orden cronológico descendente.<br>2. Tickets completados, bloqueadores, comentarios, cambios.<br>3. Usuario, acción, timestamp.<br>4. Scroll para más. |
| AGILE-014 | Tabla gamificación sprint | Como usuario, quiero ranking de puntos. | 1. Developers ordenados por puntos.<br>2. Posición, nombre, puntos.<br>3. Resaltado del líder. |

## Métricas

| ID | Requerimiento | Historia de Usuario | Criterios de Aceptación |
|---|---|---|---|
| MET-001 | KPIs en tarjetas con tendencias | Como Admin/PM, quiero KPIs con tendencia. | 1. Avance %, SV %, SPI, Hitos Retrasados, Riesgo.<br>2. Flecha de tendencia + delta.<br>3. Verde (positivo) / rojo (negativo). |
| MET-002 | Gráfica Planned vs Actual histórico | Como Admin/PM, quiero evolución histórica. | 1. Líneas Planificado y Real.<br>2. Datos por semana.<br>3. Leyenda diferenciada.<br>4. Tooltips. |
| MET-003 | Filtro por proyecto | Como Admin/PM, quiero filtrar por proyecto. | 1. Dropdown con proyectos.<br>2. Métricas se actualizan.<br>3. PM solo ve asignados. |
| MET-004 | Velocidad del Sprint | Como Admin/PM, quiero ver velocidad. | 1. Puntos completados / totales.<br>2. Barra de progreso.<br>3. Actualización automática.<br>4. Comparación con histórico. |
| MET-005 | Capacidad vs Horas Utilizadas | Como Admin/PM, quiero ver capacidad. | 1. Horas usadas vs disponibles.<br>2. % utilización.<br>3. Alerta si > 95%.<br>4. Barra con color. |
| MET-006 | % Cumplimiento del Sprint | Como Admin/PM, quiero ver cumplimiento. | 1. % con barra de progreso.<br>2. Línea target 100%.<br>3. Tickets completados / planeados. |
| MET-007 | Contadores: Completados, Planeados, Arrastrados | Como Admin/PM, quiero ver flujo del sprint. | 1. Tres contadores.<br>2. Arrastrados = del sprint anterior.<br>3. Tiempo real.<br>4. Colores diferenciados. |
| MET-008 | Lead Time Promedio | Como Admin/PM, quiero lead time. | 1. Promedio en días.<br>2. Desde creación hasta completado.<br>3. Solo tickets Done.<br>4. Comparación con sprint anterior. |
| MET-009 | Burndown Chart en métricas | Como Admin/PM, quiero burndown en métricas. | 1. Línea ideal y real.<br>2. Días del sprint vs SP restantes.<br>3. Leyenda Ideal/Real.<br>4. Actualización diaria. |
| MET-010 | Tabla métricas por developer | Como Admin/PM, quiero métricas individuales. | 1. Tabla: Developer, Tickets, Avg Time, % Estimación, Bloqueadores, Puntos.<br>2. Ordenada por puntos.<br>3. Ordenable por columna.<br>4. Avatar + nombre. |
| MET-011 | Desempeño Comparativo (barras) | Como Admin/PM, quiero comparar developers. | 1. Barras horizontales.<br>2. Longitud = puntos.<br>3. Mayor a menor.<br>4. Valores numéricos. |
| MET-012 | Probabilidad de Incumplimiento | Como Admin/PM, quiero probabilidad calculada por IA. | 1. % + nivel de riesgo.<br>2. Color por severidad.<br>3. Basado en SPI, hitos, velocidad.<br>4. Se actualiza al acceder. |
| MET-013 | Impacto Estimado (días retraso) | Como Admin/PM, quiero días de retraso proyectados. | 1. Tarjeta con días estimados.<br>2. Texto descriptivo.<br>3. Usa tendencia actual.<br>4. Solo si hay probabilidad de retraso. |
| MET-014 | Factores Principales | Como Admin/PM, quiero factores de riesgo. | 1. Lista con barras de %.<br>2. Hitos retrasados, Bloqueadores, Baja velocidad.<br>3. Orden descendente.<br>4. Color por severidad. |
| MET-015 | Análisis Automático IA | Como Admin/PM, quiero diagnóstico IA. | 1. Texto con diagnóstico y recomendaciones.<br>2. Botón 'Ver Simulación Completa'.<br>3. Menciona métricas clave. |
| MET-016 | Score Compuesto (0-100) | Como Admin/PM, quiero score general. | 1. Indicador circular 0-100.<br>2. Rojo <50, amarillo 50-75, verde >75.<br>3. Integra avance, cumplimiento, calidad.<br>4. Etiqueta descriptiva. |
| MET-017 | Categorización del proyecto | Como Admin/PM, quiero categorización clara. | 1. Etiqueta: En Riesgo, En Tiempo, Atrasado, etc.<br>2. Color por severidad.<br>3. Derivada del Score. |
| MET-018 | Desglose: Fortalezas, Mejoras, Críticos | Como Admin/PM, quiero desglose del score. | 1. Tres contadores.<br>2. Cantidad de factores por categoría.<br>3. Expandibles.<br>4. Críticos resaltados. |

## IA

| ID | Requerimiento | Historia de Usuario | Criterios de Aceptación |
|---|---|---|---|
| IA-001 | Análisis de riesgo IA | Como Admin/PM, quiero análisis de riesgo automatizado. | 1. Análisis con datos del proyecto.<br>2. Identifica factores de riesgo.<br>3. Nivel de riesgo general.<br>4. Regenerable bajo demanda. |
| IA-002 | Simular escenarios | Como Admin/PM, quiero simular cambios. | 1. Controles: developers, horas/día, priorización.<br>2. Genera tres escenarios.<br>3. Valores iniciales = configuración actual.<br>4. Múltiples simulaciones. |
| IA-003 | Escenario Actual | Como Admin/PM, quiero proyección actual. | 1. Duración, costo, SP restantes, velocidad, riesgo.<br>2. Basado en tendencia actual.<br>3. Se actualiza con variables. |
| IA-004 | Escenario Optimista | Como Admin/PM, quiero mejor escenario. | 1. Duración, costo, velocidad, ROI.<br>2. Resumen 3 puntos.<br>3. Diferenciado en verde.<br>4. Parámetros optimizados. |
| IA-005 | Escenario Pesimista | Como Admin/PM, quiero peor escenario. | 1. Duración, costo, velocidad, riesgo, prob. retraso.<br>2. Diferenciado en rojo.<br>3. Condiciones desfavorables.<br>4. Advertencias de riesgos. |
| IA-006 | Comparación 3 escenarios | Como Admin/PM, quiero comparar lado a lado. | 1. Tabla/gráfica comparativa.<br>2. Duración y costo.<br>3. Resaltado el recomendado.<br>4. Diferencias rápidas. |
| IA-007 | Recomendación IA | Como Admin/PM, quiero recomendación clara. | 1. Texto con recomendación específica.<br>2. Basada en tres escenarios.<br>3. Acciones concretas.<br>4. Al final de la simulación. |
| IA-008 | Plan recuperación: problema + factores | Como Admin/PM, quiero plan que identifique el problema. | 1. Problema descrito.<br>2. Factores con impacto (alto/medio/bajo).<br>3. Descripción y evidencia.<br>4. Se genera cuando hay riesgo. |
| IA-009 | Acciones recomendadas + timeline | Como Admin/PM, quiero acciones con timeline. | 1. Acciones priorizadas.<br>2. Timeline estimado.<br>3. Específicas y accionables.<br>4. Responsable sugerido. |
| IA-010 | Impacto esperado + costo vs beneficio | Como Admin/PM, quiero evaluar costo-beneficio. | 1. Mejoras proyectadas.<br>2. Costo vs beneficio cuantificado.<br>3. Métricas antes vs después.<br>4. Visual y resumido. |
| IA-011 | Recomendación final | Como Admin/PM, quiero recomendación final. | 1. Texto conciso.<br>2. Beneficios principales.<br>3. Urgencia de implementación. |
| IA-012 | Chat conversacional con asistente IA | Como Admin/PM, quiero conversar con IA. | 1. Chat con input y botón enviar.<br>2. Acceso a datos del sistema.<br>3. Respuestas contextuales.<br>4. Historial en sesión. |
| IA-013 | Sugerencias rápidas | Como Admin/PM, quiero preguntas sugeridas. | 1. Tarjetas de sugerencias.<br>2. Click envía pregunta.<br>3. Al inicio de conversación. |
| IA-014 | Respuestas con KPIs y gráficas inline | Como Admin/PM, quiero datos visuales en respuestas. | 1. Tarjetas KPI inline.<br>2. Gráficas de tendencia.<br>3. Datos reales.<br>4. Formato legible. |
| IA-015 | Exportar PDF | Como Admin/PM, quiero exportar en PDF. | 1. Botón 'Exportar PDF'.<br>2. PDF completo.<br>3. Incluye gráficas.<br>4. Formato profesional. |
| IA-016 | Disclaimer | Como Admin/PM, quiero aviso de limitaciones. | 1. Texto visible permanente.<br>2. Puede cometer errores.<br>3. Verificar con reportes.<br>4. No se puede ocultar. |

## Gamificación

| ID | Requerimiento | Historia de Usuario | Criterios de Aceptación |
|---|---|---|---|
| GAM-001 | Top 3 Developers Globales | Como usuario, quiero ver los 3 mejores. | 1. Tarjetas: avatar, nombre, nivel, puntos, streak.<br>2. Orden descendente.<br>3. Indicador ganador.<br>4. Basado en periodo. |
| GAM-002 | Ranking Global | Como usuario, quiero ranking completo. | 1. Tabla: posición, Developer+badge, Proyecto, Puntos, Alta Prioridad, % Estimación.<br>2. Por puntos descendente.<br>3. Top 3 con indicadores.<br>4. Scroll disponible. |
| GAM-003 | Gráfica Tendencia Global | Como usuario, quiero evolución de puntos. | 1. Líneas por proyecto por semana.<br>2. Leyenda con colores.<br>3. Tooltip con valores. |
| GAM-004 | Detalle por Proyecto | Como usuario, quiero resumen por proyecto. | 1. Tarjetas: Score, Cumplimiento, Developers.<br>2. Botón detalle.<br>3. Ordenadas por score. |
| GAM-005 | Proyecto con Mejor Desempeño | Como Admin/PM, quiero identificar el mejor. | 1. Tarjeta destacada.<br>2. Score, Cumplimiento, Eficiencia.<br>3. Botón 'Ver Detalle'. |
| GAM-006 | Filtro por periodo | Como usuario, quiero filtrar por tiempo. | 1. Dropdown: 7, 30, 90 días, Todo.<br>2. Recalcula rankings.<br>3. Se mantiene al navegar. |
| GAM-007 | Resaltar developer actual | Como Developer, quiero verme resaltado. | 1. Fila con color distintivo.<br>2. Indicador 'Tú'.<br>3. En global y por proyecto. |
| GAM-008 | Niveles: Intermediate → Legend | Como Developer, quiero nivel por puntos. | 1. 6 niveles con badge de color.<br>2. Cálculo automático.<br>3. Badge visible en todas las vistas. |
| GAM-009 | Ganador General del Proyecto | Como usuario, quiero ver el líder. | 1. Tarjeta: avatar, nombre, nivel, puntos, streak.<br>2. Developer con más puntos.<br>3. Tiempo real. |
| GAM-010 | Ganador del Sprint Actual | Como usuario, quiero ver líder del sprint. | 1. Tarjeta: avatar, nombre, badge, puntos, %.<br>2. Solo sprint activo.<br>3. Actualización al completar. |
| GAM-011 | Score Total del Proyecto | Como usuario, quiero score de un vistazo. | 1. Número grande esquina superior.<br>2. Etiqueta 'Score Total'.<br>3. Suma de todos los puntos.<br>4. Tiempo real. |
| GAM-012 | Ranking Interno del Proyecto | Como usuario, quiero ranking de mi proyecto. | 1. Tabla: posición, Developer+badge, Puntos, Alta, % Est., Bloq.<br>2. Solo del proyecto.<br>3. Top 3 con color.<br>4. Logueado resaltado. |
| GAM-013 | Ticket Alta Prioridad: +20 pts | Como Developer, quiero más puntos por tickets difíciles. | 1. +20 puntos al completar ticket Alta.<br>2. Registro en historial.<br>3. Reflejo en rankings.<br>4. Asociado al ticket. |
| GAM-014 | Ticket Media Prioridad: +10 pts | Como Developer, quiero puntos por tickets media. | 1. +10 puntos al completar ticket Media.<br>2. Registro y reflejo.<br>3. Automático al Done. |
| GAM-015 | Ticket Baja Prioridad: +5 pts | Como Developer, quiero puntos por cualquier ticket. | 1. +5 puntos al completar ticket Baja.<br>2. Registro y reflejo.<br>3. Automático. |
| GAM-016 | Bonificación antes de estimación: +15 pts | Como Developer, quiero bonificación por eficiencia. | 1. +15 extra si actual_hours < estimated_hours.<br>2. Acumulable con puntos base.<br>3. Separado en historial. |
| GAM-017 | Bonificación bloqueador crítico: +25 pts | Como Developer, quiero puntos por resolver bloqueos. | 1. +25 al resolver bloqueador crítico.<br>2. Al cambiar active → resolved.<br>3. Al developer que resolvió.<br>4. Acumulable. |
| GAM-018 | Penalización ticket reabierto: -10 pts | Como Admin/PM, quiero penalizar reaberturas. | 1. -10 si Done → otro estado.<br>2. Al developer asignado.<br>3. Registro con motivo.<br>4. Automático. |
| GAM-019 | Penalización retraso: -15 pts | Como Admin/PM, quiero penalizar retrasos. | 1. -15 si completado después de estimado.<br>2. Compara completed_at con fecha sprint.<br>3. Automático. |
| GAM-020 | Gráfica evolución individual | Como usuario, quiero ver evolución de un developer. | 1. Gráfica al seleccionar developer.<br>2. Puntos acumulados en el tiempo.<br>3. Por sprint o semana.<br>4. Estado vacío con instrucción. |
| GAM-021 | Botón Volver a Global | Como usuario, quiero regresar al ranking global. | 1. Botón '← Volver a Global'.<br>2. Regresa a vista global.<br>3. Mantiene filtro periodo. |

## Developer

| ID | Requerimiento | Historia de Usuario | Criterios de Aceptación |
|---|---|---|---|
| DEV-001 | Métricas personales por proyecto | Como Developer, quiero mis métricas. | 1. Tarjetas: completados, en progreso, velocidad, tasa.<br>2. Filtro por sprint.<br>3. Datos del logueado.<br>4. Actualización al modificar. |
| DEV-002 | Streak, ranking, días/ticket, bugs, reviews | Como Developer, quiero métricas detalladas. | 1. Streak, posición, días/ticket, bugs, reviews, mejor streak.<br>2. Tarjetas individuales.<br>3. Destacadas las sobresalientes. |
| DEV-003 | Gráfica progreso actual vs planeado | Como Developer, quiero comparar progreso. | 1. Líneas planeado y actual.<br>2. Identificación adelanto/retraso.<br>3. Solo datos propios. |
| DEV-004 | Sprints y tickets tabla/Kanban | Como Developer, quiero ver mis sprints. | 1. Lista de sprints con tickets.<br>2. Vista tabla y Kanban.<br>3. Alternancia entre vistas.<br>4. Título, prioridad, estado, SP. |
| DEV-005 | Filtrar tickets asignados | Como Developer, quiero solo mis tickets. | 1. Toggle 'Mis tickets'.<br>2. Funciona en tabla y Kanban.<br>3. Fácil activar/desactivar. |
| DEV-006 | Progreso personal consolidado | Como Developer, quiero ver mi progreso. | 1. % completados.<br>2. Horas/semana vs disponibles.<br>3. Lista de tickets con estatus.<br>4. Tiempo real. |
| DEV-007 | Burndown personal | Como Developer, quiero mi burndown. | 1. Línea ideal y real.<br>2. Solo mis tickets.<br>3. Días vs SP restantes.<br>4. Actualización al completar. |
| DEV-008 | Gantt personal (opcional) | Como Developer, quiero Gantt de mis tareas. | 1. Solo mis tickets como barras.<br>2. Fecha inicio y fin.<br>3. Color por prioridad/estado.<br>4. Opcional. |
| DEV-009 | Tabla gamificación (vista Dev) | Como Developer, quiero ver ranking de mi proyecto. | 1. Tabla con developers y puntajes.<br>2. Mi fila resaltada.<br>3. Posición, nombre, puntos. |
| DEV-010 | Notificaciones de tickets | Como Developer, quiero notificaciones. | 1. Notificación al asignar ticket.<br>2. Título, proyecto, quien asignó.<br>3. Marcar como leída.<br>4. Indicador de pendientes.<br>5. Notifica cambios de prioridad/estado. |

## No Funcional

| ID | Requerimiento | Historia de Usuario | Criterios de Aceptación |
|---|---|---|---|
| NFR-001 | Tema oscuro (dark mode) | Como usuario, quiero tema oscuro. | 1. Fondo oscuro como base.<br>2. Consistente con Figma.<br>3. Contraste suficiente.<br>4. Elementos visibles. |
| NFR-002 | Paleta de colores consistente | Como usuario, quiero coherencia visual. | 1. Fondo #1A1A2E.<br>2. Acentos #E94560.<br>3. Azul informativo.<br>4. Consistencia total. |
| NFR-003 | Diseño responsive | Como usuario, quiero acceso multidispositivo. | 1. Escritorio, tablet, móvil.<br>2. Reorganización sin perder funcionalidad.<br>3. Tablas scrolleables.<br>4. Sidebar colapsable. |
| NFR-004 | Indicadores de color riesgo/prioridad | Como usuario, quiero identificación rápida. | 1. Rojo: alto. Amarillo: medio. Verde: bajo.<br>2. Consistencia en toda la plataforma. |
| NFR-005 | Tarjetas KPI con tendencias | Como usuario, quiero ver dirección. | 1. Flecha arriba/abajo.<br>2. Delta numérico.<br>3. Verde/rojo.<br>4. Vs periodo anterior. |
| NFR-006 | Gráficas < 3 segundos | Como usuario, quiero rapidez. | 1. Carga < 3 seg.<br>2. Indicador si > 500ms.<br>3. Cache cuando posible.<br>4. Renderizado progresivo. |
| NFR-007 | IA con indicador de carga | Como usuario, quiero feedback de IA. | 1. Indicador mientras procesa.<br>2. Animado.<br>3. Reintentar si > 30 seg.<br>4. 'Escribiendo...' en chat. |
| NFR-008 | RBAC frontend | Como Admin, quiero control de acceso. | 1. Admin: acceso total.<br>2. PM: proyectos, métricas, IA, gamificación.<br>3. Developer: sus métricas, tickets, gamificación.<br>4. Validación en rutas. |
| NFR-009 | Sesiones expiran por inactividad | Como Admin, quiero sesiones seguras. | 1. Expiración configurable.<br>2. Aviso 1 min antes.<br>3. Extensión con clic.<br>4. Redirige a login. |

# BE: Setup e Infraestructura

| ID | Requerimiento | Historia de Usuario | Criterios de Aceptación |
|---|---|---|---|
| BE-001 | Inicializar API backend en Node.js + Express | Como equipo de desarrollo, quiero una API base con Express para construir los endpoints del sistema. | 1. Proyecto Node.js inicializado con package.json.<br>2. Express configurado con estructura de carpetas (routes, controllers, middlewares, services).<br>3. Servidor arranca sin errores en puerto configurable.<br>4. Script de desarrollo con hot-reload (nodemon). |
| BE-002 | Configurar HTTPS (o proxy-ready) + CORS | Como equipo, quiero la API segura y accesible para el frontend. | 1. CORS configurado para permitir orígenes del frontend.<br>2. Headers de seguridad configurados.<br>3. Preparado para proxy reverso (Nginx/Caddy).<br>4. Variables de entorno para dominios permitidos. |
| BE-003 | Configurar variables de entorno (.env) | Como equipo, quiero gestión centralizada de configuración. | 1. Archivo .env con todas las variables necesarias.<br>2. .env.example documentado para el equipo.<br>3. Validación de variables requeridas al iniciar.<br>4. Diferentes perfiles: development, production, test. |
| BE-004 | Conexión a PostgreSQL | Como equipo, quiero conectar la API a la base de datos. | 1. Conexión exitosa a PostgreSQL usando DATABASE_URL.<br>2. Pool de conexiones configurado.<br>3. Manejo de reconexión automática.<br>4. Logs de estado de conexión. |
| BE-005 | Configurar Prisma ORM | Como equipo, quiero un ORM tipado para interactuar con la BD. | 1. Prisma instalado y configurado.<br>2. Schema base creado con datasource postgresql.<br>3. Prisma Client generado correctamente.<br>4. Scripts de generación en package.json. |
| BE-006 | Definir modelos Prisma (User, Project, Sprint, Ticket, etc.) | Como equipo, quiero los modelos de datos mapeados al ORM. | 1. Modelos definidos: User, Project, ProjectMember, Sprint, Ticket, TicketComment, Blocker, TimeEntry, Milestone, Notification, ActivityLog, GamificationPoints, DeveloperStreak, AIAnalysis, AIRecoveryPlan, AIChatMessage.<br>2. Relaciones correctamente definidas.<br>3. Enums para status, priority, role.<br>4. Campos timestamps (createdAt, updatedAt). |
| BE-007 | Migraciones y versionado del esquema | Como equipo, quiero versionar los cambios de BD. | 1. Primera migración genera todas las tablas.<br>2. Comando prisma migrate dev funcional.<br>3. Historial de migraciones versionado en Git.<br>4. Comando de reset de BD disponible. |
| BE-008 | Seeds iniciales (roles, usuarios demo, proyectos demo) | Como equipo, quiero datos iniciales para desarrollo y demo. | 1. Script seed crea: Admin, PM y Developer demo.<br>2. Crea al menos 2 proyectos con sprints y tickets.<br>3. Datos de gamificación de ejemplo.<br>4. Ejecutable con prisma db seed. |
| BE-019 | Health check endpoint | Como equipo DevOps, quiero verificar que la API está activa. | 1. GET /health retorna 200 con status 'ok'.<br>2. Incluye versión de la API.<br>3. Verifica conexión a BD.<br>4. Tiempo de respuesta < 200ms. |
| BE-020 | Validación de inputs (Zod) | Como equipo, quiero validar todas las entradas. | 1. Zod configurado como validador.<br>2. Schemas definidos para cada endpoint.<br>3. Errores de validación retornan 400 con detalle.<br>4. Middleware reutilizable de validación. |
| BE-021 | Manejo centralizado de errores + códigos HTTP | Como equipo, quiero respuestas de error consistentes. | 1. Middleware global de errores.<br>2. Formato estándar: {error, message, statusCode}.<br>3. Errores no manejados retornan 500.<br>4. Errores de Prisma mapeados a HTTP codes.<br>5. No expone stack traces en producción. |
| BE-022 | Seguridad básica (Helmet, sanitización) | Como equipo, quiero protección contra ataques comunes. | 1. Helmet configurado con headers de seguridad.<br>2. Sanitización de inputs contra XSS.<br>3. Protección contra injection.<br>4. Límite de tamaño de body. |
| BE-023 | Logging (request + error) | Como equipo, quiero trazabilidad de la API. | 1. Logger configurado (Winston/Pino).<br>2. Log de cada request: method, path, status, duration.<br>3. Log de errores con stack trace.<br>4. Niveles configurables por entorno. |

# BE: Autenticación y Seguridad

| ID | Requerimiento | Historia de Usuario | Criterios de Aceptación |
|---|---|---|---|
| BE-009 | Hashing de contraseñas (bcrypt/argon2) | Como equipo, quiero almacenar contraseñas de forma segura. | 1. Contraseñas hasheadas antes de almacenar.<br>2. Salt rounds configurables.<br>3. Función de comparación para login.<br>4. Nunca se almacena password en texto plano. |
| BE-010 | JWT access token + refresh token | Como equipo, quiero autenticación basada en tokens. | 1. Access token con expiración corta (15-30 min).<br>2. Refresh token con expiración larga (7-30 días).<br>3. Payload incluye userId, role, email.<br>4. Secretos JWT en variables de entorno. |
| BE-011 | Endpoint de login (por rol) | Como usuario, quiero autenticarme con mi rol. | 1. POST /auth/login acepta email, password, role.<br>2. Valida credenciales contra BD.<br>3. Retorna access_token y refresh_token.<br>4. Retorna datos del usuario (sin password).<br>5. Registra login en logs. |
| BE-012 | Endpoint de logout | Como usuario, quiero cerrar sesión de forma segura. | 1. POST /auth/logout invalida el refresh token.<br>2. Token queda en blacklist o se elimina de BD.<br>3. Retorna 200 con confirmación.<br>4. Access token sigue activo hasta expirar. |
| BE-013 | Endpoint remember me (token persistente) | Como usuario, quiero sesión persistente. | 1. POST /auth/login con flag rememberMe.<br>2. Si true, refresh token con expiración de 30 días.<br>3. Si false, expiración al cerrar sesión.<br>4. Se almacena en httpOnly cookie. |
| BE-014 | Endpoint recuperación de contraseña | Como usuario, quiero recuperar mi contraseña. | 1. POST /auth/forgot-password genera token temporal.<br>2. Token expira en 24h.<br>3. POST /auth/reset-password valida token y cambia password.<br>4. Invalida tokens anteriores de ese usuario. |
| BE-015 | Rotación/invalidación de refresh tokens | Como equipo, quiero tokens rotativos para seguridad. | 1. POST /auth/refresh rota el refresh token.<br>2. El token usado se invalida.<br>3. Si se detecta reutilización, invalida toda la familia.<br>4. Almacén de tokens en BD para control. |
| BE-016 | Middleware de autenticación | Como equipo, quiero proteger endpoints. | 1. Middleware extrae token del header Authorization.<br>2. Valida firma y expiración del JWT.<br>3. Inyecta user en req para uso posterior.<br>4. Retorna 401 si token inválido o expirado. |
| BE-017 | Middleware RBAC (Admin / PM / Developer) | Como equipo, quiero control de acceso por rol. | 1. Middleware acepta roles permitidos como parámetro.<br>2. Verifica req.user.role contra roles permitidos.<br>3. Retorna 403 si rol no autorizado.<br>4. Composable: authorize('admin','pm'). |
| BE-018 | Expiración de sesión por inactividad | Como Admin, quiero que sesiones inactivas expiren. | 1. Tracking de última actividad por usuario.<br>2. Periodo configurable (ej. 30 min).<br>3. Middleware verifica tiempo de inactividad.<br>4. Si excede, invalida la sesión y retorna 401. |
| BE-036 | Rate limiting (login + endpoints sensibles) | Como equipo, quiero protección contra fuerza bruta. | 1. Límite de intentos de login (ej. 5 en 15 min).<br>2. Rate limit global por IP.<br>3. Headers con límites restantes.<br>4. Retorna 429 al exceder.<br>5. Configurable por endpoint. |

# BE: Usuarios y Proyectos

| ID | Requerimiento | Historia de Usuario | Criterios de Aceptación |
|---|---|---|---|
| BE-024 | Endpoint registro de usuarios (solo Admin) | Como Admin, quiero registrar usuarios vía API. | 1. POST /users requiere rol Admin.<br>2. Acepta: fullName, email, role, department.<br>3. Valida email único.<br>4. Hashea password temporal.<br>5. Retorna usuario creado (sin password). |
| BE-025 | CRUD de usuarios (Admin) | Como Admin, quiero gestionar usuarios. | 1. GET /users lista con paginación y filtros.<br>2. GET /users/:id retorna detalle.<br>3. PUT /users/:id actualiza datos.<br>4. DELETE /users/:id desactiva (soft delete).<br>5. Solo Admin autorizado. |
| BE-026 | Gestión de roles y permisos | Como Admin, quiero asignar roles. | 1. PUT /users/:id/role cambia el rol.<br>2. Valida que el rol sea válido (admin/pm/developer).<br>3. Registra cambio en activity log.<br>4. Solo Admin. |
| BE-027 | CRUD de proyectos (Admin) | Como Admin, quiero gestionar proyectos. | 1. POST /projects crea proyecto.<br>2. GET /projects lista con paginación, filtros, búsqueda.<br>3. GET /projects/:id retorna detalle con relaciones.<br>4. PUT /projects/:id actualiza.<br>5. Solo Admin crea; Admin y PM ven. |
| BE-028 | Asignar PM a proyecto | Como Admin, quiero asignar PM. | 1. PUT /projects/:id/pm asigna PM.<br>2. Valida que el usuario tenga rol PM.<br>3. Registra cambio en activity log.<br>4. Solo Admin. |
| BE-029 | Agregar/quitar developers a proyecto | Como Admin/PM, quiero gestionar equipo. | 1. POST /projects/:id/members agrega developer.<br>2. DELETE /projects/:id/members/:userId remueve.<br>3. GET /projects/:id/members lista miembros.<br>4. Valida que el usuario sea developer.<br>5. PM solo en sus proyectos. |
| BE-030 | Consulta de proyectos activos | Como Admin/PM, quiero ver proyectos activos. | 1. GET /projects?status=active filtra activos.<br>2. PM solo ve los asignados.<br>3. Admin ve todos.<br>4. Incluye métricas resumen por proyecto. |
| BE-031 | Dashboard Admin: métricas globales | Como Admin, quiero métricas de todos los proyectos. | 1. GET /dashboard/admin retorna métricas.<br>2. Avance global, tiempo real vs estimado, hitos atrasados, riesgo.<br>3. Tabla resumen de proyectos activos.<br>4. Datos calculados en tiempo real o desde snapshots. |
| BE-032 | Dashboard Proyecto: KPIs estratégicos | Como Admin/PM, quiero KPIs de un proyecto. | 1. GET /projects/:id/dashboard retorna KPIs.<br>2. % avance, SV, SPI, hitos atrasados, tickets bloqueados, riesgo.<br>3. Incluye tendencia vs periodo anterior.<br>4. Datos del equipo: totales, activos, performance. |
| BE-033 | Archivar/cerrar proyecto | Como Admin, quiero archivar un proyecto. | 1. PUT /projects/:id/archive cambia status.<br>2. Registra archived_at.<br>3. Conserva todos los datos.<br>4. Solo Admin.<br>5. Requiere confirmación (flag en body). |
| BE-034 | Consulta de proyectos archivados + búsqueda | Como Admin, quiero buscar en archivo. | 1. GET /projects?status=archived lista archivados.<br>2. Filtro por nombre y PM.<br>3. Incluye métricas históricas.<br>4. Solo Admin. |
| BE-035 | Paginación, filtros y ordenamiento en listados | Como equipo, quiero listados eficientes. | 1. Paginación: page, limit, offset.<br>2. Filtros: por campo (status, priority, assignee).<br>3. Ordenamiento: sortBy, sortOrder.<br>4. Respuesta incluye total, page, totalPages.<br>5. Aplicado en: proyectos, tickets, usuarios, archivo. |

# BE: Gestión Ágil

| ID | Requerimiento | Historia de Usuario | Criterios de Aceptación |
|---|---|---|---|
| BE-037 | CRUD de sprints por proyecto | Como Admin/PM, quiero gestionar sprints vía API. | 1. POST /projects/:id/sprints crea sprint.<br>2. GET /projects/:id/sprints lista sprints.<br>3. PUT /sprints/:id actualiza.<br>4. Valida fechas dentro del rango del proyecto.<br>5. No dos sprints activos simultáneamente. |
| BE-038 | Cerrar sprint activo | Como Admin/PM, quiero cerrar sprint. | 1. PUT /sprints/:id/close cambia estado.<br>2. Solo si estado es 'activo'.<br>3. Calcula métricas finales del sprint.<br>4. Identifica tickets no completados.<br>5. Registra en activity log. |
| BE-039 | CRUD de tickets | Como Admin/PM, quiero gestionar tickets. | 1. POST /sprints/:id/tickets crea ticket.<br>2. GET /sprints/:id/tickets lista por sprint.<br>3. GET /tickets/:id retorna detalle.<br>4. PUT /tickets/:id actualiza.<br>5. Incluye relaciones: comments, blockers, time entries. |
| BE-040 | Actualizar ticket: estado/prioridad/asignado/SP | Como Admin/PM, quiero actualizar tickets. | 1. PUT /tickets/:id acepta cambios parciales.<br>2. Al cambiar estado a Done, registra completed_at.<br>3. Cada cambio genera entrada en ActivityLog.<br>4. Dispara cálculo de gamificación si aplica. |
| BE-041 | Marcar ticket como bloqueado | Como usuario, quiero reportar bloqueos. | 1. POST /tickets/:id/blockers crea bloqueador.<br>2. Cambia is_blocked a true automáticamente.<br>3. PUT /blockers/:id/resolve resuelve bloqueador.<br>4. Registra reported_by y resolved_by. |
| BE-042 | Comentarios en tickets | Como usuario, quiero comentar en tickets. | 1. POST /tickets/:id/comments agrega comentario.<br>2. GET /tickets/:id/comments lista en orden cronológico.<br>3. Incluye user_id y created_at.<br>4. Genera notificación al asignado. |
| BE-043 | Time tracking por ticket | Como usuario, quiero registrar tiempo. | 1. POST /tickets/:id/time-entries registra horas.<br>2. GET /tickets/:id/time-entries lista entradas.<br>3. Actualiza actual_hours del ticket (suma).<br>4. Valida horas positivas y fecha válida. |
| BE-044 | Vista Kanban: endpoint tickets por estado | Como frontend, quiero tickets agrupados por estado. | 1. GET /sprints/:id/tickets/kanban retorna agrupados.<br>2. Grupos: backlog, in_progress, done, blocked.<br>3. Incluye contadores por grupo.<br>4. Soporta filtros por assignee y priority. |
| BE-045 | Feed de actividad | Como usuario, quiero ver actividad reciente. | 1. GET /projects/:id/activity retorna actividades.<br>2. Paginado con cursor.<br>3. Filtrable por tipo de acción.<br>4. Incluye user, action, description, timestamp.<br>5. Metadata JSON para detalles adicionales. |
| BE-047 | Auditoría (createdAt/updatedAt + actorId) | Como equipo, quiero trazabilidad de cambios. | 1. Todos los modelos tienen createdAt y updatedAt.<br>2. ActivityLog registra actorId en cada evento.<br>3. Eventos: ticket_created, completed, blocked, reopened, sprint_created, etc.<br>4. Metadata almacena cambios anteriores y nuevos. |

# BE: Métricas

| ID | Requerimiento | Historia de Usuario | Criterios de Aceptación |
|---|---|---|---|
| BE-046 | Métricas de sprint (velocidad, capacidad, cumplimiento, lead time, burndown) | Como Admin/PM, quiero métricas del sprint vía API. | 1. GET /sprints/:id/metrics retorna todas las métricas.<br>2. Velocidad: SP completados / SP totales.<br>3. Capacidad: horas usadas / horas disponibles.<br>4. Cumplimiento: tickets done / tickets planeados.<br>5. Lead time: promedio días por ticket.<br>6. Burndown: array de datos por día. |
| BE-048 | Métricas estratégicas del proyecto (cards + tendencia) | Como Admin/PM, quiero KPIs con tendencia. | 1. GET /projects/:id/metrics/strategic retorna KPIs.<br>2. Avance, SV, SPI, Hitos, Riesgo.<br>3. Cada métrica incluye valor actual y delta vs anterior.<br>4. Tendencia calculada vs último snapshot. |
| BE-049 | Planned vs Actual histórico | Como Admin/PM, quiero datos históricos. | 1. GET /projects/:id/metrics/progress retorna serie temporal.<br>2. Datos por semana: planned_progress, actual_progress.<br>3. Desde inicio del proyecto hasta hoy.<br>4. Formato compatible con gráficas de línea. |
| BE-050 | Filtro por proyecto (endpoint) | Como frontend, quiero filtrar métricas por proyecto. | 1. Todos los endpoints de métricas aceptan project_id.<br>2. PM filtrado a proyectos asignados.<br>3. Admin sin restricción.<br>4. Validación de permisos. |
| BE-051 | Métricas por developer (tabla + comparativos) | Como Admin/PM, quiero métricas por developer. | 1. GET /projects/:id/metrics/developers retorna tabla.<br>2. Por developer: tickets, avg_time, estimation_accuracy, blockers, points.<br>3. Ordenable por cualquier campo.<br>4. Incluye datos de comparación. |
| BE-052 | Score compuesto 0-100 + desglose | Como Admin/PM, quiero score del proyecto. | 1. GET /projects/:id/metrics/score retorna score.<br>2. Score 0-100 calculado con pesos: avance, cumplimiento, calidad, equipo, riesgo.<br>3. Desglose: strengths[], improvements[], critical[].<br>4. Categorización: En Riesgo, En Tiempo, etc. |
| BE-053 | Jobs/servicios para cálculo y persistencia de métricas | Como equipo, quiero métricas precalculadas. | 1. Job periódico (cron) calcula snapshots de métricas.<br>2. Almacena en tabla MetricSnapshot.<br>3. Configurable: frecuencia (ej. cada 6h).<br>4. Endpoints usan snapshots para lecturas rápidas.<br>5. Recálculo manual disponible. |

# BE: Inteligencia Artificial

| ID | Requerimiento | Historia de Usuario | Criterios de Aceptación |
|---|---|---|---|
| BE-054 | Integración con API de Google Gemini | Como equipo, quiero conectar con Gemini para features IA. | 1. Cliente HTTP configurado para Google Gemini API.<br>2. API Key en variable de entorno.<br>3. Módulo de servicio reutilizable.<br>4. Manejo de respuestas y errores de la API. |
| BE-055 | Endpoint: análisis de riesgo IA | Como Admin/PM, quiero análisis de riesgo generado por IA. | 1. POST /projects/:id/ai/risk-analysis genera análisis.<br>2. Envía métricas del proyecto a Gemini.<br>3. Retorna: factores de riesgo, probabilidad incumplimiento, impacto estimado.<br>4. Almacena resultado en AI Analysis.<br>5. Incluye project_score y recomendación. |
| BE-056 | Endpoint: asistente conversacional | Como Admin/PM, quiero chatear con IA sobre mis proyectos. | 1. POST /projects/:id/ai/chat envía mensaje.<br>2. Contexto incluye métricas y datos del proyecto.<br>3. Respuesta puede incluir inline_data (KPIs, gráficas).<br>4. Historial se almacena en AIChatMessage.<br>5. Soporta sugerencias rápidas predefinidas. |
| BE-057 | Manejo de timeouts/reintentos y control de cuota | Como equipo, quiero resiliencia en llamadas IA. | 1. Timeout configurable (ej. 30 seg).<br>2. Reintentos automáticos (max 3) con backoff exponencial.<br>3. Límite de cuota por usuario/proyecto.<br>4. Retorna error amigable si se excede cuota.<br>5. Logging de uso de API. |
| BE-058 | Endpoint: exportar PDF del análisis/conversación | Como Admin/PM, quiero exportar análisis en PDF. | 1. GET /ai/analysis/:id/export genera PDF.<br>2. GET /ai/chat/:projectId/export genera PDF de conversación.<br>3. PDF con formato profesional TaskHub.<br>4. Incluye gráficas y KPIs del análisis.<br>5. Retorna archivo descargable. |
| BE-059 | Endpoint: simulación de escenarios | Como Admin/PM, quiero simular cambios. | 1. POST /projects/:id/ai/simulate acepta parámetros.<br>2. Parámetros: developers, hours_per_day, prioritization.<br>3. Retorna 3 escenarios: actual, optimista, pesimista.<br>4. Cada escenario: duración, costo, velocidad, riesgo.<br>5. Incluye comparación y recomendación. |
| BE-060 | Endpoint: plan de recuperación IA | Como Admin/PM, quiero plan de recuperación. | 1. POST /projects/:id/ai/recovery-plan genera plan.<br>2. Detecta problema principal.<br>3. Lista factores de riesgo con impacto.<br>4. Acciones recomendadas con timeline.<br>5. Análisis costo vs beneficio.<br>6. Almacena en AIRecoveryPlan. |
| BE-061 | Documentación de API (Swagger/OpenAPI) | Como equipo, quiero API documentada. | 1. Swagger UI en /api-docs.<br>2. Especificación OpenAPI 3.0 completa.<br>3. Todos los endpoints documentados con schemas.<br>4. Ejemplos de request/response.<br>5. Autenticación documentada. |

# BE: Gamificación y Developer

| ID | Requerimiento | Historia de Usuario | Criterios de Aceptación |
|---|---|---|---|
| BE-062 | Sistema de puntos por evento | Como sistema, quiero asignar puntos automáticamente. | 1. Al completar ticket: +20 (alta), +10 (media), +5 (baja).<br>2. Completar antes de estimación: +15 bonus.<br>3. Resolver bloqueador crítico: +25.<br>4. Ticket reabierto: -10.<br>5. Retraso en entrega: -15.<br>6. Almacena en GamificationPoints. |
| BE-063 | Ranking global (top 3 + tabla) | Como frontend, quiero ranking global. | 1. GET /gamification/ranking retorna ranking.<br>2. Ordenado por puntos descendente.<br>3. Incluye: posición, user, mainProject, points, highPriority, estimationAccuracy.<br>4. Top 3 separados para tarjetas destacadas. |
| BE-064 | Ranking por proyecto | Como frontend, quiero ranking por proyecto. | 1. GET /projects/:id/gamification/ranking.<br>2. Solo developers del proyecto.<br>3. Incluye: puntos, tickets alta prioridad, % estimación, bloqueadores.<br>4. Ganador general y ganador del sprint. |
| BE-065 | Niveles/badges por puntos acumulados | Como sistema, quiero calcular niveles. | 1. Cálculo automático: Intermediate → Advanced → Pro → Expert → Master → Legend.<br>2. Umbrales configurables.<br>3. Badge incluido en respuesta de usuario.<br>4. Se recalcula al acumular puntos. |
| BE-066 | Streak (días consecutivos activo) | Como sistema, quiero trackear streaks. | 1. Se incrementa al completar al menos 1 ticket en el día.<br>2. Se reinicia si un día laboral no hay actividad.<br>3. Almacena current_streak y best_streak.<br>4. Se consulta con GET /users/:id/streak. |
| BE-067 | Historial de puntos (auditoría) | Como Admin/PM, quiero ver historial de puntos. | 1. GET /users/:id/gamification/history lista transacciones.<br>2. Cada entrada: puntos, reason, ticket, proyecto, fecha.<br>3. Paginado.<br>4. Filtrable por proyecto y periodo. |
| BE-068 | Filtros por periodo (últimos 30 días, etc.) | Como frontend, quiero filtrar gamificación por periodo. | 1. Parámetro period: 7d, 30d, 90d, all.<br>2. Aplicable a rankings y gráficas.<br>3. Recalcula puntos dentro del rango.<br>4. Por defecto: 30d. |
| BE-069 | Módulo Developer: endpoints mis tickets | Como Developer, quiero ver solo mis tickets. | 1. GET /me/tickets retorna tickets asignados al logueado.<br>2. Filtrable por sprint y proyecto.<br>3. Incluye estado, prioridad, SP.<br>4. Soporta vista tabla y Kanban. |
| BE-070 | Métricas personales (por proyecto/sprint) | Como Developer, quiero mis métricas. | 1. GET /me/metrics retorna métricas personales.<br>2. Tickets completados, en progreso, velocidad, tasa.<br>3. Filtrable por proyecto y sprint.<br>4. Incluye streak, ranking, días/ticket. |
| BE-071 | Progreso personal (asignados vs completados) | Como Developer, quiero ver mi progreso. | 1. GET /me/progress retorna progreso.<br>2. % completados, horas/semana vs disponibles.<br>3. Lista de tickets propios con estatus.<br>4. Datos del sprint actual. |
| BE-072 | Burndown personal | Como Developer, quiero mi burndown. | 1. GET /me/burndown retorna datos de burndown.<br>2. Solo tickets asignados al developer.<br>3. Línea ideal y datos reales por día.<br>4. Filtrable por sprint. |
| BE-073 | Notificaciones | Como Developer, quiero recibir notificaciones. | 1. GET /me/notifications lista notificaciones.<br>2. POST /notifications/:id/read marca como leída.<br>3. Tipos: ticket_assigned, ticket_updated, sprint_started, blocker_reported, mention.<br>4. Conteo de no leídas disponible.<br>5. Se generan automáticamente en eventos relevantes. |

# BE: DevOps y Calidad

| ID | Requerimiento | Historia de Usuario | Criterios de Aceptación |
|---|---|---|---|
| BE-074 | Pruebas unitarias + integración | Como equipo, quiero código probado. | 1. Tests unitarios para servicios críticos (auth, RBAC, gamificación).<br>2. Tests de integración para CRUD endpoints.<br>3. Cobertura mínima del 70% en módulos críticos.<br>4. Framework: Jest + Supertest.<br>5. BD de test separada. |
| BE-075 | Configuración Docker (backend + postgres) | Como equipo, quiero despliegue reproducible. | 1. Dockerfile para el backend.<br>2. docker-compose.yml con backend + postgres.<br>3. Volúmenes para persistencia de BD.<br>4. Variables de entorno desde .env.<br>5. Funcional con docker-compose up. |
| BE-076 | Configuración CI (lint, test, build) | Como equipo, quiero integración continua. | 1. Pipeline CI (GitHub Actions o similar).<br>2. Pasos: lint, test, build.<br>3. Falla si hay errores de lint o tests.<br>4. Badge de estado en README.<br>5. Ejecución en cada push/PR. |
