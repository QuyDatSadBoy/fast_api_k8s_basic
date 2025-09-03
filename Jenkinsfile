pipeline {
    agent any
    
    environment {
        DOCKER_HUB = 'b21dccn222'
        IMAGE = 'fastapi-k8s'
        TAG = "${BUILD_NUMBER}" 
        NAMESPACE = 'fastapi-basic'
    }
    
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        
        stage('Build') {
            steps {
                sh """
                    echo "Building image ${DOCKER_HUB}/${IMAGE}:${TAG}"
                    docker build -f docker/Dockerfile -t ${DOCKER_HUB}/${IMAGE}:${TAG} .
                """
            }
        }
        
        stage('Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub',  // Check ID này đúng chưa
                    usernameVariable: 'USER', 
                    passwordVariable: 'PASS'
                )]) {
                    sh """
                        echo \$PASS | docker login -u \$USER --password-stdin
                        docker push ${DOCKER_HUB}/${IMAGE}:${TAG}
                        docker tag ${DOCKER_HUB}/${IMAGE}:${TAG} ${DOCKER_HUB}/${IMAGE}:latest
                        docker push ${DOCKER_HUB}/${IMAGE}:latest
                    """
                }
            }
        }
        
        stage('Deploy to K8s') {
            steps {
                withCredentials([file(credentialsId: 'kubeconfig', variable: 'KCONFIG')]) {
                    sh """
                        kubectl --kubeconfig=\$KCONFIG set image deployment/fastapi-app \
                            fastapi=${DOCKER_HUB}/${IMAGE}:${TAG} -n ${NAMESPACE}
                        
                        kubectl --kubeconfig=\$KCONFIG rollout status \
                            deployment/fastapi-app -n ${NAMESPACE}
                        
                        kubectl --kubeconfig=\$KCONFIG get pods -n ${NAMESPACE}
                    """
                }
            }
        }
    }
    
    post {
        success {
            echo "✅ Build #${BUILD_NUMBER} Success!"
        }
        failure {
            echo "❌ Build #${BUILD_NUMBER} Failed!"
        }
    }
}