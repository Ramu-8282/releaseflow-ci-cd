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
                        --retry-connrefused \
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
    }

    post {
        success {
            echo 'ReleaseFlow CI Pipeline SUCCESS'
        }

        failure {
            echo 'ReleaseFlow CI Pipeline FAILED'
        }
    }
}
