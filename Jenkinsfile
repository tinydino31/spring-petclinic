pipeline {
    agent any

    tools {
        jdk 'JDK25'    // Make sure this exists in Jenkins Global Tool Config
        maven 'Maven'
    }

    triggers {
        // Build every 5 minutes on Mondays
        cron('H/5 * * * 1')
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main', 
                    url: 'https://github.com/tinydino31/spring-petclinic.git'
            }
        }

        stage('Build') {
            steps {
                bat 'mvn clean compile'
            }
        }

        stage('Unit Test') {
            steps {
                bat 'mvn test'
            }
            post {
                always {
                    junit 'target/surefire-reports/*.xml'
                }
            }
        }

        stage('Code Coverage') {
            steps {
                bat 'mvn jacoco:report'
            }
        }

        stage('Publish Coverage') {
            steps {
                jacoco(
                    execPattern: 'target/jacoco.exec',
                    classPattern: 'target/classes',
                    sourcePattern: 'src/main/java'
                )
            }
        }

        stage('Package') {
            steps {
                bat 'mvn package -DskipTests'
                archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
            }
        }
    }

    post {
        success {
            echo "CI Build & Code Coverage Successful!"
        }
        failure {
            echo "Build Failed! Check console output."
        }
    }
}