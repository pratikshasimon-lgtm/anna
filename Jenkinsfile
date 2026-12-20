
pipeline {

    agent any

    environment {

        REGISTRY = "localhost:5000"

        IMAGE_NAME = "python-app"

    }

    stages {

        stage('1. Checkout Code') {

            steps {

                checkout scm

            }

        }

        stage('2. Application Build & Test') {

            steps {

                bat '"C:\\Users\\aks\\AppData\\Local\\Microsoft\\WindowsApps\\python.exe" app.py'

            }

        }

        stage('3. Build & Tag Docker Image') {

            steps {

                bat '''

                "C:\\Users\\aks\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" build -t localhost:5000/python-app:%BUILD_NUMBER% -t localhost:5000/python-app:latest .

                '''

            }

        }

        stage('4. Push Image to Registry') {

            steps {

                bat '''

                "C:\\Users\\aks\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" push localhost:5000/python-app:%BUILD_NUMBER%

                "C:\\Users\\aks\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" push localhost:5000/python-app:latest

                '''

            }

        }

    }

    post {

        success {

            echo "Pipeline succeeded! Image ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} is available locally and in the registry."

        }

    }

}
