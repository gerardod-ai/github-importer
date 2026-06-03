pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Iniciando compilación...'
                sh 'dotnet --version'
                sh 'dotnet build'
            }
        }
    }
}
