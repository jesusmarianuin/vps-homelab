# vps-homelab

Documentación de mi VPS en OVHcloud: qué tiene, cómo se instala y cómo se administra.

- [install/](install/): instalación paso a paso, un archivo por paso, en orden.
  - [01-initial-setup.md](install/01-initial-setup.md): configuración inicial y acceso remoto.
  - [02-time.md](install/02-time.md): hora del servidor.
  - [03-hardening.md](install/03-hardening.md): seguridad inicial.
  - [04-waf.md](install/04-waf.md): servidor web con WAF (BunkerWeb).
- [maintenance/](maintenance/): mantenimiento.
  - [01-automatic-updates.md](maintenance/01-automatic-updates.md): lo que el servidor hace solo.
  - [02-monthly.md](maintenance/02-monthly.md): lo que hago yo cada mes.
  - [03-alerts.md](maintenance/03-alerts.md): avisos por correo.
- [CHEATSHEET.md](CHEATSHEET.md): comandos del día a día.
- [NAS-AGENT.md](NAS-AGENT.md): acceso al VPS para el agente del NAS.

## El servidor

| Dato | Valor |
| --- | --- |
| Nombre | `vps-1fffacb1.vps.ovh.net` |
| Oferta | VPS-1 2027 |
| Recursos | 2 vCPU, 4 GB de RAM, 40 GB de disco |
| Región | Estrasburgo (`os-sbg6`) |
| Sistema | Ubuntu 26.04 |
| IPv4 | `151.80.149.118` |
| IPv6 | `2001:41d0:404:200::b07b` |
| Usuario | `jesus` |
| Alta | 21/12/2026 |
| Vencimiento | 21/12/2027 (renovación automática) |
| Copia automática | Activada, programada a las 00:07, rotación 1 |

Datos consultados en OVHcloud el 21/12/2026.

## Cómo se administra

| Vía | Para qué sirve |
| --- | --- |
| MCP de OVHcloud | Ver el VPS desde fuera, como en el panel web: estado, IP, copias, vencimiento |
| SSH | Entrar en el servidor: instalar programas, configurarlo y revisarlo |
| KVM (panel de OVHcloud) | Emergencias, si SSH no funciona |

## Seguridad del repositorio

Aquí no se guardan contraseñas, claves privadas ni tokens, aunque el repositorio sea privado.
