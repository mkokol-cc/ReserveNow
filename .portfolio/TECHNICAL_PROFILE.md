# TECHNICAL PROFILE — ReserveNow

## 1. Identificación del proyecto
- **Nombre:** ReserveNow
- **URL:** https://github.com/mkokol-cc/ReserveNow
- **Visibilidad:** PUBLIC
- **Tipo:** backend
- **Estado (evaluado):** inactivo
- **Es demo:** No determinable / No evidente
- **Fecha de creación:** 2023-07-12
- **Última actualización (repo):** 2024-04-04
- **Último push:** 2024-01-03
- **Rama por defecto:** main
- **Cantidad de ramas (observadas por API):** 1
- **Commits (muestra):** 10 commits recientes recuperados (límite API); total histórico no determinable sin paginación completa.
- **Último commit (mensaje):** fix add public reserva
- **Lenguaje principal:** Java
- **Lenguajes (bytes):** Java (253557 bytes)
- **Tamaño repo:** 699 KB (metadato GitHub)
- **Completitud de inspección:** alta (cobertura amplia de archivos clave)

## 2. Resumen ejecutivo técnico
ReserveNow es un proyecto clasificado como backend en el dominio No determinado, con estado inactivo según última actividad (2024-01-03). La evidencia inspeccionada muestra un stack centrado en Spring Boot (Maven), Spring Data JPA, Spring Security, Spring Web y una orientación técnica backend orientada a servicios. El valor profesional principal está en Backend Developer, Java Developer, QA Automation (básico), con potencial de portfolio 8/10 y complejidad técnica estimada 10/10 (confianza 8/10).

## 3. Objetivo y problema que resuelve
- **Descripción declarada:** Sin descripción declarada en GitHub.
- **Objetivo técnico inferido:** Proyecto de tipo backend en dominio No determinado (objetivo inferido de estructura/código; requiere confirmación de negocio).
- **Problema de negocio/dominio:** No determinado (inferido a partir de nombre, estructura y código; no hay evidencia de requerimientos formales en el repo).
- **Evidencia:** `bin/pom.xml, pom.xml, src/main/java/com/sistema/controladores/AuthenticationController.java`.

## 4. Descripción funcional
- **Tipo de aplicación:** backend.
- **Dominio:** No determinado.
- **Usuarios previstos (inferidos):** 
- No determinable con evidencia estática suficiente.
- **Módulos/áreas funcionales detectadas:** 
- Backend - controladores: `AuthenticationController.java`, `UsuarioController.java`, `MPController.java`, `NotificationsController.java`, `PrivateNotificationsController.java`, `AsignacionRecursoTipoTurnoController.java`, `EstadoController.java`, `RecursoController.java`
- Servicios/lógica: `ProcedimientosAutomaticosService.java`, `MPService.java`, `PagoService.java`, `NotificationsService.java`, `EstadoService.java`, `NotificacionService.java`, `UsuarioService.java`, `WebSocketService.java`
- Persistencia/repositorios: `AsignacionRecursoTipoTurnoRepository.java`, `CambioEstadoRepository.java`, `EstadoRepository.java`, `HorarioEspecialRepository.java`, `HorarioRepository.java`, `NotificacionRepository.java`, `RecursoRepository.java`, `ReservaRepository.java`
- Modelo de datos: `AsignacionRecursoTipoTurno`, `CambioEstado`, `Comentario`, `Estado`, `Horario`, `Notificacion`, `Recurso`

## 5. Funcionalidades principales
### Implementadas / verificables en código
- Exposición de endpoints REST (evidencia: 13 mapeos detectados)
- Capa de controladores backend (11 archivos)
- Capa/servicios de lógica de negocio (8 archivos detectados)
- Acceso a datos con repositorios Spring Data (13 archivos)
- Modelado de entidades persistentes (7 entidades detectadas)
- Mecanismos de autenticación/autorización (indicios en código/config)
- Integración con MercadoPago (indicios en código/dependencias)
- Presencia de pruebas automatizadas (8 archivos de test/spec)
- Manejo de archivos/uploads (indicio)

