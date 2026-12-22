# Dominio y certificado HTTPS

El dominio es `jesusmn.dev`, con su DNS en Cloudflare. Las aplicaciones se publican en subdominios: `app.jesusmn.dev`, `nube.jesusmn.dev`...

Para no pedir un certificado por cada subdominio, se pide uno solo que vale para todos: un certificado wildcard, `*.jesusmn.dev`. Lo pide y lo renueva BunkerWeb, que ya trae Let's Encrypt: no hay que instalar nada más.

Let's Encrypt solo da un certificado wildcard a quien demuestra que controla el DNS del dominio. BunkerWeb lo demuestra creando un registro temporal en Cloudflare, y para eso necesita un token de API de Cloudflare.

Hay que realizar antes el paso 03.

## Registros DNS en Cloudflare

En el panel de Cloudflare, en `jesusmn.dev` → *DNS* → *Records*, tiene que haber estos dos registros:

- Tipo `A`, nombre `jesusmn.dev`, contenido `151.80.149.118`.
- Tipo `A`, nombre `*`, contenido `151.80.149.118`. Es el que hace que cualquier subdominio llegue al VPS.

En los dos, *Proxy status* en *DNS only* (la nube gris). Si estuviera en *Proxied* (la nube naranja), las visitas pasarían antes por Cloudflare, y BunkerWeb vería las IP de Cloudflare en lugar de las de los visitantes: no podría bloquear a quien ataca.

## Crear el token de Cloudflare

En el panel de Cloudflare:

- Arriba a la derecha, el icono de perfil → *My Profile* → *API Tokens* → *Create Token*.
- En la plantilla *Edit zone DNS*, pulsar *Use template*.
- En *Zone Resources*: *Include*, *Specific zone*, `jesusmn.dev`. Así el token solo puede tocar el DNS de este dominio.
- *Continue to summary* → *Create Token*.
- Copiar el token. Cloudflare no lo vuelve a mostrar: si hace falta otra vez, se crea uno nuevo.

## Qué hace Ansible en el VPS

Lo que pone en [ansible/domain.yml](../ansible/domain.yml):

- Añade a la configuración de BunkerWeb, en `/etc/bunkerweb/variables.env`, el dominio y los ajustes para pedir el certificado wildcard a Let's Encrypt a través de Cloudflare.
- Pide por teclado el correo para los avisos de Let's Encrypt y el token de Cloudflare, y los escribe en ese mismo archivo del VPS.

En [ansible/domain.yml](../ansible/domain.yml) no está el token: solo el hueco donde va. El token se escribe al lanzarlo y va directo al VPS, así que no se guarda en el repositorio. Tampoco sale en pantalla.

Relanzar el paso 03, por ejemplo en el mantenimiento mensual, no borra nada de esto.

Referencia: los ajustes salen de [docs/features.md](../knowledge-base/bunkerity/bunkerweb/docs/features.md), apartado "Let's Encrypt", ejemplo "Cloudflare DNS with Wildcard".

## Hacer una copia antes de aplicar

Hacer un snapshot del VPS desde el panel de OVHcloud.

## Configurar el dominio

En mi ordenador, desde la carpeta del repositorio:

```bash
ansible-playbook -i ansible/inventory.yml ansible/domain.yml
```

Pide dos cosas:

- El correo: al que Let's Encrypt avisa si un certificado va a caducar sin renovarse.
- El token de Cloudflare: se pega y se pulsa Enter. No se ve al escribirlo.

Si más adelante se vuelve a lanzar y ya estaban puestos, se dejan vacíos pulsando Enter, y se mantienen los de antes.

Al terminar, BunkerWeb pide el certificado. Tarda uno o dos minutos.

## Comprobar que funciona

En mi ordenador:

```bash
curl -I https://jesusmn.dev
```

Debe responder con una cabecera `HTTP/2`, sin errores de certificado. Como todavía no hay ninguna aplicación, es normal que sea un error, por ejemplo `403` o `404`: lo importante es que responda por HTTPS.
