# Agente del NAS

Cómo dar acceso al VPS al agente que tengo en el NAS.

El agente funciona en un contenedor Docker del NAS. Entra en el VPS con el usuario `claude` y su propia clave SSH. La clave privada se crea dentro del contenedor y no sale nunca de allí. Al VPS solo llega la parte pública.

## Que el agente cree la clave

Pedírselo al agente con este mensaje:

```text
Crea una clave SSH sin contraseña con
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_vps -C "nas-agent" -N ""
y enséñame el contenido de ~/.ssh/id_ed25519_vps.pub
```

Copiar la línea que muestre, entera. Empieza por `ssh-ed25519` y termina en `nas-agent`.

### Si se recrea el contenedor

La clave se pierde si la carpeta `~/.ssh` del contenedor no está en un volumen de Docker. En ese caso, pedirle otra clave al agente, autorizar la nueva y borrar la antigua del VPS (ver el último apartado).

## Autorizar la clave en el VPS

En el servidor VPS, con la sesión de `jesus`. Abrir la lista de claves del usuario `claude`:

```bash
sudo nano /home/claude/.ssh/authorized_keys
```

Ir al final del archivo y pegar la línea copiada en una línea nueva. No borrar las que ya hay.

Guardar con `Ctrl+O` e `Intro`. Salir con `Ctrl+X`.

## Probar el acceso

Pedírselo al agente:

```text
Ejecuta ssh -o StrictHostKeyChecking=accept-new -i ~/.ssh/id_ed25519_vps claude@151.80.149.118 hostname
```

Debe responder `vps-1fffacb1`.

## Crear la skill

La skill le explica al agente cómo conectarse al VPS y qué normas seguir. Está en este repositorio, en [skills/vps-homelab/SKILL.md](skills/vps-homelab/SKILL.md).

## Quitarle el acceso

En el servidor VPS, con la sesión de `jesus`:

```bash
sudo nano /home/claude/.ssh/authorized_keys
```

Borrar la línea que termina en `nas-agent`. Guardar y salir. Mi ordenador sigue entrando.
