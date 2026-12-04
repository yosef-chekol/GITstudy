pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                bat 'javac HelloDevOps.java'
            }
        }

        stage('Run') {
            steps {
                bat 'java HelloDevOps'
            }
        }
    }
}
