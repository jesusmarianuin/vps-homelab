# Mantenimiento mensual

Lo que hago yo a mano, una vez al mes. Los Controles CIS piden parchear el sistema como mínimo cada mes.

Se hace a mano, y no automático, para estar delante si una actualización rompe algo.

## Agendarlo

Es buena práctica tener en el calendario un evento periódico para cada tarea manual, como si fuera una reunión, con los pasos dentro. Así no depende de acordarse.

Este, el primer sábado de cada mes, por ejemplo.

## Pasos

### Hacer un snapshot

Desde el panel de OVHcloud. Va antes de actualizar, para poder volver atrás si la actualización rompe algo.

### Actualizar todo el sistema

Hace lo mismo que `sudo apt update` y `sudo apt full-upgrade` en el VPS, así que no hay que lanzarlos a mano. Después reinicia si hace falta. Nginx y BunkerWeb no se actualizan: sus versiones están bloqueadas.

En mi ordenador, desde la carpeta del repositorio:

```bash
ansible-playbook -i ansible/inventory.yml ansible/monthly-upgrade.yml
```

Está en [ansible/monthly-upgrade.yml](../ansible/monthly-upgrade.yml).

### Volver a aplicar el hardening

Las actualizaciones a veces cambian configuraciones. Relanzar el paso 02 las devuelve a como deben estar. Tarda menos que la primera vez.

```bash
ansible-playbook -i ansible/inventory.yml ansible/hardening.yml --tags level1-server
```

Relanzarlo también cada vez que se instale algo nuevo.

### Revisar si hay una versión nueva de BunkerWeb

Mirar las [versiones de BunkerWeb](https://github.com/bunkerity/bunkerweb/releases). Para no tener que mirarlo, seguir el repositorio en GitHub solo para versiones nuevas: *Watch → Custom → Releases*. Llega un correo con cada una.

Si hay una versión nueva:

- Mirar qué versión de Nginx exige. Lo dice la [guía de instalación en Linux](https://docs.bunkerweb.io/latest/integrations/#linux), en la frase "install NGINX X before installing BunkerWeb".
- En [ansible/bunkerweb.yml](../ansible/bunkerweb.yml), poner esa versión en `nginx_version` y la nueva de BunkerWeb en `bunkerweb_version`.
- Lanzar este comando en mi ordenador, desde la carpeta del repositorio. No hay que desbloquear nada antes: el playbook cambia las versiones y las vuelve a retener.

```bash
ansible-playbook -i ansible/inventory.yml ansible/bunkerweb.yml
```

### Comprobar que todo funciona

```bash
ssh vps-ovh systemctl is-active bunkerweb bunkerweb-scheduler
```

Debe responder `active` dos veces.
