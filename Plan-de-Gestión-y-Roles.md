# Plan de Gestión y Roles del Proyecto

## 👥 Matriz de Responsabilidades (RACI)

* **R:** Responsable | **A:** Aprueba | **C:** Colabora | **I:** Informado

| Actividad | Líder | Frontend | Backend | BD | Tester |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Análisis** | A | C | C | I | I |
| **Diseño** | A | R | R | C | I |
| **Desarrollo Frontend** | C | R | I | I | C |
| **Desarrollo Backend** | C | I | R | C | I |
| **Base de Datos** | I | I | C | R | I |
| **Integración** | A | R | R | C | C |
| **Pruebas** | C | I | I | I | R |
| **Entrega Final** | A | C | C | C | C |

---

## 📅 Cronograma y Fases (Estimado total: 16 semanas)
1. **Inicio y Análisis:** Semanas 1 y 2.
2. **Diseño:** Semanas 3 y 4.
3. **Desarrollo Frontend / Backend:** Semanas 5 a 11.
4. **Integración y Pruebas:** Semanas 12 a 15.
5. **Implementación:** Semana 16.

---

## ⚠️ Matriz de Riesgos Críticos
* **R01: Cambios en los requisitos (Crítico):** Mitigación mediante validaciones con el cliente en cada entrega parcial.
* **R03: Errores en la integración Frontend-Backend (Alto):** Mitigación mediante la ejecución de pruebas de integración periódicas.
* **R10: Vulnerabilidades de seguridad (Alto):** Mitigación implementando validaciones de datos estrictas y control de acceso por rol.