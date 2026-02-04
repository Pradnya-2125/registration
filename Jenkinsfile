pipeline {
    agent any

    stages {

        stage('Checkout Code') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Pradnya-2125/registration.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t registration-app:1.0 .'
            }
        }

        stage('Stop Old Container (if running)') {
            steps {
                bat '''
                docker ps -q -f name=registration-container > container.txt
                for /f %%i in (container.txt) do docker stop %%i
                for /f %%i in (container.txt) do docker rm %%i
                del container.txt
                '''
            }
        }

        stage('Run Docker Container') {
            steps {
                bat 'docker run -d -p 5000:5000 --name registration-container registration-app:1.0'
            }
        }
    }
}
