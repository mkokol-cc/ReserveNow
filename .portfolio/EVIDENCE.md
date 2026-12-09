# EVIDENCE — ReserveNow

Evidencia técnica extraída por inspección remota (GitHub API) sin clonado local del repositorio.

## Archivos y artefactos clave
- `bin/pom.xml` — Manifiesto Maven: dependencias y stack backend.
- `pom.xml` — Manifiesto Maven: dependencias y stack backend.
- `src/main/java/com/sistema/controladores/AuthenticationController.java` — Controlador: endpoints/capa de entrada.
- `src/main/java/com/sistema/automatico/ProcedimientosAutomaticosService.java` — Servicio: lógica de negocio.
- `src/main/java/com/sistema/controladores/UsuarioController.java` — Controlador: endpoints/capa de entrada.
- `src/main/java/com/sistema/notificaciones/NotificationsController.java` — Controlador: endpoints/capa de entrada.
- `src/main/java/com/sistema/notificaciones/NotificationsService.java` — Servicio: lógica de negocio.
- `src/main/java/com/sistema/notificaciones/PrivateNotificationsController.java` — Controlador: endpoints/capa de entrada.
- `src/main/java/com/sistema/repositorios/LicenciaRepository.java` — Repositorio: acceso a datos.
- `src/main/java/com/sistema/repositorios/PagoRepository.java` — Repositorio: acceso a datos.
- `src/main/java/com/sistema/repositorios/UsuarioRepository.java` — Repositorio: acceso a datos.
- `src/main/java/com/sistema/servicios/UsuarioService.java` — Servicio: lógica de negocio.
- `src/main/java/com/sistema/websocket/WebSocketService.java` — Servicio: lógica de negocio.
- `src/main/java/com/sistema/anterior/repositorios/AsignacionRecursoTipoTurnoRepository.java` — Repositorio: acceso a datos.
- `src/main/java/com/sistema/anterior/repositorios/CambioEstadoRepository.java` — Repositorio: acceso a datos.
- `src/main/java/com/sistema/anterior/repositorios/EstadoRepository.java` — Repositorio: acceso a datos.
- `src/main/java/com/sistema/anterior/repositorios/HorarioRepository.java` — Repositorio: acceso a datos.
- `src/main/java/com/sistema/anterior/repositorios/NotificacionRepository.java` — Repositorio: acceso a datos.
- `src/main/java/com/sistema/anterior/repositorios/RecursoRepository.java` — Repositorio: acceso a datos.
- `src/main/java/com/sistema/anterior/repositorios/ReservaRepository.java` — Repositorio: acceso a datos.
- `src/main/java/com/sistema/anterior/repositorios/ReservanteRepository.java` — Repositorio: acceso a datos.
- `src/main/java/com/sistema/anterior/repositorios/TipoTurnoRepository.java` — Repositorio: acceso a datos.
- `src/main/java/com/sistema/modelo/pagosMP/MPController.java` — Controlador: endpoints/capa de entrada.
- `src/main/java/com/sistema/modelo/pagosMP/MPService.java` — Servicio: lógica de negocio.
- `src/main/java/com/sistema/modelo/pagosMP/PagoService.java` — Servicio: lógica de negocio.

