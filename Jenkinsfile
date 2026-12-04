pipeline {
    agent any

    environment {
        AWS_REGION      = 'us-east-1'
        AWS_ACCOUNT_ID  = '879786010528'
        EKS_CLUSTER     = 'brightz-academy'
        K8S_NAMESPACE   = 'brightz-academy'
        ECR_REGISTRY    = "${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com"
        BACKEND_REPO    = "${ECR_REGISTRY}/brightz-academy-backend"
        FRONTEND_REPO   = "${ECR_REGISTRY}/brightz-academy-frontend"
        IMAGE_TAG       = "1.0.${env.BUILD_NUMBER}"
        GIT_REPO_URL    = 'github.com/JeminVThomas/pipeline-setup-repo.git'
        GIT_CREDENTIALS = 'github'
    }

    tools {
        'hudson.plugins.sonar.SonarRunnerInstallation' 'sonar-scanner'
    }

    stages {
        stage('Checkout Code') {
            steps {
                git branch: 'main',
                    credentialsId: "${GIT_CREDENTIALS}",
                    url: "https://${GIT_REPO_URL}"
            }
        }

        stage('SonarQube Code Quality Scan') {
            steps {
                script {
                    def scannerHome = tool 'sonar-scanner'
                    withSonarQubeEnv('sonarqube') {
                        sh "${scannerHome}/bin/sonar-scanner"
                    }
                }
            }
        }

        stage('Login to Amazon ECR') {
            steps {
                sh """
                    aws ecr get-login-password --region ${AWS_REGION} | docker login --username AWS --password-stdin ${ECR_REGISTRY}
                """
            }
        }

        stage('Build & Push Backend Image') {
            steps {
                sh """
                    docker build -t ${BACKEND_REPO}:${IMAGE_TAG} -f backend/Dockerfile ./backend
                    docker push ${BACKEND_REPO}:${IMAGE_TAG}
                """
            }
        }

        stage('Build & Push Frontend Image') {
            steps {
                sh """
                    docker build -t ${FRONTEND_REPO}:${IMAGE_TAG} -f frontend/Dockerfile ./frontend
                    docker push ${FRONTEND_REPO}:${IMAGE_TAG}
                """
            }
        }

        stage('Deploy to Kubernetes (EKS)') {
            steps {
                sh """
                    aws eks update-kubeconfig --region ${AWS_REGION} --name ${EKS_CLUSTER}

                    # Directly update running deployments in EKS without requiring ArgoCD
                    kubectl set image deployment/backend backend=${BACKEND_REPO}:${IMAGE_TAG} -n ${K8S_NAMESPACE}
                    kubectl set image deployment/frontend frontend=${FRONTEND_REPO}:${IMAGE_TAG} -n ${K8S_NAMESPACE}

                    # Wait until new pods are healthy and serving traffic
                    kubectl rollout status deployment/backend -n ${K8S_NAMESPACE} --timeout=180s
                    kubectl rollout status deployment/frontend -n ${K8S_NAMESPACE} --timeout=180s
                """
            }
        }

        stage('Update Manifest Tags for ArgoCD Team') {
            steps {
                withCredentials([usernamePassword(credentialsId: "${GIT_CREDENTIALS}", usernameVariable: 'GIT_USER', passwordVariable: 'GIT_PASS')]) {
                    sh """
                        sed -i "s|${BACKEND_REPO}:.*|${BACKEND_REPO}:${IMAGE_TAG}|g" k8s/deployment.yml
                        sed -i "s|${FRONTEND_REPO}:.*|${FRONTEND_REPO}:${IMAGE_TAG}|g" k8s/deployment.yml

                        git config user.email "jenkins@brightz-academy.local"
                        git config user.name "Jenkins CI"
                        git add k8s/deployment.yml
                        git commit -m "CI: Update image tags to ${IMAGE_TAG} [skip ci]" || echo "No changes to commit"
                        git push https://\${GIT_USER}:\${GIT_PASS}@${GIT_REPO_URL} HEAD:main
                    """
                }
            }
        }
    }

    post {
        success {
            echo "Pipeline Succeeded! Deployed ${IMAGE_TAG} to EKS (${EKS_CLUSTER}) and updated k8s/deployment.yml."
        }
        failure {
            echo "Pipeline Failed! Check the failed stage console output."
        }
    }
}
