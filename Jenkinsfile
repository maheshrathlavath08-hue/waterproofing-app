
pipeline {
    agent {
        label 'mahesh'
    }

    stages {

        stage('Checkout from GitHub') {
            steps {
                echo 'Checkout the code from GitHub'

                git url: 'https://github.com/maheshrathlavath08-hue/waterproofing-app.git',
                    branch: 'main'

                sh 'whoami'
            }
        }

        stage('Build Docker Images') {
            steps {
                echo 'Building Docker images using Docker Compose'

                sh 'docker --version'
                sh 'docker compose version'
                sh 'docker compose build'

                echo 'Displaying Docker images'
                sh 'docker images'
            }
        }

        stage('tag') {
            steps {
                echo 'Here we are giving tags to the images before pushing to Hub'

                sh 'docker tag waterproofing-app-backend:latest rathlavathmahesh/waterproofing-app-backend:latest'

                sh 'docker tag waterproofing-app-frontend:latest rathlavathmahesh/waterproofing-app-frontend:latest'
            }
        }

        stage('loging to hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-cre',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                    '''
                }
            }
        }

        stage('pushing stage') {
            steps {
                sh 'docker push rathlavathmahesh/waterproofing-app-backend:latest'

                sh 'docker push rathlavathmahesh/waterproofing-app-frontend:latest'
            }
        }
    }
}

