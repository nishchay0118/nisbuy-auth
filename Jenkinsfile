pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'nishchay0118/nisbuy-auth'
        GITOPS_REPO = 'https://github.com/nishchay0118/nisbuy-gitops.git'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
                script {
                    env.IMAGE_TAG = env.GIT_COMMIT.take(7)
                    echo "Building image: ${DOCKER_IMAGE}:${IMAGE_TAG}"
                }
            }
        }

        stage('Validate') {
            steps {
                sh '''
                    echo "Validating Auth project files..."
                    test -f package.json
                    test -f package-lock.json
                    test -f Dockerfile
                    test -f app.js
                    test -f models/User.js
                    echo "Auth project validation successful"
                    echo "No automated test script configured yet"
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build -t ${DOCKER_IMAGE}:${IMAGE_TAG} .
                '''
            }
        }

        stage('Push Docker Image') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh '''
                        set +x
                        echo "$DOCKER_PASS" | docker login \
                            -u "$DOCKER_USER" --password-stdin

                        docker push ${DOCKER_IMAGE}:${IMAGE_TAG}

                        docker logout
                    '''
                }
            }
        }

        stage('Update GitOps Repository') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'github-gitops-creds',
                        usernameVariable: 'GIT_USERNAME',
                        passwordVariable: 'GIT_PASSWORD'
                    )
                ]) {
                    sh '''
                        set -eu

                        rm -rf gitops-repo

                        ASKPASS=$(mktemp)
                        trap 'rm -f "$ASKPASS"' EXIT

                        cat > "$ASKPASS" <<'ASKPASS_EOF'
#!/bin/sh
case "$1" in
    *Username*) echo "$GIT_USERNAME" ;;
    *Password*) echo "$GIT_PASSWORD" ;;
esac
ASKPASS_EOF

                        chmod 700 "$ASKPASS"

                        export GIT_ASKPASS="$ASKPASS"
                        export GIT_TERMINAL_PROMPT=0

                        git clone --branch main \
                            "$GITOPS_REPO" gitops-repo

                        cd gitops-repo

                        sed -i -E \
                          "s/^([[:space:]]*newTag:[[:space:]]*).*/\\1${IMAGE_TAG}/" \
                          apps/auth/kustomization.yaml

                        git config user.name "Jenkins CI"
                        git config user.email "jenkins@localhost"

                        git add apps/auth/kustomization.yaml

                        if git diff --cached --quiet; then
                            echo "No GitOps changes to commit"
                        else
                            git commit -m "Update Nisbuy Auth image to ${IMAGE_TAG}"
                            git push origin main
                        fi
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Auth CI pipeline completed successfully!'
        }

        failure {
            echo 'Auth CI pipeline failed. Check the stage logs.'
        }
    }
}
