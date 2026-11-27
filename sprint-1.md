# Sprint 1 · Montaje (Grupo 6)

> Informe técnico individual del Sprint 1 (**Anderson Nascon Ul**, Grupo 6) sobre la configuración de las máquinas virtuales `g06-grafica` y `g06-consola`, conectividad de red, acceso SSH, archivo `codigo_sprint1.txt` e instantáneas en VirtualBox.

- **Qué se pide en este sprint (5 puntos):** VM gráfica (`g06-grafica`), VM de consola (`g06-consola`), red, SSH e instantáneas.
- **Qué se entrega en el campus:** el enlace de este documento / repositorio en GitHub.
- **Qué más:** el video de 3 minutos (al final), commits en el repositorio y el archivo `~/codigo_sprint1.txt` en el home del usuario principal (`anderson`) de las dos VMs.

## 1. VM gráfica (`g06-grafica`)

Se configuró la máquina virtual `g06-grafica` con **openSUSE** y entorno gráfico, estableciendo el nombre de host `g06-grafica` y particionado con sistema de archivos `btrfs` (con subvolúmenes como `/`, `/var`, `/home`, etc.) y partición `swap`.

| Partición / Punto de montaje | Sistema / Tipo | Notas de configuración |
|---|---|---|
| `/` y subvolúmenes (`@`, `/@/home`, `/@/var`, etc.) | `btrfs` | Sistema base, subvolúmenes y archivos del usuario `anderson` |
| `swap` | `swap` | Intercambio de memoria del sistema |

Aplicaciones instaladas:
- **Dos navegadores:** Firefox (`/usr/bin/firefox`) y Chromium (`/usr/bin/chromium`).
- **Dos o más editores:** Mousepad (`/usr/bin/mousepad`), Vim (`/usr/bin/vim`) y Nano (`/usr/bin/nano`).

Comandos: `hostnamectl`, `lsblk -f`, `df -h`, `cat /etc/fstab`, `which firefox chromium mousepad vim nano`, `date`

![Captura 1.1 - Particiones g06-grafica](./img/sprint-1/01-grafica-particiones-1.png)

![Captura 1.2 - Particiones g06-grafica](./img/sprint-1/01-grafica-particiones-2.png)

![Captura 1.3 - Particiones g06-grafica](./img/sprint-1/01-grafica-particiones-3.png)

![Captura 2 - Aplicaciones en g06-grafica](./img/sprint-1/02-grafica-apps.png)

## 2. VM de consola (`g06-consola`)

Se configuró la máquina virtual `g06-consola` con **Debian** en modo consola (sin entorno gráfico) y nombre de host `g06-consola`, verificando el particionado, el servidor SSH (`openssh-server`) y las herramientas requeridas.

| Partición / Punto de montaje | Sistema / Tipo | Notas de configuración |
|---|---|---|
| `/` | Sistema de archivos de Debian | Sistema base de consola |
| `/home` y `/var` (y/o `swap`) | Según particionado configurado | Datos de usuario, variables y memoria de intercambio |

Herramientas verificadas: `make`, `rsync`, `curl`, `git` y `wget` (además de `openssh-server` activo).

Comandos: `lsblk -f`, `df -h`, `make --version`, `rsync --version`, `curl --version`, `git --version`, `wget --version`, `date`

![Captura 3.1 - Particiones en g06-consola](./img/sprint-1/03-consola-particiones.png)

![Captura 3.2 - Herramientas en g06-consola](./img/sprint-1/03-consola-herramientas.png)

## 3. Red

Cada VM cuenta con dos adaptadores de red en VirtualBox:
- **Adaptador 1 (`enp0s3`):** NAT, para acceso a internet y repositorios/paquetes (ej. `10.0.2.15/24`).
- **Adaptador 2 (`enp0s8`):** Red solo-anfitrión (`VirtualBox Host-Only Ethernet Adapter`), para comunicación directa entre las VMs en `192.168.56.0/24`:
  - `g06-consola`: `192.168.56.102/24`
  - `g06-grafica`: `192.168.56.103/24`

Comandos: `ip -br a`, `ping -c 4 192.168.56.102` (desde `g06-grafica`), `ping -c 4 192.168.56.103` (desde `g06-consola`), `date`

![Captura 4.1 - Direcciones IP y ping](./img/sprint-1/04red-ip-ping.png)

![Captura 4.2 - Ping desde consola](./img/sprint-1/04-red-ip-ping-consola.png)

## 4. SSH

Se verificó la conexión remota por SSH desde la terminal de `g06-grafica` hacia `g06-consola` utilizando su dirección de red solo-anfitrión (`192.168.56.102`).

Comando: `ssh anderson@192.168.56.102` (seguido de `hostname`, `ip -br a` y `date`)

![Captura 5 - Sesión SSH](./img/sprint-1/05ssh-sesion.png)

## 5. Instantáneas

Con ambas máquinas virtuales apagadas (`sudo poweroff` / apagado limpio) y con toda la configuración del Sprint 1 aplicada, se creó en VirtualBox la instantánea denominada `instalacion-limpia` en cada VM.

![Captura 6.1 - Instantáneas g06-grafica](./img/sprint-1/06instantaneas.png)

![Captura 6.2 - Instantáneas g06-consola](./img/sprint-1/06-instantaneas-consola.png)

## Código del sprint

Se creó el archivo `~/codigo_sprint1.txt` en el directorio personal (`~`) del usuario `anderson` tanto en `g06-grafica` como en `g06-consola`.

Comandos:
```bash
echo "" > ~/codigo_sprint1.txt
cat ~/codigo_sprint1.txt
date
