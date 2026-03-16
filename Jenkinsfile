pipeline {
    agent any

    stages {

        stage('Clone Repository') {
            steps {
                git branch: 'main', url: 'https://github.com/71762333005-dev/pytest-project.git'
            }
        }

        stage('Install pytest') {
            steps {
                sh 'sudo apt update'
                sh 'sudo apt install -y python3-pytest'
            }
        }

        stage('Run Tests') {
            steps {
                sh 'pytest -v'
            }
        }

    }
}
