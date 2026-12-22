
pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
        skipDefaultCheckout(true)
        timeout(time: 15, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    environment {
        APACHE_HOST = '34.158.232.155'
        SSH_USER = 'ruut'
        SSH_CREDENTIALS = 'apache-ssh-key'
        WEB_URL = "http://${APACHE_HOST}"
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Check SSH Connection') {
            steps {
                sshagent(credentials: [env.SSH_CREDENTIALS]) {
                    sh '''
                        ssh -o BatchMode=yes \
                            -o ConnectTimeout=10 \
                            "$SSH_USER@$APACHE_HOST" \
                            'hostname && whoami'
                    '''
                }
            }
        }

        stage('Install Apache2') {
            steps {
                sshagent(credentials: [env.SSH_CREDENTIALS]) {
                    sh '''
                        ssh "$SSH_USER@$APACHE_HOST" '
                            set -e
                            sudo -n apt-get update
                            sudo -n apt-get install -y apache2
                        '
                    '''
                }
            }
        }

        stage('Start Apache2') {
            steps {
                sshagent(credentials: [env.SSH_CREDENTIALS]) {
                    sh '''
                        ssh "$SSH_USER@$APACHE_HOST" '
                            set -e
                            sudo -n systemctl enable --now apache2
                            systemctl is-active apache2
                        '
                    '''
                }
            }
        }
    }
    post {
        
        success {
            echo 'Apache deployment completed successfully!'
        }

        failure {
            echo 'Apache deployment failed!'
        }
    }
}