## Endpoints REST detectados (muestra)
- `GET /actual-usuario` -> `obtenerUsuarioActual` (src/main/java/com/sistema/controladores/AuthenticationController.java)
- `GET /usuario/{username}` -> `obtenerUsuario` (src/main/java/com/sistema/controladores/UsuarioController.java)
- `GET /usuario` -> `obtenerUsuario` (src/main/java/com/sistema/controladores/UsuarioController.java)
- `GET /v1.1/public/{nombreEspacio}` -> `getUsuarioPorNombreEspacio` (src/main/java/com/sistema/controladores/UsuarioController.java)
- `POST /usuario/new` -> `guardarUsuario` (src/main/java/com/sistema/controladores/UsuarioController.java)
- `PUT /usuario` -> `editarUsuario` (src/main/java/com/sistema/controladores/UsuarioController.java)
- `DELETE /usuario` -> `eliminarUsuario` (src/main/java/com/sistema/controladores/UsuarioController.java)
- `POST /notifications/bienvenida/{email}` -> `mailBienvenida` (src/main/java/com/sistema/notificaciones/NotificationsController.java)
- `POST /notifications/wpp` -> `sendWpp` (src/main/java/com/sistema/notificaciones/NotificationsController.java)
- `GET /mpprueba` -> `probarIMPL` (src/main/java/com/sistema/modelo/pagosMP/MPController.java)
- `POST /mpwebhook/licencia/payment-state/{id}` -> `actualizarEstadoPago` (src/main/java/com/sistema/modelo/pagosMP/MPController.java)
- `POST /mpwebhook/reserva/payment-state/{id}` -> `actualizarEstadoSenia` (src/main/java/com/sistema/modelo/pagosMP/MPController.java)
- `POST /v1.1notificacion/{idUsuario}` -> `enviarNotificacion` (src/main/java/com/sistema/nuevo/controladores/ReservaController.java)

## Entidades JPA detectadas
- `AsignacionRecursoTipoTurno` (src/main/java/com/sistema/anterior/modelo/AsignacionRecursoTipoTurno.java)
- `CambioEstado` (src/main/java/com/sistema/anterior/modelo/CambioEstado.java)
- `Comentario` (src/main/java/com/sistema/anterior/modelo/Comentario.java)
- `Estado` (src/main/java/com/sistema/anterior/modelo/Estado.java)
- `Horario` (src/main/java/com/sistema/anterior/modelo/Horario.java)
- `Notificacion` (src/main/java/com/sistema/anterior/modelo/Notificacion.java)
- `Recurso` (src/main/java/com/sistema/anterior/modelo/Recurso.java)

## Señales técnicas (búsqueda en código)
- **Seguridad/JWT:**
  - `bin/pom.xml:51` — `<!-- https://mvnrepository.com/artifact/io.jsonwebtoken/jjwt -->`
  - `bin/pom.xml:54` — `<artifactId>jjwt</artifactId>`
  - `pom.xml:60` — `<!-- https://mvnrepository.com/artifact/io.jsonwebtoken/jjwt -->`
  - `pom.xml:63` — `<artifactId>jjwt</artifactId>`
  - `src/main/java/com/sistema/controladores/AuthenticationController.java:22` — `import com.sistema.configuraciones.JwtUtils;`
- **Persistencia/DB:**
  - `pom.xml:136` — `<groupId>org.hibernate.validator</groupId>`
  - `pom.xml:137` — `<artifactId>hibernate-validator</artifactId>`
  - `src/main/java/com/sistema/repositorios/LicenciaRepository.java:3` — `import org.springframework.data.jpa.repository.JpaRepository;`
  - `src/main/java/com/sistema/repositorios/LicenciaRepository.java:9` — `public interface LicenciaRepository extends JpaRepository<Licencia, Long>{`
  - `src/main/java/com/sistema/repositorios/PagoRepository.java:3` — `import org.springframework.data.jpa.repository.JpaRepository;`
- **Integraciones:**
  - `pom.xml:84` — `<groupId>com.mercadopago</groupId>`
  - `pom.xml:91` — `<groupId>com.mercadopago</groupId>`
  - `src/main/java/com/sistema/modelo/pagosMP/MPController.java:12` — `import com.mercadopago.client.payment.PaymentClient;`
  - `src/main/java/com/sistema/modelo/pagosMP/MPController.java:13` — `import com.mercadopago.resources.payment.Payment;`
  - `src/main/java/com/sistema/modelo/pagosMP/MPService.java:3` — `import com.mercadopago.resources.preference.Preference;`

## Nota de trazabilidad
Las conclusiones del TECHNICAL_PROFILE se basan en los archivos listados arriba y en la metadata de GitHub (commits, lenguajes, árbol). No se ejecutó el proyecto ni se realizaron pruebas en runtime.
