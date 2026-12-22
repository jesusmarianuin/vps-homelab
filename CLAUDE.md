# vps-homelab

Repositorio de instrucciones para montar y administrar mi VPS de OVHcloud (`vps-1fffacb1`). Es mi publicador: Nginx con dominios y subdominios, WAF y hardening. Publica las aplicaciones Docker de mi NAS, que llegan por un túnel WireGuard: el VPS es `10.8.0.1` y el NAS `10.8.0.2` (ver `install/04-nas-tunnel.md`).

## Forma de trabajar

1. Para cada pieza se elige uno o dos repositorios de GitHub de referencia, los más relevantes y mantenidos.
2. Se añaden como submódulos de git en `knowledge-base/<mantenedor>/<repositorio>`. Si el repositorio es muy grande, con `--depth 1` y `shallow = true`.
3. Se leen, y a partir de ellos se escriben los pasos para este VPS en `install/`, un archivo por paso, numerado en orden: `01-initial-setup.md`, `02-hardening.md`...
4. Lo que se pueda automatizar va como código en el repositorio (por ejemplo, Ansible en `ansible/`) y se lanza desde mi ordenador. Lo que haya que hacer en el VPS se hace por SSH.

Lo que ya está en el repositorio no se explica paso a paso en los documentos: se enlaza y se dice para qué sirve. Como mucho, una línea de referencia a dónde sale en `knowledge-base/`.

## Documentos

- Texto en español. Nombres de archivos y carpetas en inglés.
- Instrucciones paso a paso, con explicaciones naturales y cortas.
- Cada paso dice dónde se hace: en mi ordenador o en el VPS, y con qué usuario.
- Los comandos de mi ordenador se lanzan desde la carpeta del repositorio. Rutas siempre relativas a él, nunca fijas.
- Sin tablas: listas.
- Sin números en los títulos.
- Para crear o editar un archivo en el VPS: abrirlo con `nano`, escribir el contenido, guardar y salir.
- No se guardan contraseñas, claves privadas ni tokens.

## Acceso

- Mi usuario: `jesus`. Para Claude y Ansible: `claude`, con `sudo` sin contraseña.
- Clave SSH de mi ordenador: `~/.ssh/id_ed25519_project`. Nombre corto: `ssh vps-ovh`.
- No conectarse al VPS ni cambiar nada en él sin que lo pida.
