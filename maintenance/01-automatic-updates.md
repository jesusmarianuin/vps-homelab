# Actualizaciones automáticas

Lo que el servidor hace solo, sin que yo intervenga. Se configura una vez.

## Lo que ya viene de serie

- Ubuntu instala cada día las actualizaciones de seguridad.
- Tras actualizar, reinicia los servicios afectados (`needrestart`).
- BunkerWeb actualiza solo sus listas de IPs y bots maliciosos.

## Activar Ubuntu Pro

Es gratis para uso personal. Aporta:

- Actualizaciones de seguridad para los paquetes del repositorio *universe*, que sin Pro no las reciben.
- Livepatch: parchea el kernel sin reiniciar.

Conseguir el token en [ubuntu.com/pro](https://ubuntu.com/pro), con una cuenta de Ubuntu One. El token es secreto: no se guarda en este repositorio.

En el servidor VPS, con la sesión de `jesus`:

```bash
sudo pro attach EL_TOKEN
sudo pro enable livepatch
pro status
```

`pro status` debe mostrar `esm-apps`, `esm-infra` y `livepatch` como `enabled`.

## Reinicio automático de madrugada

Algunas actualizaciones necesitan reiniciar. Con esto, el servidor se reinicia solo a las 04:00 (hora UTC), y solo si alguna actualización lo ha pedido. Con Livepatch pasará pocas veces.

Está en [ansible/updates.yml](../ansible/updates.yml). En mi ordenador, desde la carpeta del repositorio:

```bash
ansible-playbook -i ansible/inventory.yml ansible/updates.yml
```

## Auditoría CIS semanal

El paso 03 aplica al servidor la lista de ajustes de seguridad del CIS (Center for Internet Security). La auditoría comprueba, sin cambiar nada, que el servidor la sigue cumpliendo. Así se detecta si una actualización o un cambio ha deshecho algo, sin esperar al mantenimiento mensual.

La hace *syver*, un programa que se instala en el VPS, con la lista de comprobaciones de [ansible-lockdown/UBUNTU26-CIS-Audit](../knowledge-base/ansible-lockdown/UBUNTU26-CIS-Audit/README.md).

Todo en mi ordenador, desde la carpeta del repositorio.

### Primera auditoría

Instala *syver* y la lista de comprobaciones en la carpeta `/opt` del VPS, y hace una primera auditoría. Usa el mismo archivo del paso 03, en modo solo auditoría:

```bash
ansible-playbook -i ansible/inventory.yml ansible/hardening.yml --tags run_audit,setup_audit -e "setup_audit=true run_audit=true audit_only=true"
```

Al terminar muestra un resumen, por ejemplo `Count: 939, Failed: 9`: las comprobaciones hechas y las que fallan.

Este comando sirve también para auditar a mano en cualquier momento.

### Programarla cada semana

Crea en el VPS un temporizador que lanza la auditoría cada domingo a las 03:00 (hora UTC). Borra solo los resultados de más de 90 días.

Está en [ansible/weekly-audit.yml](../ansible/weekly-audit.yml):

```bash
ansible-playbook -i ansible/inventory.yml ansible/weekly-audit.yml
```

Comprobar que está programada:

```bash
ssh vps-ovh systemctl list-timers cis-audit.timer
```

Debe mostrar la fecha de la próxima auditoría.

### Ver el último resultado

Los resultados se guardan en el VPS, en `/opt`. Para ver el resumen del último:

```bash
ssh vps-ovh 'sudo grep -E "summary-line.*Count:.*Failed" $(sudo ls -t /opt/audit_*.json | head -1) | cut -d\" -f4'
```

Muestra una línea como `Count: 939, Failed: 9`. Si `Failed` sube respecto a la semana anterior, algo ha cambiado: volver a aplicar el paso 03.

Para que avise por correo cuando suban los fallos, ver [03-alerts.md](03-alerts.md).
