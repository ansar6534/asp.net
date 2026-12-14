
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

        stage('Publish') {
            steps {
                dir('MovieTicketBookingSystem') {
                    sh '''
                        dotnet publish -c Release -o publish
                        mkdir -p publish/Data
                        cp -r Data/. publish/Data/
                        mkdir -p publish/Bookings
                        cp -r Bookings/. publish/Bookings/
                        if [ -f publish/Data/Shows.txt ]; then
                            mv publish/Data/Shows.txt publish/Data/shows.txt
                        fi
                    '''
                }
            }
        }

        stage('Deploy') {
            steps {
                sh 'sudo /usr/local/bin/deploy-movieticket-app'
            }
        }
    }

    post {
        success {
            echo 'MovieTicketBookingSystem Deployment Successful!'
        }
        failure {
            echo 'Build or Deployment Failed!'
        }
    }
}

