# Avisos por correo

El VPS me manda un correo, desde mi cuenta de Gmail, solo cuando hay un problema:

- Si falla una actualización automática. Se comprueba cada día.
- Si la auditoría CIS semanal tiene más fallos que la anterior.

Si todo va bien, no llega nada.

Hay que haber hecho antes [01-automatic-updates.md](01-automatic-updates.md), con la auditoría semanal programada.

## Crear una contraseña de aplicación en Google

Es una contraseña aparte, que solo sirve para que el VPS envíe correo con mi cuenta. Se puede revocar en cualquier momento sin tocar mi contraseña de Google.

1. Tener activada la verificación en dos pasos en la cuenta de Google.
2. Ir a [myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords).
3. Escribir un nombre, por ejemplo `VPS homelab`, y pulsar **Crear**.
4. Copiar la contraseña de 16 letras que aparece. Solo se muestra una vez. No se guarda en este repositorio.

## Configurar los avisos

Está en [ansible/alerts.yml](../ansible/alerts.yml). Instala en el VPS el programa que envía el correo, abre en el cortafuegos el puerto de correo (587) y activa los dos avisos.

En mi ordenador, desde la carpeta del repositorio:

```bash
ansible-playbook -i ansible/inventory.yml ansible/alerts.yml
```

Pregunta mi correo de Gmail y la contraseña de aplicación. La contraseña no se ve al escribirla.

El puerto 587 también está en los ajustes del hardening ([ansible/host_vars/vps.yml](../ansible/host_vars/vps.yml)), para que el paso 02 no lo cierre al volver a aplicarlo.

## Enviar un correo de prueba

En mi ordenador, cambiando `MI_CORREO` por mi correo de Gmail:

```bash
ssh vps-ovh "printf 'Subject: [VPS homelab] Correo de prueba\n\nSi llega, los avisos funcionan.\n' | sudo sendmail MI_CORREO"
```

Debe llegar en un minuto. Si no llega, ver el error en el VPS:

```bash
ssh vps-ovh sudo tail /var/log/msmtp.log
```

## Marcar los avisos como importantes en Gmail

Para que no se pierdan entre otros correos. Con el correo de prueba ya recibido:

1. En Gmail, en la barra de búsqueda, pulsar el icono de opciones de búsqueda.
2. En **Contiene las palabras**, escribir: `subject:("VPS homelab" OR unattended-upgrades)`
3. Pulsar **Crear filtro**.
4. Marcar **Marcar siempre como importante** y **Destacar**.
5. Marcar también **Aplicar el filtro a las conversaciones que coincidan**, para que lo aplique al correo de prueba.
6. Pulsar **Crear filtro**.

El correo de prueba debe aparecer con la estrella y la marca de importante.

Los avisos de la auditoría llevan `[VPS homelab]` en el asunto. Los de las actualizaciones los pone Ubuntu, y llevan `unattended-upgrades`.
