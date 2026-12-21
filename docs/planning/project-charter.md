

# FINOVEX -Project Charter
## Document Control

## 1. Project Information
- Company: Nexum Technologies
- Project: Finovex
- Version: 0.2.0
- Author: Kelvin M. Lopez
- Date: 2026-12-21
- status: In review
- Document ID: FIN-DOC-001

## 2. Project Description

Finovex es una aplicacion web de gestion financiera personal donde permita que los usuarios registrar y realizen seguimientos 
de sus gastos, ingresos y categorizar sus transaciones, establecer presupuestos mensuales y visualizar su situcion financiera mediante paneles intuitivos, sin la complejidad de los sistemas tradicionales de contabilidad.

## 3. Problem Statement
Muchas personas utilizan hojas de calculos complejas, anotaciones dispersas o metodos manuales para administrar sus finanzas personales.
La falta de una herramienta centralizada dificulta el seguimiento de ingresos y gastos, aumentala posibilidad de comenter errores de calculos y limita la capacidad de tomar decisiones financieras informadas. 

## 4. General Objective
Desarrollar un producto minmo viable (MVP) de una aplicacion web rapida, segura, eficiente y facil de utilizasr, que centralice la gestion financiera personal y proporcione informacion actualizada sobre ingresos, gastos, balances y presupuestos mensuales.

## 5. Specific Objectives
- Implementar una API RESTful utilizando Python y FastAPI para gestionar la autentificacion de usuarios y las operaciones CRUD(crear, modificar, eliminar y Leer) de las transacciones financieras.
- Disenar una base de datos relicional en SQLite para almacenar de forma fiable la informacion de usuarios, Transacciones, ingresos y Presupuestos.
- Crear interfaz *Fronted* adaptable(responsive) utilizando HTML, Javascript nativo, CSS.
- Proporcionar indicadores financieros y graficos que faciliten la interpretacion de los ingresos y gastos.
- Permitir el establecimientos y seguimientos de presupuestos mensuales.
- Implementar controles de seguridad, validacion y pruebas automatizadas.
- Mantener documentacion tecnica actualizada que facilite la evolucion del sistema.

## 6. Target Users

- Personas interesadas en mejorar la administracion de sus finanzas personales. 
- Usuarios que neseciten registrar sus ingresos y gastos diarios.
- Personas que desean establecer presupuestos y desarrollar habitos de ahorro.
- usuarios que buscan una alternativa sencilla a las hojas de calculo.
 
## 7. Project Scope

### In Scope
- Registro de usuario, inicio de sesion y cierre de sesion.
- Gestion segura de sesiones.
- aislamiento de la informacion financiera de cada usuario.
- Registro, consulta, modificacion, eliminacion de transacciones.
- Clasificacion de ingresos y gastos mediante categorias.
- Dashboard de indicadores Financieros.
- Filtrado de Transacciones por fechas, categorias y tipos.
- Creacion y seguimientos de presupuestos mensuales. 
- Interfaz web adaptable a diferentes dispositivos.

### Future Enhancements
- Exportacion de informacion en formato CSV.
- Alertas presupuestarias.
- Gestion de multiples cuentas financieras.
- Reportes financieros Avanzados.
- Evalucion de una migracion a PostgreSQL.
### Out of Scope
- Integracion directa con instituciones bancarias.
- Aplicacion movil nativas.
- conversion automatica de divisas.
- Contabilidad empresarial.
- Facturacion electronica.
- PRocesamientos de pagos reales.

## 8. Technology Stack

- Frontend: HTML, CSS, Javascript.
- Backend: Python, FastAPI.
- Database: SQLite.
- Version Control: Git.
- Repository: Github

## 9. Project Risks

ID| Risk | Impact | Mitigation

R-001| Limitaciones de concurrencia de SQLite| Medium| Limitar la carga inicial, realizar pruebas y evaluar PostgreSQL cuando sea necesario.
R-002| Acceso no autorizado a información financiera| High |Implementar autenticación, autorización, hashing seguro de contraseñas y pruebas de seguridad.
R-003| Crecimiento no controlado del alcance| Medium| Gestionar cambios mediante el Product Backlog y la aprobación del Product Owner.
R-004| Pérdida de información| High| Implementar copias de seguridad y procedimientos de recuperación.
R-005| Errores en cálculos monetarios| High| Utilizar una representación monetaria exacta y pruebas de las operaciones financieras.
R-006| Deuda técnica| Medium| Aplicar revisiones de código, refactorización y documentación continua.

## 10. Success Criteria 

- Los usuarios pueden registrarse, iniciar sesión y administrar sus transacciones correctamente.

- Un usuario autenticado puede registrar una transacción en menos de 30 segundos bajo las condiciones de usabilidad definidas.

- Los endpoints habituales de consulta alcanzan un tiempo de respuesta p95 inferior a 500 ms bajo las condiciones establecidas en el plan de pruebas.

- El backend alcanza una cobertura mínima de código del 80%.

- Todas las pruebas definidas para las funcionalidades críticas se ejecutan satisfactoriamente.

- Los usuarios no pueden acceder a información financiera perteneciente a otras cuentas.

- La interfaz funciona correctamente en los dispositivos y navegadores definidos en el plan de pruebas.

- No existen defectos críticos conocidos antes del lanzamiento.

- La documentación permite instalar y ejecutar el proyecto en un entorno de desarrollo.

## 11 Deliverables 

- Código fuente del frontend y backend.

- Base de datos y migraciones.

- Documentación de requisitos.

- Diagramas de arquitectura.

- Documentación de la API.

- Pruebas automatizadas.

- Manual de instalación.

- Manual de usuario.

- Primera versión funcional del MVP.
## 12. Approval
Technical Lead: Changes Requested
Junior Developer: Pendiente 

## 13 Revision History

Version | Date | Description
0.1.0 | 2026-12-21| Initial Project Charter.
0.2.0 | 2026-12-21| Technical review and Scope adjustments.
