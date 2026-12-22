# Túnel entre el NAS y el VPS (WireGuard)

Las aplicaciones están en contenedores Docker en mi NAS, y el VPS las publica en Internet. El NAS está detrás de un CGNAT: el VPS no puede llegar a él. Por eso es el NAS el que abre un túnel hacia el VPS, y el VPS usa ese túnel para llegar a las aplicaciones.

Se usa WireGuard, que es el más rápido: va dentro del kernel de Linux y añade muy poco retraso.

Funciona así:

- Dentro del túnel, el VPS es `10.8.0.1` y el NAS es `10.8.0.2`.
- BunkerWeb recibe las peticiones de Internet, pasa el WAF y las reenvía por el túnel a la aplicación del NAS, por ejemplo a `10.8.0.2:8080`.
- El túnel se configura una sola vez en el NAS, no en cada contenedor.

Las claves privadas se crean en cada máquina y no salen de ella. Solo se intercambian las claves públicas.

## Configuración

Está en [ansible/wireguard.yml](../ansible/wireguard.yml). Instala WireGuard en el VPS, crea su clave, configura el túnel y abre en el cortafuegos el puerto de WireGuard (51820/UDP) y la salida por el túnel, que el hardening bloquea.

Volver a aplicar el paso 02 no lo deshace: el hardening no borra reglas del cortafuegos.

## Preparar el VPS

En mi ordenador, desde la carpeta del repositorio:

```bash
ansible-playbook -i ansible/inventory.yml ansible/wireguard.yml
```

Al final muestra `Clave pública del VPS: ...`. Copiarla: hace falta en el NAS.

## Configurar el NAS (Unraid)

Unraid trae WireGuard en su panel: no hay que instalar nada. En el panel web de Unraid, ir a **Settings → VPN Manager** y pulsar **Add Tunnel**. Activar la vista **Advanced** para ver todos los campos.

Datos del túnel, la parte del NAS:

- **Local name:** `vps-homelab`.
- **Local private key / public key:** pulsar **Generate Keypair**. La privada se queda en Unraid.
- **Local tunnel network pool:** `10.8.0.0/24`.
- **Local tunnel address:** `10.8.0.2`.
- **Use NAT:** `No`.

Datos del VPS, en **Add Peer**:

- **Peer name:** `vps`.
- **Peer type of access:** `Server to server access`.
- **Peer public key:** la clave pública del VPS, la del paso anterior.
- **Peer tunnel address:** `10.8.0.1`.
- **Peer endpoint:** `151.80.149.118:51820`.
- **Peer allowed IPs:** `10.8.0.1/32`. Por el túnel solo va el tráfico con el VPS, no todo el del NAS.
- **Persistent keepalive:** `25`. El NAS da señales cada 25 segundos para que el CGNAT no cierre el túnel.

Pulsar **Apply**. Después activar **Active** y **Autostart**, para que el túnel se abra solo al arrancar el NAS.

Anotar la clave pública del NAS (**Local public key**) y el nombre que Unraid le da al túnel, por ejemplo `wg0` o `wg1`: aparece en la cabecera del túnel.

Referencia: [WireGuard en la documentación de Unraid](https://docs.unraid.net/unraid-os/system-administration/secure-your-server/wireguard).

## Añadir el NAS al VPS

Poner la clave pública del NAS en [ansible/host_vars/vps.yml](../ansible/host_vars/vps.yml). Es pública, puede ir en el repositorio:

```yaml
wireguard_nas_public_key: "CLAVE_PUBLICA_DEL_NAS"
```

Volver a lanzarlo, en mi ordenador:

```bash
ansible-playbook -i ansible/inventory.yml ansible/wireguard.yml
```

## Comprobar el túnel

En mi ordenador:

```bash
ssh vps-ovh sudo wg show
```

Debe aparecer el NAS con una línea `latest handshake` de hace pocos segundos.

Y que el VPS llega al NAS:

```bash
ssh vps-ovh ping -c 3 10.8.0.2
```

## Proteger el NAS

Por el túnel, el VPS llega a todo el NAS: también al panel de Unraid y a las carpetas compartidas. Si alguien entrara en el VPS, llegaría hasta ahí. Por eso, por el túnel solo se deben permitir los puertos de las aplicaciones publicadas.

Unraid no tiene cortafuegos en su panel. Se hace con unas reglas que se cargan al arrancar el NAS, en su archivo de arranque `/boot/config/go`.

En el NAS, en el terminal de Unraid (icono **>_** del panel), abrir el archivo:

```bash
nano /boot/config/go
```

Añadir al final estas líneas, cambiando `wg0` por el nombre del túnel anotado antes y `8080` por los puertos de las aplicaciones publicadas, una línea por puerto:

```bash
# Túnel del VPS: permitir solo los puertos de las aplicaciones publicadas
iptables -I INPUT -i wg0 -j DROP
iptables -I INPUT -i wg0 -m state --state ESTABLISHED,RELATED -j ACCEPT
iptables -I INPUT -i wg0 -s 10.8.0.1 -p tcp --dport 8080 -j ACCEPT
```

Guardar con `Ctrl+O` e `Intro`. Salir con `Ctrl+X`. Se aplican al reiniciar el NAS. Para aplicarlas ya, lanzar esas mismas líneas en el terminal.

Comprobar, desde mi ordenador, que el VPS ya no llega al panel de Unraid:

```bash
ssh vps-ovh curl -m 5 -sI http://10.8.0.2
```

No debe responder.

## Publicar una aplicación del NAS

Cada contenedor publica su puerto en el NAS como siempre. Después:

- En BunkerWeb, añadir el dominio o subdominio que reenvía a `10.8.0.2:puerto`.
- En el NAS, añadir el puerto a las reglas de `/boot/config/go`.
