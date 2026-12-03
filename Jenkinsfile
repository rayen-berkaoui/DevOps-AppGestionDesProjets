pipeline {
    agent any

    environment {
        // Jenkins credential (Username with password): Docker Hub username + access token
        // -> exposes DOCKERHUB_USR and DOCKERHUB_PSW
        DOCKERHUB = credentials('dockerhub-cred')
        IMAGE_TAG = "${BUILD_NUMBER}"
    }

    stages {
        stage('GIT') {
            steps {
                // The job is "Pipeline script from SCM", so Jenkins already knows the repo
                checkout scm
            }
        }

        stage('Docker Build') {
            steps {
                // Builds backend (Maven, multi-stage) and frontend (npm + nginx) images
                sh 'DOCKERHUB_USER=$DOCKERHUB_USR docker compose build'
            }
        }

        stage('Docker Push') {
            steps {
                sh '''
                    echo "$DOCKERHUB_PSW" | docker login -u "$DOCKERHUB_USR" --password-stdin
                    DOCKERHUB_USER=$DOCKERHUB_USR docker compose push backend frontend

                    # also publish the same images as :latest
                    for svc in backend frontend; do
                        docker tag  $DOCKERHUB_USR/gestion-projets-$svc:$IMAGE_TAG $DOCKERHUB_USR/gestion-projets-$svc:latest
                        docker push $DOCKERHUB_USR/gestion-projets-$svc:latest
                    done
                '''
            }
        }

        stage('Deploy (Docker Compose)') {
            steps {
                sh 'DOCKERHUB_USER=$DOCKERHUB_USR docker compose up -d'
                sh 'docker compose ps'
            }
        }
    }

    post {
        always {
            sh 'docker logout || true'
        }
    }
}
