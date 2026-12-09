# Sprint 3 — Contenedor Personalizado con AlmaLinux, Docker Hub y Minikube

- **Asignatura:** Sistemas Operativos (`750001C`) — Universidad del Valle
- **Grupo:** Grupo 6
- **Entorno de trabajo:** Máquina virtual `g06-consola` (Debian 13, 2 vCPU, 3 GB de RAM asignados en el Sprint 3, doble interfaz de red: NAT para salida a internet y Host-Only para acceso SSH)
- **Imagen Docker:** `nascon2025/proyecto-so:v1`

---

## 1. Código de verificación del Sprint 3 (`~/codigo_sprint3.txt`)

**Qué se hizo:** Se guardó el código del Sprint 3 en `~/codigo_sprint3.txt` dentro del directorio *home* del usuario `anderson` y se verificó su contenido junto con la fecha del sistema (`date`).

```bash
echo "codigosprint3" > ~/codigo_sprint3.txt
cat ~/codigo_sprint3.txt
date
```

![Verificación de ~/codigo_sprint3.txt](img/sprint-3/01-codigo-sprint3.PNG)
**Explicación:** Se confirma la existencia y el contenido exacto de `~/codigo_sprint3.txt` en la máquina `g06-consola` con marca de tiempo verificable.

---

## 2. Construcción de la imagen personalizada con `Dockerfile` (AlmaLinux)

**Qué se hizo:** A partir de la referencia de la guía y la documentación oficial de AlmaLinux y Docker, se creó el `Dockerfile` basado en `almalinux:latest` (imagen base asignada al Grupo 6), instalando `git`, `curl`, `nano` y `gcc` con `dnf`, limpiando caché y configurando el usuario no privilegiado `alumno` con `WORKDIR /home/alumno`. Cada instrucción del `Dockerfile` lleva su comentario explicativo.

```dockerfile
# Usa la imagen base oficial de AlmaLinux asignada al grupo
FROM almalinux:latest

# Actualiza los paquetes e instala git, curl, nano y gcc con el gestor dnf, limpiando la caché
RUN dnf -y update && dnf -y install git curl nano gcc && dnf clean all

# Crea un usuario sin privilegios de administrador para ejecutar procesos
RUN useradd -m -s /bin/bash alumno

# Cambia al usuario no privilegiado creado anteriormente
USER alumno

# Establece el directorio de trabajo por defecto del usuario
WORKDIR /home/alumno
```

![Creación del Dockerfile comentado y verificación de fecha](img/sprint-3/02-dockerfile-creado.PNG)

**Construcción y verificación de la imagen:**

```bash
date
docker build -t nascon2025/proyecto-so:v1 .
docker images
```

![Construcción de la imagen nascon2025/proyecto-so:v1 y listado de imágenes](img/sprint-3/03-docker-build-imagenes.PNG)

**Explicación:** `docker build` procesa las capas del `Dockerfile` y genera `nascon2025/proyecto-so:v1`; `docker images` comprueba que la imagen quede registrada localmente.

---

## 3. Ciclo de vida del contenedor local

**Qué se hizo:** Se ejecutó un contenedor a partir de `nascon2025/proyecto-so:v1` y se validaron los comandos de gestión del ciclo de vida del contenedor, verificando el usuario no privilegiado (`alumno`), la ruta de trabajo (`/home/alumno`) y la disponibilidad de las herramientas instaladas (`git`, `curl`, `nano`, `gcc`).

```bash
date
docker run -d --name cont-prueba nascon2025/proyecto-so:v1 sleep infinity
docker ps
docker exec cont-prueba whoami
docker exec cont-prueba pwd
docker exec cont-prueba bash -c "git --version && curl --version | head -n 1 && nano --version | head -n 1 && gcc --version | head -n 1"
docker logs cont-prueba
docker inspect cont-prueba
docker stop cont-prueba
docker rm cont-prueba
docker ps -a
```

![Inicio de sesión, push, rmi y pull desde Docker Hub](img/sprint-3/04-docker-login-push-pull.PNG)

![Listado de imágenes tras descargar desde Docker Hub](img/sprint-3/05-docker-images-post-pull.PNG)

**Explicación de cada comando:**
- `docker run`: crea e inicia un contenedor a partir de la imagen indicada (`-d` lo deja ejecutándose en segundo plano con `sleep infinity`).
- `docker ps`: lista los contenedores que están actualmente en ejecución.
- `docker exec`: ejecuta un comando dentro de un contenedor ya activo (usado para comprobar `whoami`, `pwd` y las versiones de `git`, `curl`, `nano` y `gcc`).
- `docker logs`: muestra la salida estándar y de error registrada por el proceso principal del contenedor.
- `docker inspect`: devuelve los metadatos detallados en JSON de la configuración y estado del contenedor.
- `docker stop`: detiene de forma ordenada el contenedor en ejecución.
- `docker rm`: elimina el contenedor detenido.
- `docker ps -a`: muestra todos los contenedores (activos y detenidos).

---

## 4. Publicación en Docker Hub y prueba de descarga (`pull`)

**Qué se hizo:** Se autenticó la sesión en Docker Hub, se publicó la imagen etiquetada como `nascon2025/proyecto-so:v1`, se eliminó la imagen local con `docker rmi` para probar la descarga limpia desde Docker Hub con `docker pull` y se completó la descripción (`README`) del repositorio público.

