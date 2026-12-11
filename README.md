# Reconocimiento de superficie digital pública (caso anonimizado)

Informe técnico preliminar sobre la superficie digital observable de un sitio institucional, hecho **solo con fuentes públicas y sin pruebas intrusivas**.

> **Aviso:** la organización, los dominios, las direcciones IP, las cuentas de correo, las versiones y las fechas fueron reemplazados u omitidos. Los valores como `example.com` o `192.0.2.10` son ficticios.

## Contenido

- [`informe-anonimizado.md`](informe-anonimizado.md): resumen, 22 observaciones, detalle técnico y plan de acción.

## Metodología

| Área | Técnica |
|---|---|
| Web y transporte | Navegación ordinaria, `curl -I`, Chrome DevTools |
| Correo | SPF, DKIM, DMARC, MX, MTA-STS, TLS-RPT |
| DNS y PKI | DNSSEC, CAA, servidores de nombre |
| Validación | Herramientas públicas (MXToolbox, dmarcian) |
| OSINT | Fuentes abiertas, sin publicar datos personales |

### Comandos de ejemplo

```bash
curl -I http://www.example.com/
curl -I https://www.example.com/
dig +short TXT example.com
dig +short TXT _dmarc.example.com
dig +short CNAME selector1._domainkey.example.com
dig +short TXT _mta-sts.example.com
dig +short TXT _smtp._tls.example.com
dig +short DS example.com
dig +short CAA example.com
```

## Criterios de priorización

Las prioridades (baja-media, baja, informativa, positiva, contextual) son orientativas. **No equivalen a CVSS** ni confirman vulnerabilidades explotables.

## Límites

No se hicieron escaneos de puertos, pruebas de inyección, fuzzing, fuerza bruta, explotación ni intentos de acceso. Una evaluación activa requiere autorización escrita y un alcance aprobado.

## Referencias

- [RFC 8301](https://www.rfc-editor.org/rfc/rfc8301): algoritmos DKIM
- [RFC 8460](https://www.rfc-editor.org/rfc/rfc8460): SMTP TLS Reporting
- [RFC 8461](https://www.rfc-editor.org/rfc/rfc8461): MTA-STS
- [RFC 8659](https://www.rfc-editor.org/rfc/rfc8659): registros CAA
