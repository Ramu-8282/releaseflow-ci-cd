pipeline {
    agent any

    options {
        skipDefaultCheckout()
        disableConcurrentBuilds()
    }

    triggers {
        pollSCM('H/2 * * * *')
    }

    stages {
        stage('Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('Validate Source') {
            steps {
                sh '''
                    set -e
                    test -s site/index.html
                    test -s site/style.css
                    test -s Dockerfile
                    echo "Source validation successful"
                '''
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                    docker build -t releaseflow:${BUILD_NUMBER} .
                    docker images releaseflow
                '''
            }
        }

        stage('Smoke Testing') {
            steps {
                sh '''
                    set -e

                    NAME=releaseflow-test-${BUILD_NUMBER}

                    trap 'docker rm -f "$NAME" >/dev/null 2>&1 || true' EXIT

                    docker run -d \
                        --name "$NAME" \
                        -p 127.0.0.1:18080:80 \
                        releaseflow:${BUILD_NUMBER}

                    curl -fsS \
                        --retry 10 \
                        --retry-all-errors \
                        --retry-delay 2 \
                        http://127.0.0.1:18080/ \
                        -o response.html

                    grep -q "ReleaseFlow is running" response.html

                    curl -fsS \
                        http://127.0.0.1:18080/style.css \
                        -o /dev/null

                    echo "Smoke test passed successfully"
                '''
            }
        }

        stage('Docker Hub Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKERHUB_USER',
                    passwordVariable: 'DOCKERHUB_TOKEN'
                )]) {
                    sh '''
                        set +x
                        set -e

                        export DOCKER_CONFIG=$(mktemp -d)
                        trap 'rm -rf "$DOCKER_CONFIG"' EXIT

                        printf '%s' "$DOCKERHUB_TOKEN" | \
                            docker login \
                            -u "$DOCKERHUB_USER" \
                            --password-stdin

                        docker tag releaseflow:${BUILD_NUMBER} \
                            ${DOCKERHUB_USER}/releaseflow:${BUILD_NUMBER}

                        docker push \
                            ${DOCKERHUB_USER}/releaseflow:${BUILD_NUMBER}

                        echo "Docker image published successfully"
                    '''
                }
            }
        }

        stage('Deploy to AWS EC2') {
            steps {
                withCredentials([sshUserPrivateKey(
                    credentialsId: 'docker-ec2-ssh',
                    keyFileVariable: 'DEPLOY_KEY'
                )]) {
                    sh '''
                        set +x
                        set -e

                        ssh -i "$DEPLOY_KEY" \
                            -o IdentitiesOnly=yes \
                            -o BatchMode=yes \
                            -o ConnectTimeout=10 \
                            -o StrictHostKeyChecking=yes \
                            releaseflow-docker \
                            "set -e

                            docker pull ramu252/releaseflow:${BUILD_NUMBER}

                            if docker container inspect releaseflow-web >/dev/null 2>&1; then
                                docker rm -f releaseflow-web
                            fi

                            docker run -d \
                                --name releaseflow-web \
                                --restart unless-stopped \
                                -p 80:80 \
                                ramu252/releaseflow:${BUILD_NUMBER}"

                        echo "Application deployed successfully"
                    '''
                }
            }
        }

        stage('Verify Live Deployment') {
            steps {
                withCredentials([sshUserPrivateKey(
                    credentialsId: 'docker-ec2-ssh',
                    keyFileVariable: 'DEPLOY_KEY'
                )]) {
                    sh '''
                        set +x
                        set -e

                        ssh -i "$DEPLOY_KEY" \
                            -o IdentitiesOnly=yes \
                            -o BatchMode=yes \
                            -o ConnectTimeout=10 \
                            -o StrictHostKeyChecking=yes \
                            releaseflow-docker \
                            'set -e

                            BODY=$(curl -fsS --retry 10 --retry-all-errors --retry-delay 2 http://localhost/)

                            printf "%s" "$BODY" | grep -q "ReleaseFlow is running"

                            curl -fsS http://localhost/style.css -o /dev/null

                            docker ps --filter name=releaseflow-web

                            echo "Live deployment verified successfully"'
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'ReleaseFlow CI/CD Pipeline SUCCESS'
        }

        failure {
            echo 'ReleaseFlow CI/CD Pipeline FAILED'
        }
    }
}
