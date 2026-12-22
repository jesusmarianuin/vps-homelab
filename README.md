# vps-homelab

Mi publicador: un VPS de OVHcloud que publica en `*.jesusmn.dev` las aplicaciones Docker de mi NAS, protegidas por un WAF. Este repositorio explica cómo se monta y cómo se mantiene, y guarda como código todo lo que se puede automatizar.

## Cómo funciona

```text
Visitante ──> Cloudflare (DNS) ──> VPS: BunkerWeb (Nginx + WAF) ──túnel WireGuard──> NAS: aplicaciones Docker
```

- **Cloudflare** solo resuelve el nombre: cualquier `*.jesusmn.dev` apunta a la IP del VPS.
- **El VPS** (`vps-1fffacb1.vps.ovh.net`, `151.80.149.118`) recibe las visitas. BunkerWeb filtra los ataques, pone el HTTPS y pasa cada subdominio a su aplicación.
- **El NAS** está detrás de CGNAT, sin IP pública. Por eso es él quien abre el túnel WireGuard hacia el VPS: el VPS es `10.8.0.1` y el NAS `10.8.0.2`.

## Montarlo desde cero

Seguir los pasos en orden. Cada uno dice dónde se hace, en mi ordenador o en el VPS, y con qué usuario. Los comandos de mi ordenador se lanzan siempre desde la carpeta del repositorio.

- [01-initial-setup.md](install/01-initial-setup.md): usuarios, clave SSH, acceso remoto y hora del servidor.
- [02-hardening.md](install/02-hardening.md): seguridad del sistema. Aquí se prepara Ansible en mi ordenador.
- [03-waf.md](install/03-waf.md): servidor web con WAF (BunkerWeb).
- [04-nas-tunnel.md](install/04-nas-tunnel.md): túnel entre el NAS y el VPS (WireGuard).
- [05-domain.md](install/05-domain.md): dominio `jesusmn.dev` y certificado HTTPS wildcard.

## Tenerlo al día

- [01-automatic-updates.md](maintenance/01-automatic-updates.md): lo que el servidor hace solo.
- [02-monthly.md](maintenance/02-monthly.md): lo que hago yo cada mes.
- [03-alerts.md](maintenance/03-alerts.md): avisos por correo.

## Qué hay en el repositorio

- `install/`: los pasos para montarlo, en orden.
- `maintenance/`: el mantenimiento.
- `ansible/`: lo automatizado. Ansible lo lanza desde mi ordenador y lo aplica en el VPS por SSH.
- `knowledge-base/`: repositorios de GitHub de referencia, como submódulos. De ellos salen los pasos y la configuración.
- `skills/`: instrucciones para el agente del NAS.
- [CHEATSHEET.md](CHEATSHEET.md): los comandos del día a día.
- [NAS-AGENT.md](NAS-AGENT.md): cómo dar acceso al VPS al agente del NAS.
- [CONTRIBUTING.md](CONTRIBUTING.md): las normas para trabajar con git.

## Seguridad

Aquí no se guardan contraseñas, claves privadas ni tokens, aunque el repositorio sea privado. Los que hacen falta se escriben al lanzar cada paso y van directos al VPS.
