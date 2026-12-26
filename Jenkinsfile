pipeline {
    agent any

    parameters {
        string(name:'GET_REPO_URL',defaultValue:'https://github.com/code8087/Task-Manager-Mern-Stack-main.git')
        string(name:'GIT_BRANCH',defaultValue:'main',description:'Branch to branch')
    }

    environment {
        GIT_CREDS = 'github-credentials'
        DOCKERHUB_CREDS = 'dockerhub-credentials'

        K8S_DIR = 'k8s'
    }

    stages {
        stage('Checkout Source Code'){
            steps {
                checkout([
                 $class: 'GitSCM',
                 branches: [[name: "*/${params.GIT_BRANCH}"]],
                 userRemoteConfigs: [[
                    url: "${params.GIT_REPO_URL}",
                    credentialsId: env.GIT_CREDS
                 ]]
                ])
            }

        }
        stage('Deploy to Kubernetes'){
            steps {
                sh """

                kubectly apply -f ${k8s_DIR}/configmap-frontend.yaml

                kubectl apply -f ${K8S_DIR}/mongodb.yml
                kubectl apply -f ${K8S_DIR}/backend.yml
                kubectl apply -f ${K8S_DIR}/frontend.yml

                kubectl rollout status deployment/mongodb --timeout=180s || true
                kubectl rollout status deployment/backend --timeout=180s || true
                kubectl rollout status deployment/frontend --timeout=180s || true
                """
            }
        }
    }
    post {
        always {
            sh "kubectl get pods -o wide || true"
            sh "kubectl get pods svc || true"
        }
        sucess {
            echo "Deployment SUCCESS - kubectl get svc frontend-service se port lo"
        }
        failure {
            echo "Deployment FAILED - kubectl logs <pod-name> se error dekho"
        }
    }
}
