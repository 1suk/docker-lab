pipeline {
    agent any

    stages {
        stage('Environment Check') {
            steps {
                echo '===== Jenkins Pipeline Start ====='

                sh 'whoami'
                sh 'pwd'
                sh 'docker --version'
            }
        }

        stage('Build') {
            steps {
                echo 'Docker Image Build Stage'
            }
        }

        stage('Test') {
            steps {
                echo 'Test Stage'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploy Stage'
            }
        }
    }

    post {
        success {
            echo 'Pipeline Success!'
        }

        failure {
            echo 'Pipeline Failed!'
        }

        always {
            echo 'Pipeline Finished!'
        }
    }
}