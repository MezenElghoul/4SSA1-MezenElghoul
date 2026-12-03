pipeline {
    agent any

    // Outils configures dans "Administrer Jenkins > Tools" (Atelier 3)
    tools {
        jdk   'JAVA_HOME'
        maven 'M2_HOME'
    }

    options {
        skipDefaultCheckout()   // le checkout est fait explicitement dans le stage 1
        timestamps()
    }

    environment {
        GIT_URL   = 'https://github.com/MezenElghoul/4SSA1-MezenElghoul.git'
        GIT_CREDS = 'github-credentials'   // ID du credential cree dans Jenkins
    }

    stages {
        stage('1 - Recuperation du code (Git)') {
            steps {
                git branch: 'main', credentialsId: "${GIT_CREDS}", url: "${GIT_URL}"
            }
        }

        stage('2 - Nettoyage') {
            steps {
                dir('backend') {
                    sh 'mvn clean'
                }
            }
        }

        stage('3 - Compilation') {
            steps {
                dir('backend') {
                    sh 'mvn compile'
                }
            }
        }

        stage('4 - Tests unitaires') {
            steps {
                dir('backend') {
                    sh 'mvn test'
                }
            }
            post {
                always {
                    junit allowEmptyResults: true, testResults: 'backend/target/surefire-reports/*.xml'
                }
            }
        }

        stage('5 - Analyse SonarQube') {
            steps {
                dir('backend') {
                    // 'SonarQube' = serveur configure dans Administrer Jenkins > System
                    // (URL + token sonar-token injectes, pas de token dans le pom.xml)
                    withSonarQubeEnv('SonarQube') {
                        sh 'mvn org.sonarsource.scanner.maven:sonar-maven-plugin:sonar'
                    }
                }
            }
        }

        stage('6 - Quality Gate') {
            steps {
                // Resultat envoye par le webhook SonarQube -> /sonarqube-webhook/
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('7 - Generation du JAR') {
            steps {
                dir('backend') {
                    sh 'mvn package -DskipTests'
                }
            }
        }
    }

    post {
        success {
            archiveArtifacts artifacts: 'backend/target/*.jar', fingerprint: true
            echo 'Pipeline CI termine avec succes : JAR genere et archive.'
        }
        failure {
            echo 'Le pipeline a echoue : consulter la Console Output.'
        }
    }
}
