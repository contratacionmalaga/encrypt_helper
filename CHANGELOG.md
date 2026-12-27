# Changelog

## 7.2.2 - 2026-12-27

- Se adopta `jarios-parent:3.1.0` con Google Java Format 2.0.0. Se mantienen la API y el formato `EH2(...)`.
- Se actualizan las acciones de preparación de Java y de carga de artefactos. [Notas de 7.2.2](docs/releases/7.2.2.md).

## 7.2.1 - 2026-12-21

- El proyecto hereda las versiones de Logback, Checkstyle y Versions Maven Plugin de jarios-parent:3.0.1. Se mantienen la API y el formato de los datos. [Notas de 7.2.1](docs/releases/7.2.1.md).

## 7.2.0 - 2026-12-21

- Migración a `jarios-parent:3.0.0` y Maven 3.10.3 mediante el wrapper. La compilación requiere Maven 3.10.0 o posterior y Java 21.
- Actualización de Logback para pruebas y de las herramientas de construcción y calidad.
- Se mantienen la API, el formato `EH2(...)` y la compatibilidad de lectura. [Notas de 7.2.0](docs/releases/7.2.0.md).

## 7.1.0 - 2026-09-26

### Construcción y calidad

- Actualizado el parent a `jarios-parent:1.0.15`, manteniendo centralizadas las versiones de dependencias y plugins.
- Compiler 3.16.0, Surefire 3.6.0, Versions 2.22.0, SpotBugs 4.10.4.1 y Spotless 3.10.3.
- Checkstyle 14.1.0 y Google Java Format 1.36.1.

### CI/CD y documentación

- Actualizado `actions/setup-java` a `v6.0.1` en los cuatro workflows.
- Renovado el README con integración Maven, API, formato criptográfico, compatibilidad, inventario y operación.

### Compatibilidad

- Se mantiene la API, el formato `EH2(...)` y la lectura del formato legado.
- Java 21 y Maven 3.9.16 continúan siendo los requisitos de referencia.

## 7.0.1 - Release definitiva GitHub 2026-08-12

### CI/CD

- Migradas las acciones oficiales de GitHub a majors compatibles con Node 24: `actions/checkout@v7` y `actions/setup-java@v5`.
- Eliminados avisos no bloqueantes de runtime Node 20 y deprecacion de `setup-java@v4`.
- Podadas ramas de trabajo ya mergeadas para dejar `main` como unica rama activa del repositorio.

### Documentacion

- Auditoria viva actualizada con el hito `AV-13`.
- Corregida la tabla de evidencias de la auditoria viva.

### Compatibilidad

- Sin cambios de API ni de formato respecto a `7.0.0`.
## 7.0.0 - Aplicacion de auditoria viva 2026-08-12

### Seguridad

- Sustituido el cifrado nuevo basado en Jasypt `BasicTextEncryptor` por un formato versionado `EH2(...)` con AES-GCM y PBKDF2-HMAC-SHA256.
- Anadida autenticacion criptografica: una clave incorrecta o un texto manipulado falla de forma controlada.
- Mantenida compatibilidad de lectura para textos cifrados antiguos sin prefijo `EH2(` mediante descifrado legado Jasypt.
- Eliminado `getEncryptKey()` de la API publica para no exponer claves en claro.
- Anadido `hasEncryptKeyConfigured()` como alternativa segura.
- Separada la validacion de claves y payloads: los textos vacios o blancos pueden cifrarse; las claves blancas siguen rechazandose.

### Calidad

- Retirado Lombok del codigo principal y de la demo de test.
- Actualizadas dependencias de test y plugins Maven estables.
- Checkstyle pasa a ser bloqueante con `failOnViolation=true`.
- Simplificado CI para ejecutar un unico build con el perfil `quality`.

### Plataforma

- Subida la version del proyecto a `7.0.0` por cambios incompatibles de API y formato.
- Actualizado Maven Wrapper a Maven 3.9.16.
- Documentada la recomendacion de usar el ultimo parche de Java 21 LTS.

### Compatibilidad

- Cambio incompatible: desaparece `EncryptorService#getEncryptKey()`.
- Cambio de formato: los cifrados nuevos se generan como `EH2(...)`.
- Compatibilidad mantenida: `decrypt` sigue aceptando textos legados de Jasypt sin prefijo.

## 6.0.0 - Actuacion de auditoria 2026-05-09

### Seguridad

- Eliminada la clave de cifrado hardcodeada de `src/main`.
- `EncryptorServiceImpl` ya no configura una clave por defecto implicita.
- Los metodos `encryptDefaultKey` y `decryptDefaultKey` fallan de forma controlada si no hay clave configurada.
- Retirado logging de valores sensibles en validaciones y demo.
- Eliminadas utilidades de finalizacion con `System.exit` del artefacto principal.

### Calidad

- Anadidos tests unitarios para cifrado, descifrado, validaciones y operaciones con clave configurada.
- Configurado Surefire para ejecutar JUnit 5.
- Activado perfil `quality` con SpotBugs y Checkstyle.
- `logback-classic` pasa a scope `test` para no imponer implementacion de logging a consumidores.

### CI/CD

- Anadido workflow de CI para build, tests y perfil de calidad.
- Endurecido workflow de release para compilar y testear antes de crear la release.
- Automatizada la publicacion del paquete Maven en GitHub Packages al publicar tags o releases.
- Generados artefactos principal, sources y javadoc para asociarlos a cada release.

### Documentacion

- README actualizado con API real, Java 21, coordenadas Maven actuales y recomendaciones de seguridad.
- Anadida decision criptografica para documentar el mantenimiento temporal de Jasypt `BasicTextEncryptor`.

### Compatibilidad

- Cambio potencialmente incompatible: desaparece la clave por defecto hardcodeada. Las aplicaciones consumidoras deben proporcionar la clave explicitamente.
