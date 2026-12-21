pipeline {
    agent any

    tools {
        maven 'maven_plugin'
    }

    environment {
        SONAR_HOST_URL = 'http://16.50.111.240:9000'
        SONAR_TOKEN    = credentials('Declarative_pipeline')
    }

    stages {
        stage('Build & Test') {
            steps {
                sh 'mvn -f EcommerceApp/pom.xml clean verify'
            }
        }

        stage('SonarQube Scan') {
            steps {
                sh '''
                    mvn -f EcommerceApp/pom.xml org.sonarsource.scanner.maven:sonar-maven-plugin:5.9.0.7382:sonar \
                      -Dsonar.host.url=${SONAR_HOST_URL} \
                      -Dsonar.token=${SONAR_TOKEN}
                '''
            }
        }

        stage('Archive Artifact') {
            steps {
                archiveArtifacts artifacts: 'EcommerceApp/target/*.war', fingerprint: true
            }
        }
    }

    post {
        success {
            echo 'Pipeline from SCM succeeded! WAR archived and SonarQube updated.'
        }
        failure {
            echo 'Pipeline failed. Check the failing stage logs above.'
        }
    }
}
