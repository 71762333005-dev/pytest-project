pipeline {
    agent any

    stages {

        stage('Clone Repository') {
            steps {
                git branch: 'main', url: 'https://github.com/71762333005-dev/pytest-project.git'
            }
        }

        stage('Run Tests') {
            steps {
                sh 'pytest -v'
            }
        }

    }
}
