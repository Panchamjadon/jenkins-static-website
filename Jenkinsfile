
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Downloading application source code'
                checkout scm
            }
        }

        stage('Validate') {
            steps {
                echo 'Checking website files'

                sh '''
                    if [ -f index.html ]; then
                        echo "SUCCESS: index.html exists"
                    else
                        echo "ERROR: index.html is missing"
                        exit 1
                    fi
                '''
            }
        }

        stage('Build') {
            steps {
                echo 'Building website package'

                sh '''
                    tar -czf website.tar.gz index.html
                    echo "Website package created successfully"
                '''
            }
        }

        stage('Archive') {
            steps {
                archiveArtifacts artifacts: 'website.tar.gz',
                                 fingerprint: true
            }
        }
    }
}
