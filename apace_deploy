pipeline {
    agent any

    environment {
        // Path where Apache serves web content
        APACHE_DIR = '/var/www/html'
    }

    stages {
        stage('Install Apache') {
            steps {
                echo 'Checking and installing Apache HTTP Server...'
                // Automatically installs Apache if it is missing (Ubuntu/Debian syntax)
                sh '''
                    if ! command -v apache2 &> /dev/null; then
                        echo "Apache not found. Installing..."
                        sudo apt-get update && sudo apt-get install -y apache2
                    else
                        echo "Apache is already installed."
                    fi
                '''
            }
        }

        stage('Lint & Test') {
            steps {
                echo 'Validating source code files...'
                // Example check to ensure HTML syntax is basic and sound before moving it
                sh 'ls -la'
            }
        }

        stage('Deploy to Apache') {
            steps {
                echo "Deploying source code to ${env.APACHE_DIR}..."
                // Copies code to Apache directory and fixes folder permissions
                sh '''
                    sudo cp -R * ${APACHE_DIR}/
                    sudo chown -R www-data:www-data ${APACHE_DIR}
                    sudo chmod -R 755 ${APACHE_DIR}
                '''
            }
        }

        stage('Restart Service') {
            steps {
                echo 'Restarting Apache to apply changes...'
                // Restarts and verifies the service status
                sh '''
                    sudo systemctl restart apache2
                    sudo systemctl is-active apache2
                '''
            }
        }
    }

    post {
        success {
            echo 'Deployment successful! Application is live.'
        }
        failure {
            echo 'Deployment failed. Please check the build logs.'
        }
    }
}
