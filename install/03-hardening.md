# Seguridad inicial (hardening)

El hardening no se hace a mano en el servidor. Se hace con Ansible, una herramienta que se instala solo en mi ordenador.

Funciona así:

1. En mi ordenador, dentro de este repositorio, están los archivos que describen cómo debe quedar el servidor.
2. Lanzo un comando en mi ordenador.
3. Ansible entra en el VPS por SSH, como haría yo, y aplica los cambios.

Los archivos no se copian ni se sincronizan con el VPS: se quedan en mi ordenador y en el repositorio. Al VPS solo llegan los cambios. A esto se le llama infraestructura como código (IaC).

Se usa [ansible-lockdown/UBUNTU26-CIS](../knowledge-base/ansible-lockdown/UBUNTU26-CIS/README.md), que aplica el estándar [CIS Ubuntu Linux 26.04 LTS Benchmark v1.0.0](https://www.cisecurity.org/benchmark/ubuntu_linux). Se aplica el nivel 1 para servidores, el habitual.

Está en `knowledge-base/` como submódulo de git, junto a [konstruktoid/ansible-role-hardening](../knowledge-base/konstruktoid/ansible-role-hardening/README.md), que queda como referencia.

Todos los comandos van en mi ordenador, desde la carpeta del repositorio.

## Qué cambia en el servidor

Lo más importante de lo que hace, y cómo se ha ajustado:

- Quita el `sudo` sin contraseña a todos los usuarios. Se excluye `claude`, para que el agente y Ansible sigan pudiendo administrar.
- El cortafuegos solo deja entrar por SSH y limita las conexiones de salida. Los puertos web (80 y 443) se abrirán al instalar Nginx.
- Solo pueden entrar por SSH `jesus` y `claude`.
- Las contraseñas caducan a los 365 días. Afecta a `jesus`: habrá que cambiarla una vez al año.
- Endurece SSH, el kernel, los permisos y los registros, e instala AIDE, que vigila cambios en archivos. Se deja como viene.
- El nivel 2 del CIS se desactiva: es para entornos muy restrictivos.

> ⚠️ TODOS los pasos son el ordenador no en el VPS.

## Instalar Ansible

Necesita `ansible-core` 2.16.1 o superior:

```bash
sudo apt install ansible-core
ansible --version
```

## Descargar los repositorios de knowledge-base

Solo hace falta si la carpeta `knowledge-base/` está vacía, por ejemplo tras clonar este repositorio en otro ordenador:

```bash
git submodule update --init
```

## Instalar las dependencias del repositorio

El repositorio de hardening usa unas extensiones de Ansible que no vienen de serie, como la que maneja el cortafuegos. Este comando descarga las tres que necesita: `community.general`, `community.crypto` y `ansible.posix`.

Las guarda en mi carpeta personal, en `~/.ansible/collections/`. No crea nada en este repositorio ni toca el VPS.

En mi ordenador, desde la carpeta del repositorio:

```bash
ansible-galaxy collection install -r knowledge-base/ansible-lockdown/UBUNTU26-CIS/collections/requirements.yml
```

## Configuración de Ansible

Está en la carpeta [ansible/](../ansible/) de este repositorio:

- [inventory.yml](../ansible/inventory.yml): a qué servidor se conecta y con qué usuario.
- [host_vars/vps.yml](../ansible/host_vars/vps.yml): los ajustes explicados en "Qué cambia en el servidor".
- [hardening.yml](../ansible/hardening.yml): qué se aplica, el hardening de `knowledge-base/`.

Referencia: se ha hecho a partir del [README](../knowledge-base/ansible-lockdown/UBUNTU26-CIS/README.md) del repositorio descargado, y los ajustes salen de su lista de opciones, en [defaults/main/main.yml](../knowledge-base/ansible-lockdown/UBUNTU26-CIS/defaults/main/main.yml).

## Hacer una copia antes de aplicar

El repositorio avisa de que algunos cambios pueden tener efectos no deseados. Antes de aplicarlo, hacer un snapshot del VPS desde el panel de OVHcloud.

## Probar la conexión

```bash
ansible -i ansible/inventory.yml vps -m ping
```

Debe responder `"ping": "pong"`.

## Aplicar el hardening

Dejar abierta una sesión SSH con `jesus` en otra terminal, por si algo falla.

```bash
ansible-playbook -i ansible/inventory.yml ansible/hardening.yml --tags level1-server
```

Tarda varios minutos. Al terminar muestra un resumen: `failed=0` significa que no hubo errores.

## Reiniciar y comprobar

Algunos cambios necesitan reiniciar:

```bash
ssh vps-ovh sudo reboot
```

Pasado un minuto, comprobar que los dos usuarios entran:

```bash
ssh vps-ovh hostname
ssh -i ~/.ssh/id_ed25519_project claude@151.80.149.118 sudo whoami
```

El primero debe mostrar `vps-1fffacb1`. El segundo, `root`.

Si no se puede entrar, usar el KVM de OVHcloud o restaurar el snapshot.
