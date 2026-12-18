pipeline {
    agent any

    stages {
        stage('Checkout SCM') {
            steps {
                echo 'Checking source code'
                git branch: 'main', url: 'https://github.com/majortife/Jenkins-Flask-app'
            }
        }

        stage('Code Quality & Testing') {
            steps {
                sh '''
                    set -e

                    python3 -m venv .venv
                    . .venv/bin/activate
                    pip install --no-cache-dir -r requirements-dev.txt
                    python -m compileall -q app.py
                    PYTHONPATH=. pytest -v
                '''
            }
        }

        stage('Build Image') {
            steps {
                echo 'Building Image'
                sh '''
                    set -e
                    docker build -t majortife/jenkins-flask-app:${BUILD_NUMBER} .
                '''
            }
        }

        stage('Docker Login and Image push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'docker_access',
                    passwordVariable: 'password',
                    usernameVariable: 'username'
                )]) {
                    sh '''
                        set -e
                        echo "Logging into docker registry"
                        echo "$password" | docker login -u "$username" --password-stdin
                        echo "Pushing image to repository"
                        docker push majortife/jenkins-flask-app:${BUILD_NUMBER}
                    '''
                }
            }
        }
        stage('Deploy to EC2') {
            steps {
                sh '''
                    set -e
                    docker pull majortife/jenkins-flask-app:${BUILD_NUMBER}
                    docker rm -f flask-app || true
                    docker run -d \
                      --name flask-app \
                      --restart unless-stopped \
                      -p 5000:5000 \
                      majortife/jenkins-flask-app:${BUILD_NUMBER}
                '''
            }
        }
        stage('Verify Deployment') {
            steps {
                sh '''
                    set -e
                    sleep 2
                    docker ps --filter "name=flask-app" --format "{{.Names}} {{.Status}}"
                    curl -fsS http://127.0.0.1:5000/ > /dev/null
                '''
                    }
                }
            }
        }
