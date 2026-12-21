# Servidor web con WAF (BunkerWeb)

El servidor web es [BunkerWeb](https://www.bunkerweb.io/): un Nginx que trae integrado el WAF y otras protecciones. Con un solo producto se tiene:

- El WAF: ModSecurity con las reglas OWASP, que bloquea ataques dentro de las peticiones web.
- El bloqueo de las IP que se portan mal.
- La protección contra bots.
- Los certificados HTTPS gratis, de Let's Encrypt.
- Las cabeceras de seguridad.

Como en el paso anterior, se instala desde mi ordenador con Ansible, que entra en el VPS por SSH y aplica los cambios.

Hay que haber hecho antes el paso 03: este paso usa Ansible y la configuración de `ansible/`.

> Todos los pasos son en mi ordenador, no en el VPS.

## Qué hace

- Añade el repositorio oficial de Nginx y el de BunkerWeb.
- Instala Nginx 1.30.9 y BunkerWeb 1.6.20, la versión exacta de Nginx que exige BunkerWeb.
- Bloquea sus versiones para que las actualizaciones automáticas no los rompan. Para actualizarlos hay que cambiar las versiones en el archivo y volver a lanzarlo.
- Escribe la configuración de BunkerWeb y lo arranca.
- Abre los puertos web (80 y 443) en el cortafuegos.

De momento no publica ninguna web: se añaden cuando haya dominios. Tampoco instala el panel web de BunkerWeb: la configuración va como código en este repositorio.

## Configuración

Está en [ansible/bunkerweb.yml](../ansible/bunkerweb.yml). La configuración de BunkerWeb está al principio del archivo, en `bunkerweb_settings`.

Referencia: es una adaptación del ejemplo de Ansible de la documentación de BunkerWeb, en [docs/integrations.md](../knowledge-base/bunkerity/bunkerweb/docs/integrations.md), apartado "Configuration management".

## Hacer una copia antes de aplicar

Hacer un snapshot del VPS desde el panel de OVHcloud.

## Instalar BunkerWeb

Abrir una terminal en mi ordenador y entrar en la carpeta del repositorio:

```bash
cd ~/projects/jesusmarianuin/vps-homelab
```

Lanzar la instalación:

```bash
ansible-playbook -i ansible/inventory.yml ansible/bunkerweb.yml
```

Tarda unos minutos. Al terminar muestra un resumen: `failed=0` significa que no hubo errores.

## Comprobar que funciona

Que los servicios están en marcha:

```bash
ssh vps-ovh systemctl is-active bunkerweb bunkerweb-scheduler
```

Debe responder `active` dos veces.

Que responde en la web:

```bash
curl -I http://151.80.149.118
```

Debe responder con una cabecera `HTTP/1.1`. Como todavía no hay ninguna web, es normal que sea un error, por ejemplo `403` o `404`: lo importante es que responda.
