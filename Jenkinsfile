pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps { echo 'Fetching code from GitHub...' }
        }
        stage('Install Apache') {
            steps {
                sh 'sudo apt-get update'
                sh 'sudo apt-get install -y apache2'
            }
        }
        stage('Check Logs') {
            steps {
                sh 'sudo grep -E " (4|5)[0-9]{2} " /var/log/apache2/access.log || echo "No critical errors"'
            }
        }
    }
}
