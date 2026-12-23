pipeline {
    agent any
    options {
        skipDefaultCheckout(true)
        disableConcurrentBuilds()
        timeout(time: 10, unit: 'MINUTES')
    }
    parameters {
        string(name: 'IMAGE', defaultValue: '', description: 'Your available container image; required for deployment')
        string(name: 'KUBE_CONTEXT', defaultValue: '', description: 'Explicit Kubernetes context for deployment')
        string(name: 'KUBE_NAMESPACE', defaultValue: 'default', description: 'Existing namespace')
        booleanParam(name: 'DEPLOY_TO_CLUSTER', defaultValue: false, description: 'Apply changes to the explicit cluster context')
    }
    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Validate and render') {
            steps {
                sh '''
                    set -eu
                    git diff --check
                    test -s deployment.yaml
                    test -s service.yaml
                    kubectl version --client
                    kubectl set image -f deployment.yaml node-app="${IMAGE:-node-app:local}" --local -o yaml > rendered-deployment.yaml
                    test -s rendered-deployment.yaml
                '''
            }
        }
        stage('Deploy (opt-in)') {
            when { expression { return params.DEPLOY_TO_CLUSTER } }
            steps {
                sh '''
                    set -eu
                    test -n "$IMAGE" || { echo "IMAGE is required"; exit 1; }
                    test -n "$KUBE_CONTEXT" || { echo "KUBE_CONTEXT is required"; exit 1; }
                    kubectl --context "$KUBE_CONTEXT" --namespace "$KUBE_NAMESPACE" apply --dry-run=server -f rendered-deployment.yaml -f service.yaml
                    kubectl --context "$KUBE_CONTEXT" --namespace "$KUBE_NAMESPACE" apply -f rendered-deployment.yaml -f service.yaml
                    kubectl --context "$KUBE_CONTEXT" --namespace "$KUBE_NAMESPACE" rollout status deployment/node-app --timeout=120s
                '''
            }
        }
    }
}
