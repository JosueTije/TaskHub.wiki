# Pruebas caja negra

## Resumen

| Indicador | Valor |
|---|---:|
| Total de casos de prueba | 114 |
| Casos aprobados (Pass) | 104 |
| Casos fallidos (Fail) | 10 |
| Porcentaje de aprobación | 91.23% |
| Porcentaje de fallo | 8.77% |

---

## Distribución por prioridad

| Prioridad | Cantidad |
|---|---:|
| Alta | 93 |
| Media | 14 |
| Baja | 7 |

---

## Distribución por componente

| Componente | Casos |
|---|---:|
| Gamificación | 21 |
| Métricas | 18 |
| Inteligencia Artificial | 16 |
| Gestión Ágil | 14 |
| Developer | 10 |
| Proyectos | 9 |
| No Funcional | 9 |
| Navegación | 6 |
| Autenticación | 4 |
| Archivo | 4 |
| Dashboard | 3 |
---

## Casos con resultado Fail

| ID | Componente | Prioridad | Caso de prueba | Resultado esperado | Resultado actual | Ejecutado por |
|---|---|---|---|---|---|---|
| AUTH-03 | Autenticación | Baja | Recordar sesión (Remember Me) | Sesión persiste activa | La sesión expiró | Fatima |
| DASH-01 | Dashboard | Alta | Visualizar métricas globales | Visualización de KPIs y riesgo | Datos desfasados | Ivan |
| DASH-03 | Dashboard | Alta | Tabla de proyectos activos | Tabla completa con columnas | Tabla vacía | Josue |
| PROJ-02 | Proyectos | Alta | Gestionar miembros equipo | Lista de equipo actualizada | Error de servidor | Julieta |
| ARCH-02 | Archivo | Media | Búsqueda archivados | Resultados filtrados | Búsqueda lenta | Fatima |
| ARCH-03 | Archivo | Media | Contadores resumen | Totales de proyectos/tickets | Totales erróneos | Julieta |
| IA-002 | Inteligencia Artificial | Alta | Simulación | Recálculo de duración | Simulación falló | Julieta |
| IA-015 | Inteligencia Artificial | Media | Exportar PDF | Archivo PDF descargado | Exportación falló | Josue |
| NFR-006 | No Funcional | Alta | Carga < 3 segundos | Tiempo carga < 3s | Carga lenta | Marco |
| NFR-009 | No Funcional | Media | Sesiones inactividad | Sesión expira | Sesión activa | Julieta |

---

La matriz completa de casos de prueba se encuentra documentada en el
[siguiente archivo](https://github.com/user-attachments/files/27031102/Pruebas.caja.negra.Casos.de.Prueba.xlsx) que tiene:

- identificador del caso
- componente
- prioridad
- descripción
- pre-requisitos
- pasos
- resultado esperado
- resultado actual
- estatus
- y responsable de ejecución.

# Pruebas caja blanca

[Code Reviews](https://github.com/user-attachments/files/27031962/Code.Reviews.zip)

