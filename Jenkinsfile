pipeline {
    agent { 
        node {
            label 'docker-agent-python'
        }
    }

    stages {
        stage('Build') {
            steps {
                echo "Building.."
                sh '''
                cd MyApp
                python3 -m venv venv
                venv/bin/pip install -r requirements.txt
                '''
            }
        }
        stage('Test') {
            steps {
                echo "Testing.."
                sh '''
                cd MyApp
                venv/bin/python hello.py
                venv/bin/python hello.py --name=Subhadip
                '''
            }
        }
        stage('Deliver') {
            steps {
                echo 'Deliver....'
                sh '''
                echo "doing delivery stuff.."
                '''
            }
        }
    }
}