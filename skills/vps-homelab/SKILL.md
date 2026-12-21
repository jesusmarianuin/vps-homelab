---
name: vps-homelab
description: Conectarse al VPS de OVHcloud (vps-1fffacb1) por SSH para consultarlo o administrarlo. Úsala cuando haya que hacer algo en el VPS.
---

# VPS homelab

## Conexión

```bash
ssh -i ~/.ssh/id_ed25519_vps claude@151.80.149.118
```

- Usuario: `claude`, administrador. Usa `sudo` sin contraseña.
- Sistema: Ubuntu 26.04.
- Solo se entra con clave. No hay entrada con contraseña.

## Normas

- Consultar libremente.
- Antes de instalar, borrar, reiniciar o cambiar configuración, explicar qué se va a hacer y esperar confirmación.
- No tocar la configuración de SSH ni las claves autorizadas sin permiso expreso: un error deja a todos fuera.