### Parcialmente implementadas / con evidencia incompleta
- Pipeline CI/CD no evidenciado.
- Documentación formal de API (OpenAPI/Swagger) no evidenciada.

### Planificadas / no implementadas / no determinables
- No determinado / no evidenciado en la inspección.

## 6. Arquitectura del software
- **Estilo observado:** Capa de controladores (Spring MVC/REST), Capa de repositorios (Spring Data), Capa de servicios, Configuración de seguridad Spring Security, Modelo de entidades JPA.
- **Patrones/capas detectadas:** Capa de controladores (Spring MVC/REST), Capa de repositorios (Spring Data), Capa de servicios, Configuración de seguridad Spring Security, Modelo de entidades JPA.
- **Separación de responsabilidades:** Presente (capas controller/service/repository/component detectadas).
- **Estructura de directorios (muestra):** `.gitignore, .mvn/wrapper/maven-wrapper.jar, .mvn/wrapper/maven-wrapper.properties, bin/.gitignore, bin/.mvn/wrapper/maven-wrapper.jar, bin/.mvn/wrapper/maven-wrapper.properties, bin/mvnw, bin/mvnw.cmd, bin/pom.xml, bin/src/main/java/com/sistema/examenes/SistemaExamenesBackendApplication.class, bin/src/main/java/com/sistema/examenes/configuraciones/JwtAuthenticationEntryPoint.class, bin/src/main/java/com/sistema/examenes/configuraciones/JwtAuthenticationFilter.class...`
- **Indicadores de componentes principales:** controladores=11, servicios=8, repositorios=13, entidades=7, componentes Angular=0.

## 7. Stack tecnológico
- **Lenguajes:** Java (253557 bytes)
- **Frameworks:** Spring Boot (Maven), Spring Data JPA, Spring Security, Spring Web
- **Librerías:** Bean Validation (Jakarta Validation), JJWT, Lombok, Spring Mail, WebSocket
- **Bases de datos:** MySQL, PostgreSQL
- **Infraestructura:** No evidenciada
- **Testing:** Pruebas Java (src/test)
- **Integraciones:** MercadoPago, WhatsApp (integración)

## 8. Implementación del backend
- **Presencia:** Sí
- **Controladores:** 11 (`AuthenticationController.java, UsuarioController.java, MPController.java, NotificationsController.java, PrivateNotificationsController.java, AsignacionRecursoTipoTurnoController.java, EstadoController.java, RecursoController.java, ReservaController.java, ReservanteController.java`)
- **Servicios:** 8 Java / 0 TS
- **Repositorios:** 13
- **Endpoints detectados (muestra):**
| Método | Ruta | Handler | Archivo |
|---|---|---|---|
| GET | `/actual-usuario` | `obtenerUsuarioActual` | `src/main/java/com/sistema/controladores/AuthenticationController.java` |
| GET | `/usuario/{username}` | `obtenerUsuario` | `src/main/java/com/sistema/controladores/UsuarioController.java` |
| GET | `/usuario` | `obtenerUsuario` | `src/main/java/com/sistema/controladores/UsuarioController.java` |
| GET | `/v1.1/public/{nombreEspacio}` | `getUsuarioPorNombreEspacio` | `src/main/java/com/sistema/controladores/UsuarioController.java` |
| POST | `/usuario/new` | `guardarUsuario` | `src/main/java/com/sistema/controladores/UsuarioController.java` |
| PUT | `/usuario` | `editarUsuario` | `src/main/java/com/sistema/controladores/UsuarioController.java` |
| DELETE | `/usuario` | `eliminarUsuario` | `src/main/java/com/sistema/controladores/UsuarioController.java` |
| POST | `/notifications/bienvenida/{email}` | `mailBienvenida` | `src/main/java/com/sistema/notificaciones/NotificationsController.java` |
| POST | `/notifications/wpp` | `sendWpp` | `src/main/java/com/sistema/notificaciones/NotificationsController.java` |
| GET | `/mpprueba` | `probarIMPL` | `src/main/java/com/sistema/modelo/pagosMP/MPController.java` |
| POST | `/mpwebhook/licencia/payment-state/{id}` | `actualizarEstadoPago` | `src/main/java/com/sistema/modelo/pagosMP/MPController.java` |
| POST | `/mpwebhook/reserva/payment-state/{id}` | `actualizarEstadoSenia` | `src/main/java/com/sistema/modelo/pagosMP/MPController.java` |
| POST | `/v1.1notificacion/{idUsuario}` | `enviarNotificacion` | `src/main/java/com/sistema/nuevo/controladores/ReservaController.java` |
- **Validaciones / manejo de errores:** Indicios de validación (@Valid/Validator/constraints) detectados.
- **Observación:** Lógica de negocio concentrada en capa service (patrón habitual Spring) — verificar por evidencia de archivos.

