cat > Jenkinsfile <<'EOF'
pipeline {
    agent any
    stages {
        stage('Clone') {
            steps {
                git branch: 'main', url: 'https://github.com/YOUR_USERNAME/simple-flask-app.git'
            }
        }
        stage('Build Docker Image') {
            steps {
                sh 'docker build -t simple-flask-app .'
            }
        }
        stage('Run Docker Container') {
            steps {
                sh 'docker rm -f simple-flask-container || true'
                sh 'docker run -d -p 5000:5000 --name simple-flask-container simple-flask-app'
            }
        }
    }
}
EOF

