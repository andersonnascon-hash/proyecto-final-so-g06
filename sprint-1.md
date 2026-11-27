# Sprint 1 · Montaje (Grupo 6)

> Informe técnico individual del Sprint 1 (**Anderson Nascon Ul**, Grupo 6) sobre la configuración de `g06-grafica` y `g06-consola`, red, SSH, `codigo_sprint1.txt` e instantáneas en VirtualBox. [Volver al inicio](./)

- **Qué se pide en este sprint (5 puntos):** VM gráfica (`g06-grafica`), VM de consola (`g06-consola`), red, SSH e instantáneas.
- **Qué se entrega en el campus:** el enlace de este documento / repositorio en GitHub.
- **Qué más:** el video de 3 minutos (al final), commits en el repositorio y el archivo `~/codigo_sprint1.txt` en el home del usuario principal (`anderson`) de ambas VMs.

## 1. VM gráfica (`g06-grafica`)

Configuramos `g06-grafica` con **openSUSE** y entorno gráfico en VirtualBox (4917 MB de RAM base, 2 CPU, disco `g06-grafica.vdi` de 25,70 GB y controlador gráfico VMSVGA con 128 MB de video), particionada en `btrfs` (y subvolúmenes) más `swap`, e instalamos Firefox, Chromium, Mousepad, Vim y Nano.

| Partición / Punto | Tipo | Motivo / Uso |
|---|---|---|
| `/` y subvolúmenes | `btrfs` | Sistema base, snapshots/subvolúmenes y directorio de usuario |
| `swap` | `swap` | Respaldo de memoria ante picos de consumo |

Comandos: `hostnamectl`, `lsblk -f`, `df -h`, `cat /etc/fstab`, `which firefox chromium mousepad vim nano`, `date`

![Captura 1.1 - Particiones g06-grafica](./img/sprint-1/01-grafica-particiones-1.PNG)

![Captura 1.2 - Particiones g06-grafica](./img/sprint-1/01-grafica-particiones-2.PNG)

![Captura 1.3 - Particiones g06-grafica](./img/sprint-1/01-grafica-particiones-3.PNG)

![Captura 2 - Navegadores y editores en g06-grafica](./img/sprint-1/02-grafica-apps.PNG)

## 2. VM de consola (`g06-consola`)

Configuramos `g06-consola` con **Debian 13 Trixie (64-bit)** en modo consola (sin entorno gráfico) en VirtualBox (2048 MB de RAM base, disco `g06-consola.vdi` de 25,70 GB y controlador gráfico VMSVGA con 128 MB de video), verificando particiones, servidor SSH y las herramientas `make`, `rsync`, `curl`, `git` y `wget`.

| Partición / Punto | Tipo | Motivo / Uso |
|---|---|---|
| `/` | Sistema Debian 13 | Sistema base en modo consola y paquetes del sistema |
| `/home`, `/var` y/o `swap` | Según particionado | Datos de usuario, variables del sistema e intercambio |

Comandos: `lsblk -f`, `df -h`, `make --version`, `rsync --version`, `curl --version`, `git --version`, `wget --version`, `date`

![Captura 3.1 - Particiones en g06-consola](./img/sprint-1/03-consola-particiones.PNG)

![Captura 3.2 - Herramientas en g06-consola](./img/sprint-1/03-consola-herramientas.PNG)

## 3. Red

Cada VM tiene dos adaptadores: adaptador 1 en **NAT** (acceso a internet) y adaptador 2 en **red solo-anfitrión** (`192.168.56.0/24`) para comunicación directa entre ellas (`192.168.56.103` en `g06-grafica` y `192.168.56.102` en `g06-consola`).

Comandos: `ip -br a`, `ping -c 4 192.168.56.102`, `ping -c 4 192.168.56.103`, `date`

![Captura 4.1 - Direcciones IP y ping](./img/sprint-1/04red-ip-ping.PNG)

![Captura 4.2 - Ping desde consola](./img/sprint-1/04-red-ip-ping-consola.PNG)

## 4. SSH

Conectamos por SSH desde `g06-grafica` hacia `g06-consola` a través de su IP de red solo-anfitrión (`192.168.56.102`) y comprobamos el host y la fecha.

Comando: `ssh anderson@192.168.56.102`

![Captura 5 - Sesión SSH hacia g06-consola](./img/sprint-1/05ssh-sesion.PNG)

## 5. Instantáneas

Con ambas VMs apagadas y la configuración lista, tomamos en VirtualBox la instantánea `instalacion-limpia` en cada máquina.

![Captura 6.1 - Instantánea instalacion-limpia en g06-grafica](./img/sprint-1/06instantaneas.PNG)

![Captura 6.2 - Instantánea instalacion-limpia en g06-consola](./img/sprint-1/06-instantaneas-consola.PNG)

## Código del sprint

Creamos `~/codigo_sprint1.txt` en el home de `anderson` en ambas VMs y verificamos su contenido con `date`.

Comandos:
```bash
echo "" > ~/codigo_sprint1.txt
cat ~/codigo_sprint1.txt
date
