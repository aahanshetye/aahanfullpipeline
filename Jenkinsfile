pipeline {
    agent any
    tools { maven 'M3' }
    environment {
        DEPLOY_DIR = '/tmp/deploy'
    }
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building project...'
                sh 'mvn clean compile'
            }
        }

        stage('Test') {
            steps {
                echo 'Running tests...'
                sh 'mvn test'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying project...'
                sh '''
                    mkdir -p $DEPLOY_DIR
                    cp -r target/*.jar $DEPLOY_DIR || echo "No jar files yet, skipping"
                '''
            }
        }
    }

    post {
        success {
            echo 'Pipeline finished successfully!'
            emailext(
                to: 'aahanshetye.stu@gmail.com',
                subject: "SUCCESS: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                body: "Pipeline executed successfully: ${env.BUILD_URL}"
            )
        }
        failure {
            echo 'Pipeline failed!'
            emailext(
                to: 'aahanshetye.stu@gmail.com',
                subject: "FAILURE: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                body: "Pipeline failed: ${env.BUILD_URL}"
            )
        }
    }
}
