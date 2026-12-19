pipeline {
    agent any

    stages {
        stage("Fetch Code") {
            steps {
                git branch: 'main', url: 'https://github.com/PatelViraj3010/Project2.git'
            }
        }

        stage("Build Docker Image") {
            steps {
                sh "docker build -t patelviraj18x/project2:${BUILD_NUMBER} ."
            }
        }

        stage("Login To Docker Hub") {
            steps {
                script {
                    withCredentials([usernamePassword(
                        credentialsId: 'd70d8b7c-1778-4d85-8702-66f637ef5f86',
                        passwordVariable: 'DOCKER_PASSWORD',
                        usernameVariable: 'DOCKER_USERNAME'
                    )]) {
                        sh 'echo "$DOCKER_PASSWORD" | docker login -u "$DOCKER_USERNAME" --password-stdin'
                    }
                }
            }
        }

        stage("Push Image to Docker Hub") {
            steps {
                sh "docker push patelviraj18x/project2:${BUILD_NUMBER}"
            }
        }

        stage("Update Image to Minikube") {
            steps {
                sh "kubectl set image deployment/proj2 project2=patelviraj18x/project2:${BUILD_NUMBER}"
            }
        }
    }
}