## 9. Implementación del frontend
- **Presencia:** No evidenciada / no aplica
- **Componentes Angular:** 0
- **Rutas detectadas (muestra):** 
- No determinado / no evidenciado en la inspección.
- **Servicios frontend:** 0
- **Gestión de estado:** No aplica / no evidenciado
- **Formularios/validaciones:** No evidenciado.
- **Comunicación con API:** HttpClient/servicios HTTP detectados.

## 10. Diseño y persistencia de datos
- Entidades JPA detectadas: 7 (ver sección de modelo).
- Repositorios Spring Data detectados: 13.
- Motores/tecnologías declaradas: MySQL, PostgreSQL.
- Relaciones JPA declaradas (@OneToMany/@ManyToOne/etc.).
- **Entidades (muestra):**
- - `AsignacionRecursoTipoTurno` (`src/main/java/com/sistema/anterior/modelo/AsignacionRecursoTipoTurno.java`)
- - `CambioEstado` (`src/main/java/com/sistema/anterior/modelo/CambioEstado.java`)
- - `Comentario` (`src/main/java/com/sistema/anterior/modelo/Comentario.java`)
- - `Estado` (`src/main/java/com/sistema/anterior/modelo/Estado.java`)
- - `Horario` (`src/main/java/com/sistema/anterior/modelo/Horario.java`)
- - `Notificacion` (`src/main/java/com/sistema/anterior/modelo/Notificacion.java`)
- - `Recurso` (`src/main/java/com/sistema/anterior/modelo/Recurso.java`)

## 11. APIs e integraciones
- **APIs expuestas:** Sí, REST (según endpoints detectados)
- **Integraciones externas:** MercadoPago, WhatsApp (integración)
- **Comunicación interna:** Frontend Angular consume backend vía HTTP (indicio)

## 12. Seguridad
- Configuración Spring Security detectada.
- Manejo de JWT/filtro de autenticación detectado en código.
- Uso de PasswordEncoder/BCrypt para hash de contraseñas (indicio).
- Reglas de autorización por roles/authorities (indicio).

## 13. Infraestructura y DevOps
- No se detectaron artefactos DevOps/CI-CD en el árbol inspeccionado.
- **Variables de entorno / configuración:** application.properties/yml o .env.example detectados (indicio)

## 14. Testing y calidad
- Archivos de prueba detectados: 8.
- Herramienta/indicio: Pruebas Java (src/test).
- **Lint/format (observable):** No evidenciado.
- **Calidad estructural:** separación por capas/componentes observable.

