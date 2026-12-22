# Servidor web con WAF (BunkerWeb)

El servidor web es [BunkerWeb](https://www.bunkerweb.io/): un Nginx que trae integrado el WAF y otras protecciones. Con un solo producto se tiene:

- El WAF: ModSecurity con las reglas OWASP, que bloquea ataques dentro de las peticiones web.
- El bloqueo de las IP que se portan mal.
- La protección contra bots.
- Los certificados HTTPS gratis, de Let's Encrypt.
- Las cabeceras de seguridad.

Como en el paso anterior, se instala desde mi ordenador con Ansible, que entra en el VPS por SSH y aplica los cambios.

Hay que realizar antes el paso 02: este paso usa Ansible y la configuración de `ansible/`.

> Todos los pasos son en mi ordenador, no en el VPS.

## Qué hace Ansible en el VPS

Lo que pone en [ansible/bunkerweb.yml](../ansible/bunkerweb.yml):

- Añade al VPS dos repositorios apt: el oficial de Nginx y el de BunkerWeb.
- Instala con apt Nginx 1.30.9 y BunkerWeb 1.6.20, que se descargan de esos dos repositorios. BunkerWeb exige exactamente esa versión de Nginx.
  - En [ansible/bunkerweb.yml](../ansible/bunkerweb.yml) las versiones de Nginx y BunkerWeb están fijadas, y Ansible las deja retenidas en apt. Así ni `apt upgrade` ni las actualizaciones automáticas las cambian. Si Nginx se actualizara solo, dejaría de ser la versión que exige BunkerWeb y lo rompería.
  - Cuando sale una versión nueva de BunkerWeb, conviene pasar a ella, porque trae arreglos de seguridad y protecciones nuevas. Cómo saber si ha salido y cómo actualizar está en el [mantenimiento mensual](../maintenance/02-monthly.md#revisar-si-hay-una-versión-nueva-de-bunkerweb).
- Escribe la configuración de BunkerWeb en `/etc/bunkerweb/variables.env` y arranca BunkerWeb. Lo deja activado para que arranque solo al encender el VPS.
- Abre los puertos web (80 y 443) en el cortafuegos.

De momento no publica ninguna web: se añaden cuando haya dominios. Tampoco instala el panel web de BunkerWeb: la configuración va como código en este repositorio.

## Configuración

Está en [ansible/bunkerweb.yml](../ansible/bunkerweb.yml). La configuración de BunkerWeb está al principio del archivo, en `bunkerweb_settings`.

Referencia: es una adaptación del ejemplo de Ansible de la documentación de BunkerWeb, en [docs/integrations.md](../knowledge-base/bunkerity/bunkerweb/docs/integrations.md), apartado "Configuration management".

## Hacer una copia antes de aplicar

Hacer un snapshot del VPS desde el panel de OVHcloud.

## Instalar BunkerWeb

En mi ordenador, desde la carpeta del repositorio, lanzar la instalación:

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
