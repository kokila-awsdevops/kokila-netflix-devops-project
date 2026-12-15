
pipeline {
    agent any

    environment {
        PATH = "/usr/local/bin:/usr/bin:/bin"
        KUBECONFIG = "/var/lib/jenkins/.kube/config"
        IMAGE_NAME = "streamflix"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} .
                '''
            }
        }

         
       stage('Load Image into Minikube') {
    steps {
        sh '''
            docker save streamflix:${BUILD_NUMBER} -o /tmp/streamflix-${BUILD_NUMBER}.tar
            chmod 644 /tmp/streamflix-${BUILD_NUMBER}.tar
            minikube image load /tmp/streamflix-${BUILD_NUMBER}.tar --alsologtostderr -v=7
            minikube image ls
        '''
    }
}

        stage('Deploy to Kubernetes') {
            steps {
                sh '''
                    kubectl apply -f k8s/deployment.yaml

                    kubectl set image deployment/streamflix \
                    streamflix=${IMAGE_NAME}:${BUILD_NUMBER}

                    kubectl rollout status deployment/streamflix \
                    --timeout=180s
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    kubectl get deployments
                    kubectl get pods -l app=streamflix
                    kubectl get services
                '''
            }
        }
    }
}
