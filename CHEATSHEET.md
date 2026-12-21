# Chuleta

## Conectarme al servidor

En mi ordenador:

```bash
ssh vps-ovh
```

`vps-ovh` es el nombre corto guardado en `~/.ssh/config`. Desde otro ordenador que no lo tenga, pero sí tenga la clave:

```bash
ssh -i ~/.ssh/id_ed25519_project jesus@151.80.149.118
```

Para salir:

```bash
exit
```

## Copiar archivos

En mi ordenador. Del ordenador al servidor:

```bash
scp archivo.txt vps-ovh:~/
```

Del servidor al ordenador:

```bash
scp vps-ovh:~/archivo.txt .
```

## Si no puedo entrar por SSH

Entrar por el KVM, desde el panel de OVHcloud, con el usuario `jesus` y su contraseña.
