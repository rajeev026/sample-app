pipeline {
    agent any

    environment {
        IMAGE_NAME = "rajeev1997/sample-app:v1.0"
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Code checkout completed from SCM'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $IMAGE_NAME .'
            }
        }

        stage('Vulnerability Scan') {
            steps {
                sh 'trivy image --severity HIGH,CRITICAL --exit-code 1 $IMAGE_NAME'
            }
        }

        stage('Run Container Test') {
            steps {
                sh 'docker run --rm $IMAGE_NAME'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully. No HIGH/CRITICAL vulnerabilities found.'
        }

        failure {
            echo 'Pipeline failed due to HIGH/CRITICAL vulnerabilities or build issue.'
        }
    }
}
