pipeline {
    agent any

    stages {
        stage('Install Apache2 & ACL') {
            steps {
                echo 'Updating package index and installing Apache2 and ACL...'
                sh 'sudo apt-get update -y'
                sh 'sudo apt-get install apache2 acl -y'
                sh 'sudo systemctl enable apache2'
                sh 'sudo systemctl start apache2'
            }
        }

        stage('Configure Log Permissions (ACL)') {
            steps {
                echo 'Granting read-only ACL access to Apache logs for jenkins user...'
                sh 'sudo setfacl -m u:jenkins:rx /var/log/apache2'
                sh 'sudo setfacl -m u:jenkins:r /var/log/apache2/access.log'
                sh 'sudo setfacl -d -m u:jenkins:r /var/log/apache2'
            }
        }

        stage('Verify Apache Status') {
            steps {
                echo 'Checking Apache2 service status and HTTP response...'
                sh 'sudo systemctl is-active apache2'
                sh 'curl -I http://localhost'
            }
        }

        stage('Generate Fake 4xx Error') {
            steps {
                echo 'Sending a fake HTTP request to trigger a 404 Not Found error...'
                sh 'curl -s -o /dev/null http://localhost/non-existent-page-404-test || true'
                sh 'sleep 2'
            }
        }

        stage('Check Apache Logs for 4xx/5xx') {
            steps {
                echo 'Scanning Apache2 access.log for 4xx and 5xx HTTP status codes...'
                sh '''
                    echo "=== Detected 4xx / 5xx errors in access.log ==="
                    grep -E '" [45][0-9]{2} ' /var/log/apache2/access.log || echo "No 4xx/5xx errors found"
                '''
            }
        }
    }

    post {
        success {
            echo 'Pipeline finished successfully! Apache2 is active and logs were verified.'
        }
        failure {
            echo 'Pipeline execution failed. Check the console output above.'
        }
    }
}
