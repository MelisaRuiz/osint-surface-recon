# Informe técnico preliminar: reconocimiento de superficie digital pública

**Organización:** Confidencial · **Dominio ficticio:** example.com · **Modalidad:** no intrusiva, fuentes públicas

> Versión anonimizada. Los nombres, dominios, direcciones, versiones, fechas y cifras identificables fueron reemplazados, generalizados u omitidos.

## Resumen ejecutivo

Revisión preliminar mediante navegación ordinaria, consultas HTTP de bajo impacto, consultas DNS y fuentes abiertas. Se documentan **22 observaciones**, que no equivalen a 22 vulnerabilidades. Lo prioritario es la falta de redirección a HTTPS en el host `www` y la ausencia de ciertas cabeceras de seguridad.

Este documento no confirma vulnerabilidades explotables ni constituye una auditoría integral.

| Prioridad orientativa | Cantidad | Observaciones |
|---|---|---|
| Baja-media | 2 | 003, 007 |
| Baja | 5 | 009, 016, 017, 018, 020 |
| Informativa | 9 | 002, 004, 005, 006, 013, 014, 019, 021, 022 |
| Informativa positiva | 5 | 001, 008, 010, 011, 012 |
| Contextual | 1 | 015 |

## Alcance y límites

Sin escaneo de puertos, inyección, fuzzing, fuerza bruta, explotación ni intentos de acceso. Los resultados reflejan lo observable en el momento de la consulta; no se auditaron configuraciones internas.

## Registro de observaciones

*Confirmado*: respaldado por una respuesta, registro o herramienta. *Observado*: requiere validación adicional.

| ID | Observación | Categoría | Estado |
|---|---|---|---|
| OBS-001 | HTTPS con TLS 1.3 y certificado vigente | Transporte | Confirmado |
| OBS-002 | Adaptación correcta al móvil revisado | Usabilidad | Observado |
| OBS-003 | `www` responde por HTTP sin redirigir a HTTPS | Transporte | Confirmado |
| OBS-004 | Perfiles y cargos visibles en fuentes abiertas | OSINT | Observado |
| OBS-005 | `start_url` del manifiesto PWA no válido | PWA | Observado |
| OBS-006 | Manifiesto sin capturas de instalación | PWA | Observado |
| OBS-007 | Cabeceras de seguridad no observadas | Seguridad web | Confirmado |
| OBS-008 | Sin cookies en la sesión pública | Privacidad | Observado |
| OBS-009 | Enlaces internos con `http://` | Consistencia web | Observado |
| OBS-010 | Formulario de contacto basado en `mailto:` | Funcional | Confirmado |
| OBS-011 | SPF válido con `-all` | Correo | Validado |
| OBS-012 | DMARC con `p=quarantine` y reportes configurados | Correo | Validado |
| OBS-013 | Varios TXT de verificación de proveedor | DNS | Confirmado |
| OBS-014 | TXT tipo DMARC en el dominio raíz | DNS | Confirmado |
| OBS-015 | DNS delegado en parte a un tercero | Infraestructura | Observado |
| OBS-016 | Cabecera `Server` expone la versión | Divulgación | Confirmado |
| OBS-017 | Host canónico distinto del operativo | Consistencia web | Confirmado |
| OBS-018 | Un selector DKIM con clave RSA de 1024 bits | Correo | Confirmado |
| OBS-019 | Segundo selector DKIM sin clave publicada | Correo | Confirmado |
| OBS-020 | Sin MTA-STS ni TLS-RPT | Correo | Confirmado |
| OBS-021 | Sin registro DS (DNSSEC) | DNS | Confirmado |
| OBS-022 | Sin registro CAA | PKI | Confirmado |

## Detalle técnico: web

### OBS-003 · HTTP sin redirección a HTTPS (baja-media)
- **Evidencia:** `http://www.example.com/` responde `200 OK`; el dominio raíz sí redirige con `301`.
- **Lectura:** en una red no confiable, el tráfico puede observarse o modificarse. No demuestra envío de datos sensibles por HTTP.
- **Recomendación:** redirección 301 o 308 a HTTPS y, una vez validada, evaluar HSTS.

### OBS-007 · Cabeceras de seguridad (baja-media)
- **Evidencia:** no se observaron HSTS, CSP, `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy` ni `Permissions-Policy`.
- **Lectura:** reduce capas de protección del navegador; por sí sola no prueba explotación.
- **Recomendación:** evaluar HSTS y una CSP en modo Report-Only; luego las demás, probando compatibilidad.

### OBS-009 · Enlaces con HTTP (baja)
Normalizar a HTTPS los enlaces internos, sitemap y metadatos. No se hizo un inventario completo.

### OBS-016 · Versión del servidor (baja)
La exposición no demuestra que el servidor sea vulnerable. Ocultar la versión (`server_tokens off`) y mantener la gestión de parches.

### OBS-017 · Dominio canónico (baja)
Canonical, `og:url` y sitemap apuntan al dominio raíz, pero el contenido se sirve en `www`. Definir un único host, redirigir y alinear los metadatos.

### OBS-005 y 006 · PWA
Verificar `start_url` e `id` contra las rutas reales del manifiesto. Las capturas de instalación son una mejora opcional.

## Detalle técnico: correo y DNS

Registros ilustrativos:

```
example.com         TXT  "v=spf1 mx ip4:192.0.2.10 include:spf.mail-provider.example -all"
_dmarc.example.com  TXT  "v=DMARC1; p=quarantine; sp=quarantine; pct=100; rua=mailto:dmarc@example.com; ruf=mailto:dmarc@example.com"
```

| ID | Lectura | Recomendación |
|---|---|---|
| 011 | No se verificó que estén todos los emisores legítimos | Validar los emisores |
| 012 | No se verificó el procesamiento de reportes | Revisarlos y evaluar `p=reject` gradualmente |
| 013 | No se determinó si siguen en uso | Comprobar antes de eliminar |
| 014 | No sustituye al registro `_dmarc` | Retirar solo si no cumple otra función |
| 018 | Cumple el mínimo de RFC 8301, no la recomendación | Planificar la rotación a 2048 bits |
| 019 | No demuestra una rotación incompleta | Verificar el estado en la plataforma de correo |
| 020 | No implica que SMTP viaje sin cifrado | Evaluar MTA-STS y TLS-RPT |
| 021 | Falta la cadena DNSSEC | Evaluarla con el proveedor DNS |
| 022 | Sin restricción explícita de CA | Inventariar la emisión y publicar CAA |

## Información pública (OBS-004)

Fuentes abiertas muestran perfiles y cargos que podrían facilitar phishing dirigido. No demuestra una filtración. Se recomienda formación anti-phishing, verificación de solicitudes y MFA. No se reproducen datos personales.

## Plan de acción

| Etapa | Acciones | Observaciones |
|---|---|---|
| 1. Inicial | Redirección, cabeceras, enlaces, host canónico, versión | 003, 007, 009, 016, 017 |
| 2. Correo | SPF, DMARC, DKIM, depuración de TXT | 011–014, 018, 019 |
| 3. Mediano plazo | MTA-STS, TLS-RPT, DNSSEC, CAA | 020–022 |
| 4. Aplicación y personas | PWA, exposición pública, anti-phishing y MFA | 004–006 |

## Referencias

RFC [8301](https://www.rfc-editor.org/rfc/rfc8301), [8460](https://www.rfc-editor.org/rfc/rfc8460), [8461](https://www.rfc-editor.org/rfc/rfc8461) y [8659](https://www.rfc-editor.org/rfc/rfc8659).
