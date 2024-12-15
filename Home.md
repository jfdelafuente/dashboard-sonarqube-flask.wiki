Welcome to the dashboard-sonarqube-flask wiki! Vamos a detallar las distintas formas de desplegar la aplicación python flask.

## ✨ Start the app in Docker

> **Step 1** - Download the code from the GH repository (using `GIT`) 

```bash
# Get the code
git clone https://github.com/jfdelafuente/dashboard-sonarqube-flask.git
cd dashboard-sonarqube-flask
```

> **Step 2** - Edit `.env` and set `DEBUG=True`. This will activate the `SQLite` persistance.

```txt
DEBUG=True
```

> **Step 3** - Start the APP in `Docker`

```bash
docker build -t flask-image .
docker images
docker run -d -it --name flaskapp -p 5005:5005 flask-image
docker exec -it flaskapp bash
```

Visit `http://localhost:5005` in your browser. The app should be up & running.

## ✨ Start the app in Docker-Compose

Realizamos los pasos 1 y 2 indicados en el punto anterior

> **Step 3** - Start the APP in `Docker Compose`

```bash
docker-compose up --build 
```

Visit `http://localhost:5005` in your browser. The app should be up & running.

***

## ✨ Distintos modos de Integración

![optionscicd](https://github.com/user-attachments/assets/77876df7-5543-4954-8c2b-f1ba28f0421a)


### 🌐 Integración CI/CD con Github Actions [[link]](https://github.com/jfdelafuente/dashboard-sonarqube-flask/wiki/CI-CD-con-Github-Actions)

[GitHub Actions](https://github.com/features/actions) is a feature on GitHub that enables you to implement CI/CD in your project repository.

### 🌐 GitOps-style Continuous Delivery with Cloud Build [[link]](https://github.com/jfdelafuente/dashboard-sonarqube-flask/wiki/GitOps%E2%80%90style-Continuous-Delivery-For-Kubernetes-Engine-With-Cloud-Build)

Una parte clave de GitOps es la idea de “entornos como código”, que describen tus implementaciones de forma declarativa con archivos (por ejemplo, los manifiestos de Kubernetes) almacenados en un repositorio de Git.

En este ejemplo, crearás una flujo de trabajo CI/CD que compila una imagen de contenedor desde el código confirmado, la almacena en [Artifact Registry](https://cloud.google.com/artifact-registry?hl=es-419), actualiza un manifiesto de Kubernetes en un repositorio de Git y, luego, implementa la aplicación en Google Kubernetes Engine (GKE) con ese manifiesto de forma automática.

![gitops-tutorial-pipeline-architecture](https://github.com/user-attachments/assets/5946ff4a-bd17-44a5-a2a0-b2a41cf695b4)
