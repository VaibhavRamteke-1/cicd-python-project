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
                    echo "Create Python virtual environment"
                    python3 -m venv venv 
                    
                    echo "Activate the virtual environment"
                    . venv/bin/activate
                    
                    echo "Install Python dependencies from requirements.txt"
                    pip install -r requirements.txt
                    
                    echo "Dependency installation completed"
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
        sshagent(credentials: ['appserver']) {
            sh '''
                echo "Starting deployment..."

                ssh deploy@serverIP \
                    "mkdir -p /opt/python-app"

                echo "Copying build files to application server..."

                scp -r build/* \
                    deploy@serverIP:/opt/python-app/

                echo "Installing application dependencies..."

                ssh deploy@serverIP '
                    cd /opt/python-app &&
                    ./venv/bin/pip install -r requirements.txt
                '

                echo "Restarting Flask application..."

                ssh deploy@serverIP \
                    "sudo /usr/bin/systemctl restart python-app"

                echo "Deployment completed successfully."
            '''
        }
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
    