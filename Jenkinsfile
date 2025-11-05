pipeline {
    agent any

    stages {
        stage('Clone Code') {
            steps {
                git branch: 'main', url: 'https://github.com/sonu8294/flask-backend.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '''
                    #!/bin/bash
                    set -e
                    python3 -m venv venv
                    source venv/bin/activate
                    pip install --upgrade pip
                    pip install -r requirements.txt
                '''
            }
        }

        stage('Restart App') {
            steps {
                sh '''
                    #!/bin/bash
                    set -e
                    source venv/bin/activate
                    # Restart Flask app using PM2 (start if not already running)
                    pm2 restart flask-app || pm2 start "venv/bin/python app.py" --name flask-app
                '''
            }
        }
    }

    post {
        failure {
            echo "❌ Build failed! Check logs for details."
        }
        success {
            echo "✅ Flask application deployed and restarted successfully!"
        }
    }
}