## 15. Competencias técnicas demostradas
| Competencia | Evidencia de implementación | Tecnologías | Evidencia (archivos) | Profundidad |
|---|---|---|---|---|
| Diseño/implementación de API backend | Controladores/handlers REST detectados (11 controladores, 13 mapeos). | Spring Web/REST, Java | `src/main/java/com/sistema/controladores/AuthenticationController.java; src/main/java/com/sistema/controladores/UsuarioController.java; src/main/java/com/sistema/modelo/pagosMP/MPController.java` | Intermedia |
| Encapsulación de lógica de negocio | Capa de servicios separada (8 servicios). | Spring Service / servicios TS | `src/main/java/com/sistema/automatico/ProcedimientosAutomaticosService.java; src/main/java/com/sistema/modelo/pagosMP/MPService.java; src/main/java/com/sistema/modelo/pagosMP/PagoService.java` | Intermedia |
| Persistencia y modelado de datos | Entidades JPA: 7; repositorios: 13. | Spring Data JPA, Java | `src/main/java/com/sistema/anterior/modelo/AsignacionRecursoTipoTurno.java; src/main/java/com/sistema/anterior/modelo/CambioEstado.java; src/main/java/com/sistema/anterior/repositorios/AsignacionRecursoTipoTurnoRepository.java; src/main/java/com/sistema/anterior/repositorios/CambioEstadoRepository.java` | Intermedia |
| Seguridad y control de acceso | Indicios de JWT/guards/interceptores/config de seguridad en código. | Spring Security/JWT/Angular guards | `bin/pom.xml; bin/pom.xml; bin/pom.xml` | Intermedia |
| Testing automatizado (evidencia parcial) | 8 archivos de prueba/spec detectados. | Pruebas Java (src/test) | `src/test/java/com/sistema/examenes/SistemaExamenesBackendApplicationTests.java; src/test/java/com/sistema/examenes/servicios/test/AsignacionServiceTest.java; src/test/java/com/sistema/examenes/servicios/test/HorarioEspecialServiceTest.java` | Básica |
| Integración con servicios externos | Integraciones detectadas: MercadoPago, WhatsApp (integración). | MercadoPago, WhatsApp (integración) | `pom.xml; pom.xml; src/main/java/com/sistema/modelo/pagosMP/MPController.java` | Intermedia |


## 16. Estado actual del proyecto
- **Estado:** inactivo
- **Última actividad:** 2024-01-03
- **Mantenibilidad (observada):** media
- **Documentación existente:** README mínimo/ausente
- **Facilidad de instalación (estimada):** media si hay manifests (pom/package/docker) (no ejecutado).

## 17. Limitaciones y deuda técnica
- README ausente o mínimo: reduce contexto funcional declarativo.
- No se observó configuración de CI/CD en los archivos inspeccionados.
- Deuda técnica adicional: Sin CI/CD observable; reproducibilidad de despliegue depende de configuración manual.
- Deuda técnica adicional: Dependencias SNAPSHOT o configuración inestable (indicio en pom.xml).

## 18. Evaluación de valor profesional
- Complejidad técnica: **10/10** — basada en cantidad de módulos, stack, endpoints/entidades/componentes e integraciones detectadas.
- Profundidad de implementación: **7/10** — basada en capas presentes, volumen de artefactos y señales de seguridad/testing.
- Calidad técnica observable: **6/10** — basada en estructura, configuración, tests/CI y validaciones visibles (inspección estática).
- Relevancia profesional: **7/10** — alineación con prácticas demandadas (APIs, SPA, persistencia, integraciones).
- Potencial de portfolio: **8/10** — valor demostrativo para procesos de selección.
- Calidad documental observable: **4/10** — README/manifests/docs detectados (no incluye este informe generado).
- **Justificación global:** Evaluación conservadora basada en evidencia estática inspeccionada remotamente; no se ejecutó build ni tests.

## 19. Perfiles laborales relacionados
- Backend Developer
- Java Developer
- QA Automation (básico)

## 20. Conclusiones técnicas
ReserveNow es un proyecto clasificado como backend en el dominio No determinado, con estado inactivo según última actividad (2024-01-03). La evidencia inspeccionada muestra un stack centrado en Spring Boot (Maven), Spring Data JPA, Spring Security, Spring Web y una orientación técnica backend orientada a servicios. El valor profesional principal está en Backend Developer, Java Developer, QA Automation (básico), con potencial de portfolio 8/10 y complejidad técnica estimada 10/10 (confianza 8/10).
- **Recomendación para portfolio:** Priorizar en portfolio técnico por evidencia de implementación completa relativa.
