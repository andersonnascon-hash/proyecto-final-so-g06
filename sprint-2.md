# Sprint 2 — Administración de Usuarios, Permisos, Firewall y SSH

**Proyecto:** `proyecto-final-so-g06` — Sistemas Operativos 2026-2 (Grupo 06 - Univalle)  
**Máquinas virtuales:**
- `g06-consola` (Debian GNU/Linux 13 — IP red host-only: `192.168.56.102`)
- `g06-grafica` (openSUSE — IP red host-only: `192.168.56.103`)

---

## 1. Usuarios, grupo `proyecto`, directorio SGID y permisos

Se crearon los usuarios `andersonnasconul` y `gaelnasconmartinez`, ambos miembros del grupo `proyecto`, y se configuró `/srv/proyecto` con permiso SGID (`2770` / `drwxrws---`) para que los archivos creados en el directorio hereden el grupo `proyecto`. Posteriormente se ajustó el archivo de prueba a propietario `gaelnasconmartinez:proyecto` y permisos `640` (`-rw-r-----`).

```bash
id andersonnasconul
id gaelnasconmartinez
getent group proyecto
ls -ld /srv/proyecto
su - andersonnasconul -c "touch /srv/proyecto/prueba.txt && ls -l /srv/proyecto"
sudo chown gaelnasconmartinez:proyecto /srv/proyecto/prueba.txt
sudo chmod 640 /srv/proyecto/prueba.txt
sudo ls -l /srv/proyecto/prueba.txt
