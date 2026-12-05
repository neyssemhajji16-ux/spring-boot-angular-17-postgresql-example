pipeline {
    agent any
    stages {
        stage('Git') {
            steps {
                git branch: 'master', url: 'https://github.com/neyssemhajji16-ux/spring-boot-angular-17-postgresql-example.git'
            }
        }
        stage('Maven Build') {
            steps {
                dir('spring-boot-server') {
                    sh 'mvn clean package -DskipTests'
                }
            }
        }
        stage('Building image') {
            steps {
                dir('spring-boot-server') {
                    sh 'docker build -t neyssem/spring-backend:1.0.0 .'
                }
            }
        }
        stage('Deploy Image') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
                    retry(3) {
                        sh '''
                            echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin
                            docker push neyssem/spring-backend:1.0.0
                        '''
                    }
                }
            }
        }
        stage('Building image Frontend') {
            steps {
                dir('angular-17-client') {
                    sh 'docker build -t neyssem/angular-frontend:1.0.0 .'
                }
            }
        }
        stage('Deploy Image Frontend') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
                    retry(3) {
                        sh '''
                            echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin
                            docker push neyssem/angular-frontend:1.0.0
                        '''
                    }
                }
            }
        }
        stage('Docker Compose') {
            steps {
                sh 'docker compose up -d'
            }
        }
    }
    post {
        success {
            script {
                try {
                    emailext to: 'neyssemhajji16@gmail.com',
                             subject: "SUCCESS: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                             body: "Le build #${env.BUILD_NUMBER} est réussi.\nDétails : ${env.BUILD_URL}"
                } catch (e) {
                    echo "Mail non envoyé : ${e.getMessage()}"
                }
            }
        }
        failure {
            script {
                try {
                    emailext to: 'neyssemhajji16@gmail.com',
                             subject: "FAILURE: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                             body: "Le build #${env.BUILD_NUMBER} a échoué.\nDétails : ${env.BUILD_URL}"
                } catch (e) {
                    echo "Mail non envoyé : ${e.getMessage()}"
                }
            }
        }
    }
}
