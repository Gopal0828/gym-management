pipeline {
    agent any

    environment {
        IMAGE_NAME = "gym-management-system"
        IMAGE_TAG  = "${env.BUILD_NUMBER}"
        REGISTRY   = "123456789.dkr.ecr.ap-south-1.amazonaws.com"
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Unit Tests') {
            steps {
                sh 'echo "Running unit tests for Gym Management System..."'
                sh 'mvn test'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('MySonarQubeServer') {
                    sh 'mvn sonar:sonar'
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                sh "docker build -t ${IMAGE_NAME}:${IMAGE_TAG} ."
            }
        }

        stage('Trivy Security Scan') {
            steps {
                sh "trivy image --exit-code 1 --severity CRITICAL,HIGH ${IMAGE_NAME}:${IMAGE_TAG}"
            }
        }

        stage('Push to Registry') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'ecr-creds', usernameVariable: 'USER', passwordVariable: 'PASS')]) {
                    sh """
                        echo \$PASS | docker login ${REGISTRY} -u \$USER --password-stdin
                        docker tag ${IMAGE_NAME}:${IMAGE_TAG} ${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG}
                        docker push ${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG}
                    """
                }
            }
        }

        stage('Deploy to Dev') {
            steps {
                sh "helm upgrade --install gym-app ./helm-chart --set image.tag=${IMAGE_TAG} -n dev"
            }
        }

        stage('Approval for Production') {
            steps {
                input message: 'Deploy Gym Management System to Production?', ok: 'Deploy'
            }
        }

        stage('Deploy to Production (Blue-Green)') {
            steps {
                sh "helm upgrade --install gym-app-green ./helm-chart --set image.tag=${IMAGE_TAG} -n production"
                sh "kubectl rollout status deployment/gym-app-green -n production"
                sh "kubectl patch service gym-app-service -n production -p '{\"spec\":{\"selector\":{\"version\":\"green\"}}}'"
            }
        }
    }

    post {
        success {
            echo "Gym Management System deployed successfully. Build: ${IMAGE_TAG}"
        }
        failure {
            echo "Pipeline failed. Investigate before retry."
        }
        always {
            cleanWs()
        }
    }
}
