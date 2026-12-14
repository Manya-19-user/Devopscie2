
pipeline {
    agent any

    tools {
        jdk 'JDK21'
        maven 'Maven3'
    }

    environment {
        SONAR_PROJECT_KEY = 'Devopscie2'
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Manya-19-user/Devopscie2.git'
            }
        }

        stage('Compile and Test') {
            steps {
                bat 'mvn clean test'
            }
        }

        stage('Build') {
            steps {
                bat 'mvn package'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    withCredentials([string(
                        credentialsId: 'sonar-token',
                        variable: 'SONAR_TOKEN'
                    )]) {
                        bat '''
                            mvn sonar:sonar ^
                            -Dsonar.projectKey=Devopscie2 ^
                            -Dsonar.projectName=Devopscie2 ^
                            -Dsonar.token=%SONAR_TOKEN%
                        '''
                    }
                }
            }
        }
    }

    post {
        success {
            echo 'Devopscie2 Pipeline completed successfully!'
        }

        failure {
            echo 'Devopscie2 Pipeline failed. Check Console Output.'
        }
    }
}
