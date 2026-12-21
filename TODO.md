# Pendiente

Mecanismos que le faltan al VPS, además del hardening, el WAF, el mantenimiento y los avisos.

- [ ] **Copia de los snapshots en el NAS.** Los snapshots se guardan en OVHcloud: si OVHcloud pierde el VPS, puede perderlos también. Un agente los descarga cada cierto tiempo con el MCP de OVHcloud y los guarda en el NAS.
- [ ] **Aviso si el VPS se cae.** Los avisos de `maintenance/` los manda el propio VPS: si se cae, no puede avisar. Activar la monitorización de OVHcloud, que manda un correo si el VPS deja de responder. Ahora está desactivada.
- [ ] **Revisión externa de las webs.** Cuando haya una publicada, pasarle [Mozilla Observatory](https://developer.mozilla.org/en-US/observatory): se le da la dirección de la web y dice si el HTTPS y las cabeceras de seguridad están bien. No hay que instalar nada.

## Referencias

- [OWASP Top 10 2025: configuración insegura](https://owasp.org/Top10/2025/A02_2025-Security_Misconfiguration/): pide un proceso de hardening repetible. Cubierto con Ansible.
- [OWASP: pruebas de configuración y despliegue](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/02-Configuration_and_Deployment_Management_Testing/): para revisar la web publicada.
