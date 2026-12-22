# Instalación

Los comandos se escriben en mi ordenador, salvo que se indique otra cosa.

## Registrar el MCP de OVHcloud

Requisito previo. Permite que Claude consulte el VPS en mi cuenta de OVHcloud. No da acceso al interior del servidor.

1. En [claude.ai](https://claude.ai), abrir **Customize > Connectors** (en algunas versiones, **Settings > Connectors**).
2. Pulsar **Add custom connector**.
3. Rellenar los datos:
   - Nombre: `Ovhcloud MCP`
   - URL: `https://mcp.eu.ovhcloud.com/mcp`
   - Cabeceras: ninguna
4. Pulsar **Add** y después **Connect**.
5. Iniciar sesión en OVHcloud y autorizar el acceso.

Comprobar desde Claude Code:

```bash
claude mcp list
```

Debe aparecer:

```text
claude.ai Ovhcloud MCP: https://mcp.eu.ovhcloud.com/mcp - ✔ Connected
```

Referencias: [MCP de OVHcloud](https://labs.ovhcloud.com/en/mcp-server/) y [conectores personalizados de Claude](https://claude.com/docs/connectors/custom/add-unlisted).

## Primer acceso por SSH

```bash
ssh ubuntu@151.80.149.118
```

Pide la contraseña inicial del usuario `ubuntu` y obliga a cambiarla. Guardar la nueva en un gestor de contraseñas.

## Preparativos en la máquina remota

`ubuntu` es un nombre de usuario muy conocido y de los primeros que prueban los bots. Se crea un administrador propio, `jesus`, y se deshabilita `ubuntu`.

### Cambiar la contraseña de `ubuntu` (opcional)

En el servidor, con la sesión de `ubuntu`:

```bash
passwd
```

### Crear el usuario `jesus`

En el servidor, con la sesión de `ubuntu`:

```bash
sudo adduser jesus
sudo usermod -aG sudo jesus
```

El primer comando pide la contraseña nueva y unos datos que se pueden dejar en blanco. El segundo lo hace administrador.

### Probar el usuario `jesus`

Sin cerrar la sesión de `ubuntu`, abrir otra terminal en mi ordenador:

```bash
ssh jesus@151.80.149.118
```

Ya dentro del servidor:

```bash
sudo whoami
```

Debe responder `root`. Si no, no seguir con el paso siguiente.

### Deshabilitar el usuario `ubuntu`

En el servidor, con la sesión de `jesus`:

```bash
sudo usermod -L -e 1 ubuntu
```

Bloquea la contraseña y caduca la cuenta, así que tampoco se puede entrar con clave. No borra nada.

Para volver a habilitarlo:

```bash
sudo usermod -U -e "" ubuntu
```

## Crear la clave SSH en mi ordenador

La clave no viene de serie, hay que crearla una vez. Primero, comprobar si ya existe:

```bash
ls ~/.ssh/id_ed25519_project*
```

Si aparecen los dos archivos, pasar al apartado siguiente. Si no existen, crearla:

```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_project -C "project"
```

Pide una contraseña para proteger la clave. Es opcional, pero recomendable.

Se crean dos archivos:

- `id_ed25519_project`: la clave privada. No sale nunca de mi ordenador.
- `id_ed25519_project.pub`: la clave pública. Es la que se copia al servidor.

## Autorizar mi ordenador en el servidor

Copia la clave pública de mi ordenador a la lista de claves autorizadas del servidor (`~/.ssh/authorized_keys`). Después se entra sin la contraseña del servidor.

En mi ordenador, no dentro del servidor:

```bash
ssh-copy-id -i ~/.ssh/id_ed25519_project.pub jesus@151.80.149.118
```

Pide la contraseña del usuario `jesus` en el servidor. Mientras se escribe no se ve nada. Al terminar debe mostrar `Number of key(s) added: 1`.

## Comprobar el acceso

```bash
ssh -i ~/.ssh/id_ed25519_project jesus@151.80.149.118 hostname
```

Debe mostrar el nombre del servidor sin pedir su contraseña.

### Nombre corto (opcional)

Con esto en `~/.ssh/config`, basta con escribir `ssh vps-ovh`:

```text
Host vps-ovh
    HostName 151.80.149.118
    User jesus
    IdentityFile ~/.ssh/id_ed25519_project
```

## Crear el usuario `claude`

Usuario administrador para que Claude trabaje en el servidor. Al ser distinto de `jesus`, se puede ver en los registros qué ha hecho cada uno y quitarle el acceso sin afectar al mío.

No tiene contraseña: solo entra con la clave SSH de mi ordenador. Antes tiene que funcionar el acceso con clave del usuario `jesus`.

### Crear el usuario

En el servidor, con la sesión de `jesus`:

```bash
sudo adduser --disabled-password --gecos "" claude
```

### Autorizar la clave

En el servidor VPS, con la sesión de `jesus`. Copia a `claude` las claves autorizadas de `jesus`:

```bash
sudo install -d -m 700 -o claude -g claude /home/claude/.ssh
sudo install -m 600 -o claude -g claude /home/jesus/.ssh/authorized_keys /home/claude/.ssh/authorized_keys
```

### Hacerlo administrador

En el servidor VPS, con la sesión de `jesus`:

```bash
echo 'claude ALL=(ALL) NOPASSWD:ALL' | sudo tee /etc/sudoers.d/claude
sudo chmod 440 /etc/sudoers.d/claude
sudo visudo -c
```

El último comando comprueba que no hay errores.

`NOPASSWD` permite usar `sudo` sin contraseña, porque Claude no puede escribirla. A cambio, quien tenga la clave SSH de mi ordenador tiene control total del servidor.

### Probar el usuario

En mi ordenador:

```bash
ssh -i ~/.ssh/id_ed25519_project claude@151.80.149.118 sudo whoami
```

Debe responder `root` sin pedir la contraseña del servidor.

### Quitarle el acceso

Si hace falta, en el servidor, con la sesión de `jesus`:

```bash
sudo usermod -L -e 1 claude
```

## Desactivar la entrada por SSH con contraseña

Deja solo la entrada con clave, desde cualquier IP. No se limita a mi IP porque estoy detrás de un CGNAT y puede cambiar.

La contraseña de `jesus` sigue sirviendo para `sudo` y para entrar por el KVM de OVHcloud.

Antes de empezar:

- Comprobar que `jesus` y `claude` entran con la clave.
- Guardar una copia de la clave privada `~/.ssh/id_ed25519_project` en un sitio seguro, fuera de este repositorio.

### Cambiar la configuración

En el servidor VPS, con la sesión de `jesus`. Crear el archivo y abrirlo con el editor:

```bash
sudo nano /etc/ssh/sshd_config.d/00-key-only.conf
```

Escribir este contenido:

```text
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
```

Guardar con `Ctrl+O` e `Intro`. Salir con `Ctrl+X`.

El nombre empieza por `00` para que se lea antes que los demás archivos de esa carpeta: en SSH manda el primer valor que aparece.

### Aplicar los cambios

En el servidor VPS, con la sesión de `jesus`. El segundo comando solo se ejecuta si la configuración no tiene errores:

```bash
sudo sshd -t && sudo systemctl reload ssh
```

No cerrar esta sesión hasta terminar las pruebas.

### Probar que funciona

Dos pruebas, en mi ordenador, en otra terminal.

Primera: mi ordenador sigue entrando. Debe mostrar el nombre del servidor, `vps-1fffacb1`:

```bash
ssh -i ~/.ssh/id_ed25519_project jesus@151.80.149.118 hostname
```

Segunda: nadie puede entrar con contraseña. Este comando simula a alguien que solo sabe la contraseña. Debe responder `Permission denied (publickey)` sin llegar a pedirla:

```bash
ssh -o PubkeyAuthentication=no jesus@151.80.149.118
```

### Volver a permitir la entrada con contraseña

Solo si hace falta, por ejemplo si pierdo la clave. Se borra el archivo creado antes y SSH vuelve a aceptar contraseñas.

En el servidor, con la sesión de `jesus` o por el KVM:

```bash
sudo rm /etc/ssh/sshd_config.d/00-key-only.conf
sudo systemctl reload ssh
```

## Hora del servidor

El servidor usa la hora universal (UTC) y la mantiene en hora con `chrony`, el servicio de sincronización horaria. Las dos cosas vienen así de serie en el VPS de OVHcloud.

Se usa UTC y no la hora de España porque no cambia en verano ni en invierno: los registros y las tareas programadas no tienen horas repetidas ni saltos. Para pasarla a la hora de España, sumar 1 hora en invierno y 2 en verano.

### Comprobar la hora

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

### Comprobar la sincronización

En el servidor VPS:

```bash
systemctl is-active chrony
```

Debe responder `active`.

### Si algo no coincide

Poner UTC:

```bash
sudo timedatectl set-timezone Etc/UTC
```

Instalar y activar `chrony`:

```bash
sudo apt update
sudo apt install chrony
```
