# GitOps‐style Continuous Delivery For Kubernetes Engine With Cloud Build

## ✨ Introducción

This repository contains the code used in the [GitOps-style Continuous Delivery with Cloud Build](https://cloud.google.com/kubernetes-engine/docs/tutorials/gitops-cloud-build) tutorial.

GitOps es un enfoque de entrega continua descrito por primera vez por Weaveworks que es popular en la comunidad de Kubernetes. Una parte clave de GitOps es la idea de "environments-as-code": describir sus implementaciones de manera declarativa mediante archivos (por ejemplo, manifiestos de Kubernetes) almacenados en un repositorio de Git.

En este tutorial, creará una canalización de CI/CD que crea automáticamente una imagen de contenedor a partir del código confirmado, almacena la imagen en Google Artifact Registry, actualiza un manifiesto de Kubernetes en un repositorio de Git y activa una implementación en Kubernetes Engine utilizando ese manifiesto.

Este tutorial utiliza dos repositorios de Git: uno para la aplicación *(el repositorio de aplicaciones)* y otro para almacenar los manifiestos de implementación *(el repositorio env)*.

Cuando se envía un cambio al *repositorio de la aplicación*, se ejecutan pruebas, se crea una imagen de contenedor y se envía a Artifact Registry.

Una vez que se envía la imagen, los manifiestos de implementación se actualizan para usar esa nueva imagen y se envían a la rama candidata del repositorio env. Esto activa la implementación real en Kubernetes. Una vez que finaliza la implementación, los nuevos manifiestos se copian a la rama de producción del repositorio *env*.

![gitops-tutorial-pipeline-flow](https://github.com/user-attachments/assets/330e5355-4f67-4991-a48c-74711f89733e)

In the end, you have a system where:

- The candidate branch is a history of the deployment attempts.
- The production branch is a history of the successful deployments.
- You have a view of successful and failed deployments in Cloud Build.
- You can rollback to any previous deployment by re-executing the corresponding job in Cloud Build. A rollback also updates the production branch to - truthfully reflect the history of deployments.

## ✨ Implementación

- **Step 1: Preparar el entorno de Google Cloud**

En este documento, usarás los siguientes componentes facturables de Google Cloud:

- [GKE](https://cloud.google.com/kubernetes-engine/pricing?hl=es-419)
- [Cloud Source Repositories](https://cloud.google.com/source-repositories/pricing?hl=es-419)
- [Artifact Registry](https://cloud.google.com/artifact-registry/pricing?hl=es-419)
- [Cloud Build](https://cloud.google.com/build/pricing?hl=es-419)

Esta fase se puede hacer a través de la Cloud Shell (entorno de shell interactivo para Google Cloud que te permite administrar proyectos y recursos desde el navegador web)

1. Si el comando gcloud config get-value project no muestra el ID del proyecto que acabas de seleccionar, configura Cloud Shell para que use tu proyecto.

    ```bash
    gcloud config set project [PROJECT_ID]
    ```

2. En Cloud Shell, habilita las API requeridas.

    ```bash
    gcloud services enable container.googleapis.com \
        cloudbuild.googleapis.com \
        sourcerepo.googleapis.com \
        artifactregistry.googleapis.com
    ```

3. Crea un repositorio de Docker de Artifact Registry llamado my-repository en la región us-central1 para almacenar tus imágenes de contenedor.

    ```bash
    gcloud artifacts repositories create my-repository \
    --repository-format=docker \
    --location=us-central1
    ```

4. En Cloud Shell, crea un clúster de GKE que usarás para implementar la aplicación de ejemplo de este instructivo.

    Crea un clúster estándar de un nodo llamado sonar-cloudbuild:

    ```bash
    gcloud container clusters create dashboard-sonar-cluster \
      --zone $ZONE \
      --num-nodes=3 --min-nodes=2 --max-nodes=6 --enable-autoscaling \
      --release-channel=regular
    ```

    NOTA IMPORTANTE: Todas estas acciones están incluidas en los scripts que encontaras en *~/dashboard-sonarqube-flask/k8s*

    ```bash
    cd ~/dashboard-sonarqube-flask/k8s
    # Actualizamos las variables
    source env.sh
    # Create a Google Artifact Registry called my-repository in the specified region
    # Create a GKE Standard cluster called dashboard-sonar-cluster
    source deployment.sh
    ```

- **Step 2: Crear repositorios de GitHub**

    Para implementar en modelo "GitOps" crearemos 2 nuevos repositorios en GitHub:

  - Repositorio dashboard-sonarqube-flask-app: contiene el código fuente de la aplicación.
  - Repositorio dashboard-sonarqube-flask-env: Contiene los manifiestos para la implementación de Kubernetes.

    Clona el código de ejemplo desde GitHub.

    ```bash
    cd ~
    git clone https://github.com/jfdelafuente/dashboard-sonarqube-flask.git
    cd ~/dashboard-sonarqube-flask/
    ```

    El código clonado tendrá la aplicación a desplegar.

- **Step 3: Crear una imagen de contenedor con Cloud Build y almacenarla en Artifact Registry**

    En el repositorio clonado ya tenemos un **Dockerfile** con el que crearemos una imagen de contenedor con Cloud Build y guardarla en Artifact Registry.

    En Cloud Shell, crea una compilación de Cloud Build basada en la última confirmación con el siguiente comando:

    ```bash
    cd ~/dashboard-sonarqube-flask/
    COMMIT_ID="$(git rev-parse --short=7 HEAD)"
    gcloud builds submit --tag="${REGION}-docker.pkg.dev/${PROJECT_ID}/my-repository/dashboard-sonar-flask:${COMMIT_ID}" .
    ```

    Cloud Build transmite los registros que generó la creación de la imagen de contenedor a tu terminal cuando ejecutas este comando.

    Cuando se complete la compilación, verifica que la imagen de contenedor nueva esté disponible en **Artifact Registry**.

- **Step 4: Crear una canalización de CI**

    Ahora configurarás Cloud Build para ejecutar automáticamente test unitarios, compilar la imagen de contenedor y enviarla a Artifact Registry. Enviar una confirmación nueva a GitHub activa automáticamente este flujo de trabajo. El archivo **cloudbuild.yaml** incluido en el código es la configuración de dicho flujo de trabajo(pipeline).

    1. Abre la página Activadores de Cloud Build.
    2. Haz clic en Crear activador.
    3. En Cloud Shell, envía el código de la aplicación a GitHub Repositories para activar la canalización de CI en Cloud Build.

        ```bash
        cd ~/dashboard-sonarqube-flask/
        git push google master
        ```

    4. Abre la consola de Cloud Build. Aparecerán las compilaciones ejecutadas y las que finalizaron recientemente.

- **Step 5: Crear una canalización de CD**
  
    Cloud Build se usa para realizar el flujo de trabajo de la entrega continua. El flujo de trabajo se ejecuta cada vez que se envía una confirmación a la rama candidate del repositorio dashboard-sonarqube-flask-env. La canalización aplica la versión nueva del manifiesto al clúster de Kubernetes y, si lo hace correctamente, copia el manifiesto en la rama production. Este proceso tiene las siguientes propiedades:

  - La rama _candidate_ es un historial de los intentos de implementación.
  - La rama _production_ es un historial de las implementaciones correctas.
  - En Cloud Build, tienes una vista de las implementaciones fallidas y correctas.
  - Puedes revertir cualquier implementación anterior si vuelves a ejecutar la compilación correspondiente en Cloud Build. Una reversión también actualiza la rama production para reflejar verdaderamente el historial de implementaciones.

    Modificarás el flujo de CI(integración continua) para actualizar la rama candidate del repositorio dashboard-sonarqube-flask-env, lo que activa la canalización de entrega continua.

1. Otorga acceso de GKE a Cloud Build

    Para implementar la aplicación en el clúster de Kubernetes, Cloud Build necesita la función de administración de identidades y accesos de desarrollador de Kubernetes Engine.

    ```bash
    PROJECT_NUMBER="$(gcloud projects describe ${PROJECT_ID} --format='get(projectNumber)')"
    gcloud projects add-iam-policy-binding ${PROJECT_NUMBER} \
        --member=serviceAccount:${PROJECT_NUMBER}@cloudbuild.gserviceaccount.com \
        --role=roles/container.developer
    ```

2. Inicializa el repositorio dashboard-sonarqube-flask-env

   Debes inicializar el repositorio dashboard-sonarqube-flask-env con dos ramas (production y candidate) y un archivo de configuración de Cloud Build que describa el proceso de implementación.

   ```bash
   cd ~
   cd ~/dashboard-sonarqube-flask-env/
   git checkout -b production
   touch ./cloudbuild.yaml
   # Completa el fichoro cloudbuild.yaml
   git add .
   git commit -m "Create cloudbuild.yaml for deployment"
   ```

   El archivo cloudbuild-delivery.yaml describe el proceso de implementación que se ejecutará en Cloud Build. Este tiene dos pasos:

      Cloud Build aplica el manifiesto en el clúster de GKE.
      Si lo hace correctamente, Cloud Build lo copia en la rama production.

   Crea la rama candidate y envía ambas ramas para que estén disponibles en GitHub.
   ```bash
   git checkout -b candidate
   git push origin production
   git push origin candidate
   ```

3. Crea un activador para el flujo de trabajo de CD(entrega continua)

4. Modifica el flujo de trabajo de la integración continua(CI) para activar el flujo de entrega continua(CD)

- **Step 6: Probar la canalización de CI/CD**