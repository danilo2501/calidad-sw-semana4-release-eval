# Evaluación de Release v1.0 - Sistema de Reservas Médicas

## 4.1 Identificación de Atributos Críticos
[cite_start]Para este sistema en el dominio de la salud, se han seleccionado los siguientes 3 atributos de calidad de la norma ISO/IEC 25010 como los más relevantes:

1. **Seguridad:** * **Justificación técnica:** El sistema maneja datos médicos sensibles. Es obligatorio garantizar la confidencialidad, integridad y protección contra accesos no autorizados para cumplir con normativas legales.
2. **Fiabilidad (Tolerancia a fallos y disponibilidad):**
   * **Justificación técnica:** Una caída del sistema o pérdida de datos impide la reserva de citas y afecta directamente la atención a los pacientes, impactando la operatividad clínica.
3. **Eficiencia de Desempeño:**
   * **Justificación técnica:** El sistema debe soportar un volumen alto de usuarios concurrentes (horas pico de agendamiento) sin degradación del servicio ni bloqueos en el endpoint principal.

---

## 4.2 y 4.3 Identificación de Hallazgos y Evaluación de Riesgo
[cite_start]Durante las pruebas de QA, se identificaron los siguientes 6 hallazgos[cite: 152]. [cite_start]Se ha evaluado su impacto, probabilidad y severidad (Alta, Media, Baja)[cite: 156]:

| Hallazgo | Atributo Afectado | Riesgo | Impacto | Probabilidad | Severidad |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1.** El endpoint `/health` devuelve errores HTTP 500 bajo una carga simultánea de 100 usuarios. | Eficiencia de Desempeño | Caída del servicio en horas pico. | Alto | Alta | **Alta** |
| **2.** La API permite agendar citas en fechas pasadas sin retornar un error de validación. | Adecuación Funcional | Inconsistencia de datos en la base de datos de citas. | Alto | Alta | **Alta** |
| **3.** No existe límite de peticiones (Rate Limiting) en la ruta de inicio de sesión. | Seguridad | Vulnerabilidad ante ataques de fuerza bruta. | Alto | Media | **Alta** |
| **4.** La respuesta de la consulta del historial médico demora más de 4 segundos en cargar. | Eficiencia de Desempeño | Abandono del usuario por lentitud del sistema. | Medio | Alta | **Media** |
| **5.** Errores de la base de datos exponen trazas de código al usuario final en la interfaz. | Seguridad / Usabilidad | Fuga de información técnica y confusión del usuario. | Medio | Media | **Media** |
| **6.** El sistema no envía notificación por correo al cancelar una cita exitosamente. | Adecuación Funcional | Desinformación del paciente y el médico sobre la disponibilidad. | Medio | Alta | **Media** |

---

## 4.4 Decisión de Release (Go / No-Go)

[cite_start]**Decisión:** **NO-GO (No se aprueba la liberación a producción)**[cite: 157, 158].

**Argumentación Técnica:**
[cite_start]Tras evaluar la calidad del Release v1.0, se determina que el sistema **NO está listo para producción**. Aunque el sistema cuenta con la funcionalidad principal, hemos detectado tres (3) hallazgos de **Severidad Alta** que comprometen atributos críticos definidos para el dominio de la salud:

1. Existe una vulnerabilidad de **Seguridad** al no contar con protección contra fuerza bruta en el inicio de sesión.
2. Hay un fallo grave en la **Adecuación Funcional/Fiabilidad**, permitiendo agendar citas en el pasado.
3. La **Eficiencia de desempeño** es deficiente; el servidor no soporta la carga mínima esperada en el endpoint principal.

**Conclusión:** Liberar este software en su estado actual representa un riesgo inaceptable. Se debe retornar el release al equipo de desarrollo para corregir los hallazgos de severidad alta antes de programar una nueva evaluación (Release v1.1).