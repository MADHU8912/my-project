pipeline {
    agent any

    triggers {
        cron('H/2 * * * *')
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking source code from Git repository'
                checkout scm
            }
        }

        stage('Check Files') {
            steps {
                bat 'dir'
            }
        }

        stage('Build') {
            steps {
                bat 'echo Jenkins CI build successful > build-report.txt'
                bat 'type build-report.txt'
            }
        }

        stage('Archive Report') {
            steps {
                archiveArtifacts artifacts: 'build-report.txt', fingerprint: true
            }
        }

        stage('Deploy') {
            steps {
                echo 'CD step started'
                bat 'echo Deployment step completed'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully'
        }
        failure {
            echo 'Pipeline failed'
        }
        always {
            echo 'Job finished'
        }
    }
}