Welcome to the dashboard-sonarqube-flask wiki!

Vamos a detallar las distintas formas de desplegar la aplicacion dashboard-sonarquebe-flask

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


## ✨ Integración CI/CD con Github Actions


### How to Create a GitHub Repository to Host Your Codebase 📂

To keep everything in order, teams use Version Control Systems (VCS) like GitHub, GitLab, or BitBucket. Think of it as a digital workspace where everyone can safely collaborate without stepping on each other’s toes. 🗂️✨

- Step 1: Sign In to GitHub
- Step 2: Create a New Repository
- Step 3: Change the Remote Destination and Push to Your New Repository


### Cómo configurar los flujos de trabajo de CI/CD ⚙️

Estos flujos de trabajo se ejecutarán en la nube una vez que envíes tus cambios al repositorio remoto. GitHub Actions detectará estos flujos de trabajo y los ejecutará en función de los activadores que definas.

- Paso 1: Preparar el directorio del flujo de trabajo 📂
- Paso 2: Crea el flujo de trabajo de CI(Continuous Integration) 🚀
- Paso 3: El flujo de trabajo de CD(Continuous Delivery) and Continuous Deployment


### Set Up a Docker Hub Repository for the Project's Image and Generate an Access Token for Publishing the Image 📦

In this section, you’ll learn how to create a Docker Hub repository, which acts like an online storage space for your application’s container image.

Think of a container image as a snapshot of your application, ready to be deployed anywhere. To ensure smooth and secure access, we’ll also generate a special access token, kind of like a revokable password that our CI/CD pipeline can use to upload your app’s image to Docker Hub.

- Step 1: Sign Up for Docker Hub
- Step 2: Sign In to Docker Hub
- Step 3: Generate an Access Token (for the CI/CD pipeline)
- Step 4: Add the Token to GitHub as a Secret
- Step 5: Creating the Dockerfile for the Project

### Create a Google Cloud Account, Project, and Billing Account

In this section, we’re laying the foundation for deploying our application to Google Cloud. First, we’ll set up a Google Cloud account. Then, we’ll create a new project where all the resources for your app will live.

Finally, we’ll enable billing so you can unlock the cloud services needed for deployment.

- Step 1: Create or Sign in to a Google Cloud Account 🌐
- Step 2: Create a New Google Cloud 🏗️
- Step 3: Access Your New Project 🛠️
- Step 4: Link A Billing Account To Your Project 💳

### Create a Google Cloud Service Account to Enable Deployment of the Application to Google Cloud Run via the CD Pipeline 🚀

- Step 1: Open the Service Accounts Page
- Step 2: Create a New Service Account
- Step 3: Assign Necessary Roles (Permissions)
- Step 4: Skip Granting Users Access to the Service Account
- Step 5: Generate a Service Account Key 🔑
- Step 6: Add the Service Account Key to GitHub Secrets 🔒
- Step 7: Adding External Variables to the GitHub Repository 🔧
- Extra : Enabling the Service Usage API on the Google Cloud Project 🌐

### Create the Staging Branch and Merge the Feature Branch into It (Continuous Integration and Continuous Delivery) 🌟

When changes from the feature/ci-cd-pipeline branch are merged into the staging branch, we complete the Continuous Integration (CI) process, and the workflow ci-pipeline.yml will run. This ensures that the changes made in the feature branch are tested and integrated into a shared branch.

Once the pull request (PR) is merged into staging, the Continuous Delivery (CD) pipeline automatically triggers, deploying the application to the staging environment. This simulates how updates are tested in a safe environment before being pushed to production

#### Create the staging Branch on the Remote Repository

To enable the CI/CD pipeline, we’ll first create a staging branch on the remote GitHub repository. This branch will serve as the test environment where changes are deployed before they reach the production environment.

#### Merge Your Feature Branch into the Staging Branch via a Pull Request (PR)

This process combines both Continuous Integration (CI) and Continuous Delivery (CD). You will commit changes from your feature branch, push them to the remote feature branch, and then open a PR to merge those changes into the staging branch.

- Step 1: Commit Local Changes on Your Feature Branch
- Step 2: Push Your Feature Branch Changes to the Remote Repository
- Step 3: Create a Pull Request to Merge the Feature Branch into Staging

>The Continuous Integration (CI) Process

>The CI process begins when a Pull Request is made to the staging branch. It triggers the GitHub Actions workflow defined in the .github/workflows/ci-pipeline.yml file. The workflow runs the necessary steps to set up the environment, install dependencies, and build the Node.js application.

>It then runs automated tests (using npm test) to ensure that the changes do not break any functionality in the codebase. If all these steps are completed successfully, the CI pipeline confirms that the feature branch is stable and ready to be merged into the staging branch for further testing and deployment.

- Step 4: Merge the Pull Request

Once you have successfully merged your pull request from the feature/ci-cd-pipeline branch into the staging branch, the Continuous Delivery (CD) pipeline will be triggered. To view the progress of the CD pipeline, navigate to the Actions tab in your GitHub repository.

>Continuous Delivery (CD) pipeline – what’s going on:

>The Continuous Delivery (CD) Pipeline automates the process of deploying the application to Google Cloud Run (testing environment). This workflow is triggered by a push to the staging branch, which happens after the changes from the feature branch are merged into staging. It can also be manually triggered via workflow_dispatch or upon a new release being published.

#### Accessing the Deployed Application in the Staging Environment on Google Cloud Run 🌐

Once the deployment to Google Cloud Run is successfully completed, you'll want to access your application running in the staging environment. 

#### Merge the Staging Branch into the Main Branch (Continuous Integration and Continuous Deployment) 🌐

we'll take the updates in the staging branch, merge them into the main branch, and trigger the CI/CD pipeline. This process not only ensures your changes are production-ready but also deploys them to the production/live environment. 🚀

- Step 1: Push Local Changes and Open a Pull Request
- Step 2: Continuous Integration (CI) Pipeline Execution
- Step 3: Create a New Release
- Step 4: Navigate to the Actions Page

>Why run the Continuous Deployment pipeline on release instead of on push? 🤔

>In our setup, we decided not to trigger the Continuous Deployment (CD) pipeline every time changes are pushed to the main branch. Instead, we trigger it only when a new release is created. This gives the team more control over when updates are deployed to the production environment.

- Step 5: Access the Live Application
