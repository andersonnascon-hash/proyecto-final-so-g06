# Sprint 2 — Administración de Usuarios, Permisos, Firewall, SSH, Scripts, Procesos y Docker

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

---

## 5. Scripts Bash (consola y entorno gráfico)

### 5.1 Script en consola (`respaldo_proyecto.sh` en `g06-consola`)

Se implementó y probó `~/respaldo_proyecto.sh` en `g06-consola` verificando su ejecución exitosa con código de retorno `0` y su manejo de error con código distinto de cero (`salida: 2`) ante rutas inválidas.

    date
    ~/respaldo_proyecto.sh /tmp
    echo "salida: $?"
    date
    ~/respaldo_proyecto.sh /no_existe
    echo "salida: $?"
    date

![Script de respaldo en consola](img/sprint-2/05_1_script_consola_respaldo.PNG)

### 5.2 Script gráfico con lanzador (`resumen_archivos.sh` en `g06-grafica`)

En `g06-grafica` se habilitó y arrancó `sshd` (`sudo systemctl enable --now sshd`) y se ejecutó `resumen_archivos.sh` mediante su lanzador `.desktop`, mostrando los elementos del directorio personal y el total listado.

    sudo systemctl enable --now sshd
    date

![Script gráfico y lanzador en openSUSE](img/sprint-2/05_2_script_grafico_lanzador.PNG)

---

## 6. Gestión y monitoreo de procesos

En `g06-consola` se realizaron pruebas de inspección, prioridad, señales y lectura de `/proc` (`nice`, `pgrep`, `renice`, `pstree`, `/proc/meminfo`, `kill`, `pkill` y `top`), además de probar la suspensión de procesos con `SIGSTOP` y la generación de un proceso zombi mediante `zombi.py`.

    date
    nice -n 10 sleep 300 &
    PID_SLEEP=$!
    pgrep -a sleep
    renice -n 15 -p $PID_SLEEP
    pstree -p $$
    head -n 5 /proc/meminfo
    kill $PID_SLEEP
    sleep 200 &
    pkill -x sleep
    date

    top -b -n 1 | head -n 15
    date

    sleep 300 &
    PID_STOP=$!
    kill -STOP $PID_STOP
    python3 ~/zombi.py &
    PID_ZOMBI_PADRE=$!
    sleep 1
    ps -eo pid,ppid,stat,comm | grep -E "STAT|ps|python3|sleep|sshd"
    kill -9 $PID_STOP $PID_ZOMBI_PADRE 2>/dev/null
    date

![Herramientas de procesos y lectura de /proc](img/sprint-2/06_1_procesos_comandos_proc.PNG)
![Monitoreo con top](img/sprint-2/06_2_procesos_top.PNG)
![Proceso detenido y zombi con zombi.py](img/sprint-2/06_3_procesos_zombi_y_ps.PNG)

---

## 7. Contenedores con Docker Engine

Se instaló **Docker Engine** en `g06-consola` desde el repositorio oficial de Debian, se añadió el usuario al grupo `docker` (`sudo usermod -aG docker $USER`) y se verificó la ejecución de `docker run hello-world`, la ruta raíz (`Docker Root Dir: /var/lib/docker`) y el uso de disco con `df -h /var/lib/docker`.

### Implicación de seguridad del grupo `docker`

Pertenecer al grupo `docker` equivale a tener privilegios de `root` en el sistema anfitrión y **no** debe tratarse como una restricción de seguridad. El demonio de Docker se ejecuta como `root` y expone su socket Unix (`/var/run/docker.sock`) al grupo `docker`; por ello, cualquier usuario del grupo puede levantar un contenedor montando directorios críticos del anfitrión (como `/`) y modificar archivos del sistema con privilegios efectivos de `root`.

    docker run hello-world
    date

    docker info | grep -i "Docker Root Dir"
    df -h /var/lib/docker
    date

![Docker run hello-world](img/sprint-2/07_1_docker_version_hello_world.PNG)
![Docker Root Dir y espacio en disco](img/sprint-2/07_2_docker_root_dir_df.PNG)
