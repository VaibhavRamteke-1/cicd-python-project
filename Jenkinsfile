pipeline{
    agent any

    stages{
        stage('checkout the code'){
            steps {
                git branch: 'main', url:'https://github.com/VaibhavRamteke-1/cicd-python-project.git'
            }

        }
        stage('Install Dependencies'){
            steps{
                sh '''
                    python3 -m venv venv
                    . venv/bin/activate
                    pip install -r requirements.txt
                '''
            }
        }
        stage('Test'){
            steps {
                sh '''
                    . venv/bin/activate
                    pytest tests/ -v
                '''
             }
         }
        stage('Build'){
            steps {
                sh '''
                    mkdir -p build
                    cp -r app requirements.txt build/
                    echo "Application build completed"
                '''
            }
        }
        stage('Deploy') {
            steps {
                sh '''
                    echo "Deployment stage executed"
                    echo "Ready for application server deployment"
                '''
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check console output.'
        }
    }
}