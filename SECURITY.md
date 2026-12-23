# 🔒 Política de seguridad / Security Policy

---

# 🇪🇸 Español

## Versiones

| Versión | Estado |
|---|---|
| `main` | Recibe correcciones, según disponibilidad |
| Versiones anteriores | Sin soporte |

**Chatbot** es parte de un proyecto académico terminado. No hay un tiempo de respuesta garantizado.

## Reportar una vulnerabilidad

**No abras un issue público.** Usa el [reporte privado de GitHub](https://github.com/Dabji/Nexus-Battle-Chatbot/security/advisories/new) e incluye:

- Qué parte está afectada y en qué commit.
- Los pasos para reproducirlo.
- El impacto que tendría.

No adjuntes contraseñas, tokens ni datos de otras personas.

## Particularidades de este repositorio

- Recibe texto libre de visitantes sin sesión. Toda entrada se trata como texto: nunca se interpreta como código, plantilla ni consulta.
- **No persiste contraseñas ni datos de pago**: se redactan antes de guardar una conversación (§7.4.8 del documento oficial).
- No tiene privilegios propios sobre otros servicios: lee los datos del jugador con el testimonio del propio usuario, así que no puede ver datos de otro.
- Límite de tasa por IP o sujeto para prevenir abuso.
- El usuario puede borrar su historial.

## Identidad y secretos

- En desarrollo el servicio puede arrancar sin autenticación (`AUTH_MODE=disabled`) para que sea fácil probarlo. **En producción se niega a arrancar así**: exige verificar cada token contra Amazon Cognito.
- La configuración sensible llega por variables de entorno. `.env` está ignorado por Git y los archivos de ejemplo no contienen valores reales.
- Ninguna evidencia, registro o captura debe incluir contraseñas ni tokens.

---
---

# 🇺🇸 English

Only `main` receives fixes, on a best-effort basis: this is a finished academic project.

**Please do not open a public issue for a vulnerability.** Use GitHub's [private report](https://github.com/Dabji/Nexus-Battle-Chatbot/security/advisories/new) with the affected component and commit, the steps to reproduce it and its impact. Do not attach passwords, tokens or other people's data.
