# Sprint 2 — Administración de Usuarios, Permisos, Firewall y SSH

**Proyecto:** `proyecto-final-so-g06` — Sistemas Operativos 2026-2 (Grupo 06 - Univalle)  
**Máquinas virtuales:**
- `g06-consola` (Debian GNU/Linux 13 — IP red host-only: `192.168.56.102`)
- `g06-grafica` (openSUSE — IP red host-only: `192.168.56.103`)

---

## 1. Usuarios, grupo `proyecto`, directorio SGID y permisos

Se crearon los usuarios `andersonnasconul` y `gaelnasconmartinez`, ambos miembros del grupo `proyecto`, y se configuró `/srv/proyecto` con permiso SGID (`2770` / `drwxrws---`) para que los archivos creados en el directorio hereden el grupo `proyecto`. Posteriormente se ajustó el archivo de prueba a propietario `gaelnasconmartinez:proyecto` y permisos `640` (`-rw-r-----`).

    id andersonnasconul
    id gaelnasconmartinez
    getent group proyecto
    ls -ld /srv/proyecto
    su - andersonnasconul -c "touch /srv/proyecto/prueba.txt && ls -l /srv/proyecto"
    sudo chown gaelnasconmartinez:proyecto /srv/proyecto/prueba.txt
    sudo chmod 640 /srv/proyecto/prueba.txt
    sudo ls -l /srv/proyecto/prueba.txt

![Usuarios, grupo proyecto y SGID](img/sprint-2/1.1_usuarios_grupo_sgid.PNG)
![Propietario y permisos 640](img/sprint-2/1.2_propietario_permisos_640.PNG)

---

## 2. Control de privilegios con `sudo`

Se verificó que `andersonnasconul` cuenta con acceso administrativo mediante `sudo` (`sudo -v`), mientras que `gaelnasconmartinez` tiene restringido el uso de `sudo` (`gaelnasconmartinez is not in the sudoers file`).

    su - andersonnasconul
    sudo -v && echo "sudo permitido"

    su - gaelnasconmartinez
    sudo ls /root
    date

![sudo permitido para andersonnasconul](img/sprint-2/2.1_sudo_permitido.PNG)
![sudo denegado para gaelnasconmartinez](img/sprint-2/2.2_sudo_denegado.PNG)

---

## 3. Firewall con `ufw` y prueba del puerto `8080`

Se instaló y activó `ufw` en `g06-consola` con política entrante `deny`, salida `allow` y regla `ssh` (`22/tcp`) permitida. Se comprobó desde `g06-grafica` que `curl` hacia `http://192.168.56.102:8080` falla cuando el puerto `8080` está bloqueado, y que responde con el contenido del servidor tras habilitar `8080/tcp` en `ufw`.

    # En g06-consola
    sudo apt update && sudo apt install -y ufw
    sudo ufw default deny incoming
    sudo ufw default allow outgoing
    sudo ufw allow ssh
    sudo ufw enable
    sudo ufw status verbose
    python3 -m http.server 8080 --bind 0.0.0.0
    sudo ufw allow 8080/tcp
    sudo ufw status verbose
    date

    # En g06-grafica (antes y después de abrir 8080/tcp)
    curl -m 5 http://192.168.56.102:8080
    date
    curl http://192.168.56.102:8080
    date

![Firewall ufw activo](img/sprint-2/3.1_firewall_ufw_activo.PNG)
![Fallo curl con puerto 8080 bloqueado](img/sprint-2/3.2_curl_fallo_puerto_bloqueado.PNG)
![Habilitación puerto 8080 en ufw](img/sprint-2/3.3_ufw_allow_8080.PNG)
![Respuesta exitosa curl en puerto 8080](img/sprint-2/3.4_curl_exitoso_8080.PNG)

---

## 4. Llave SSH y actualización del sistema

Se generó el par de claves `ed25519` en `g06-grafica`, se habilitó el servicio SSH en `g06-consola`, se copió la clave pública para autenticación por llave sin contraseña y se ejecutó la actualización de paquetes junto con la verificación de fecha y hora (`date`).

    # En g06-grafica
    ssh-keygen -t ed25519 -C "anderson@g06-grafica"
    ssh-copy-id anderson@192.168.56.102
    ssh -o StrictHostKeyChecking=accept-new anderson@192.168.56.102 "hostname && date"
    date

    # En g06-consola (por SSH)
    sudo apt update && sudo apt upgrade -y
    date

![Actualización por SSH](img/sprint-2/4.1_actualizacion_por_ssh.PNG)
![Conexión SSH sin clave](img/sprint-2/4.2_conexion_ssh_sin_clave.PNG)
