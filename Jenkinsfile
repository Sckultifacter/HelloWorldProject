pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                bat 'javac src\\HelloWorld.java'
            }
        }

        stage('Run') {
            steps {
                bat 'java -cp src HelloWorld'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    bat '''
                    sonar-scanner ^
                    -Dsonar.projectKey=HelloWorldProject ^
                    -Dsonar.sources=src ^
                    -Dsonar.host.url=http://localhost:9000
                    '''
                }
            }
        }

        stage('Deploy') {
            steps {
                bat '''
                if not exist C:\\DeployApp mkdir C:\\DeployApp
                copy src\\HelloWorld.class C:\\DeployApp
                '''
            }
        }
    }

    post {
        success {
            echo 'Build Successful!'
        }

        failure {
            echo 'Build Failed!'
        }
    }
}