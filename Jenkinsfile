pipeline {
    agent any
    stages {
        stage('Clone Code') {
            steps {
                git branch: 'main', url: 'https://github.com/<your-username>/flask-backend.git'
            }
        }
        stage('Install Dependencies') {
            steps {
                sh '''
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
                    source venv/bin/activate
                    pm2 restart flask-app || pm2 start "venv/bin/python app.py" --name flask-app
                '''
            }
        }
    }
}


