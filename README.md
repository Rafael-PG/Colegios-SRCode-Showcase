# Colegios SRCode — Sistema de Gestión Escolar Multi-Colegio

Showcase público del proyecto **Colegios SRCode**. El código de producción y los entornos se mantienen privados; este repositorio resume el producto, su arquitectura y su estado para fines de portafolio.

## Resumen

Sistema de gestión para **múltiples colegios**: administración comercial de clientes, operación escolar, seguimiento académico, matrícula, asistencia y cobranza.

Incluye roles por perfil, planes personalizados por funciones contratadas y una arquitectura en transición desde una base de datos heredada hacia **una base de datos de plataforma y una base de datos independiente por colegio**. La transición de datos es explícita, no automática.

## Stack

| Capa | Tecnología |
| --- | --- |
| Frontend | Next.js 16, React 19, TypeScript, Tailwind CSS 4, FullCalendar |
| Backend | Laravel 13, PHP 8.3+ |
| Persistencia | MySQL |
| Procesos | Colas y programador de Laravel, respaldos cifrados |
| Conectividad de desarrollo | Red privada (Tailscale) |

## Arquitectura

- **Laravel es la fuente de las reglas de negocio**: controladores, `Actions` transaccionales y `Support` para permisos, alcance por colegio y funciones contratadas.
- **El navegador se comunica con Laravel a través del servidor Next**; nunca se conecta directamente a MySQL.
- **Sesiones HttpOnly + CSRF**, con autorización verificada en backend (permisos por rol, alcance por colegio y catálogo granular de funciones).
- **Transición de persistencia**: convivencia controlada con la BD heredada y migración explícita hacia una BD de plataforma más una BD por colegio.

![Arquitectura Colegios SRCode](assets/arquitectura.svg)

```mermaid
flowchart LR
  U[Navegador] -->|/auth y /api| N[Next.js 16]
  N --> L[Laravel 13<br/>Actions + Support]
  L --> M[(MySQL)]
  L --> Q[Colas y programador]
  Q --> B[Respaldos cifrados]
```

## Módulos principales

- **Plataforma**: colegios, planes, contratos, usuarios, operación y soporte.
- **Preparación**: año escolar, aulas, equipo y tarifas.
- **Alumnos y matrícula**: directorio, ficha unificada, inscripción guiada y acuerdos de cobro.
- **Admisión**: convocatorias, postulación, documentos y seguimiento.
- **Docencia y evaluación**: asignaciones, horarios, notas ponderadas, competencias y publicación.
- **Asistencia**: jornadas de alumnos y control laboral docente.
- **Cobranza**: cuotas, pagos, conciliación, devoluciones y compromisos.
- **Portales**: consulta para alumnos y apoderados.

## Roles

Administrador, Director, Secretaría, Tesorería, Docente, Alumno, Apoderado y Consulta. Los permisos se combinan cuando una cuenta tiene varios roles y se complementan con las funciones habilitadas por contrato.

## Estado

Sistema en desarrollo activo. Cobros manuales, acuerdos, seguimiento y documentos internos implementados. Las integraciones externas (consulta de DNI, pagos y comprobantes electrónicos) requieren credenciales y configuración; sin ellas no se simulan cobros ni documentos.

## Seguridad

Este repositorio no contiene credenciales, direcciones privadas, volcados de base de datos ni datos de instituciones, alumnos o familias.

---

Portafolio: [rafael-portafolio.vercel.app](https://rafael-portafolio.vercel.app)
