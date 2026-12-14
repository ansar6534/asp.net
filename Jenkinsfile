pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Restore') {
            steps {
                dir('MovieTicketBookingSystem') {
                    sh 'dotnet restore'
                }
            }
        }

        stage('Build') {
            steps {
                dir('MovieTicketBookingSystem') {
                    sh 'dotnet build --configuration Release'
                }
            }
        }
    }

    post {
        success {
            echo 'MovieTicketBookingSystem Build Successful!'
        }
        failure {
            echo 'Build Failed!'
        }
    }
}
