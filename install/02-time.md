# Hora del servidor

El servidor usa la hora universal (UTC) y la mantiene en hora con `chrony`, el servicio de sincronización horaria. Las dos cosas vienen así de serie en el VPS de OVHcloud.

Se usa UTC y no la hora de España porque no cambia en verano ni en invierno: los registros y las tareas programadas no tienen horas repetidas ni saltos. Para pasarla a la hora de España, sumar 1 hora en invierno y 2 en verano.

## Comprobar la hora

En el servidor VPS:

```bash
timedatectl
```

Debe mostrar:

```text
Time zone: Etc/UTC (UTC, +0000)
System clock synchronized: yes
NTP service: active
```

## Comprobar la sincronización

En el servidor VPS:

```bash
systemctl is-active chrony
```

Debe responder `active`.

## Si algo no coincide

Poner UTC:

```bash
sudo timedatectl set-timezone Etc/UTC
```

Instalar y activar `chrony`:

```bash
sudo apt update
sudo apt install chrony
```