```bash
docker login
docker push nascon2025/proyecto-so:v1
docker rmi nascon2025/proyecto-so:v1
docker pull nascon2025/proyecto-so:v1
docker images
```

![Revisión de recursos del sistema y requisitos previos](img/sprint-3/06-recursos-y-requisitos.PNG)

![Instalación de Minikube y kubectl y verificación de versiones](img/sprint-3/07-instalar-minikube-kubectl.PNG)

![Arranque de Minikube y verificación del nodo Ready](img/sprint-3/08-minikube-start-nodos.PNG)

**Explicación:** Con `docker push` la imagen queda disponible en el registro público de Docker Hub; al borrarla localmente (`docker rmi`) y volverla a bajar (`docker pull`) se verifica que el repositorio remoto entrega la imagen completa y funcional.

---

## 5. Despliegue, escalado y recreación en Minikube / Kubernetes

**Qué se hizo:** Como usuario normal (`anderson`, sin usar `sudo` ni `root` para arrancar Minikube) y con los recursos asignados en la VM (`3 GB` de RAM y `2` CPU), se verificaron los recursos del sistema, se instalaron `minikube` y `kubectl`, se inició el clúster con `--driver=docker` y se desplegó la imagen `nascon2025/proyecto-so:v1`.

### Manifiesto YAML de referencia para el Deployment (`k8s/deployment-proyecto-so.yaml`)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: proyecto-so
spec:
  replicas: 2
  selector:
    matchLabels:
      app: proyecto-so
  template:
    metadata:
      labels:
        app: proyecto-so
    spec:
      containers:
        - name: proyecto-so
          image: nascon2025/proyecto-so:v1
          command: ["sleep", "infinity"]
```

### Verificación de recursos, instalación y arranque del clúster

```bash
date
free -h
nproc
docker ps
which minikube kubectl || true
```

![Creación del Deployment proyecto-so y estado inicial del pod](img/sprint-3/09-k8s-deployment-creado.PNG)

```bash
curl -LO [https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64](https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64)
sudo install minikube-linux-amd64 /usr/local/bin/minikube
rm minikube-linux-amd64

curl -LO "[https://dl.k8s.io/release/$(curl](https://dl.k8s.io/release/$(curl) -L -s [https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl](https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl)"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
rm kubectl

minikube version
kubectl version --client
date
```

![Escalado del Deployment y verificación de pods](img/sprint-3/10-k8s-escalado-replicas.PNG)

```bash
minikube start --driver=docker --memory=2048 --cpus=2
minikube status
kubectl get nodes
```

![Eliminación de un pod y recreación automática por parte de Kubernetes](img/sprint-3/11-k8s-recreacion-pod.PNG)
### Creación del Deployment, inspección dentro del pod, escalado y recreación

```bash
date
kubectl create deployment proyecto-so --image=nascon2025/proyecto-so:v1 -- sleep infinity
kubectl get deployments
kubectl get pods -o wide
```

![Pruebas del ciclo de vida del contenedor y verificación de herramientas](img/sprint-3/12-docker-ciclo-vida-contenedor.PNG)

Para inspeccionar una herramienta y el usuario sin privilegios dentro de un pod activo se utiliza:

```bash
POD_ACTIVO=$(kubectl get pods -o jsonpath='{.items[0].metadata.name}')
kubectl exec -it "$POD_ACTIVO" -- bash -c "whoami && git --version"
```

Escalado de réplicas y prueba de recreación al eliminar un pod:

```bash
kubectl scale deployment proyecto-so --replicas=4
kubectl get pods
kubectl scale deployment proyecto-so --replicas=2
kubectl get pods
```

![Verificación de contenedores con docker ps -a y fecha](img/sprint-3/13-docker-ps-menos-a.PNG)
```bash
date
POD_NAME=$(kubectl get pods -o jsonpath='{.items[0].metadata.name}')
echo "Borrando pod: $POD_NAME"
kubectl delete pod "$POD_NAME"
kubectl get pods
```

![Repositorio en Docker Hub con README actualizado](img/sprint-3/14-dockerhub-readme.jpeg)

**Explicación:** Cuando se elimina un pod gestionado por el `Deployment`, el controlador del `ReplicaSet` detecta que el número de pods activos es menor que el deseado (`replicas`) y crea automáticamente un nuevo pod de reemplazo para restaurar el estado declarado.

---

## 6. Errores encontrados, adaptación técnica y fuentes oficiales

- **Resolución de nombres / red al descargar imágenes:** al inicio de las pruebas se presentaron fallos puntuales de resolución o conexión hacia registros externos; se verificó el estado de red de la VM (`g06-consola` en Debian 13 con NAT + Host-Only) y se reintentó la construcción/descarga con éxito.
- **Errores de escritura en comandos interactivos:** al pegar o escribir comandos largos en la terminal hubo un error de sintaxis al concatenar `--replicas=3kubectl` y un `echo` sin cierre de comillas; se corrigieron reejecutando los comandos limpios.
- **Fuentes oficiales consultadas:**
  - AlmaLinux Wiki: https://wiki.almalinux.org/
  - Docker Engine y Docker Hub Documentation: https://docs.docker.com/engine/install/ y https://docs.docker.com/docker-hub/
  - Minikube y Kubernetes Documentation: https://minikube.sigs.k8s.io/docs/start/ y https://kubernetes.io/docs/
  - GitHub Pages Documentation: https://docs.github.com/en/pages
