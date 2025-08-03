pipeline {
    agent any // This tells Jenkins to run the pipeline on any available agent

    stages {
        stage('Checkout Code') {
            steps {
                echo 'Code checked out from GitHub.'
            }
        }
        stage('Build Application (Simulated)') {
            steps {
                echo 'Building the application now.'
            }
        }
        stage('Run Tests (Simulated)') {
            steps {
                echo 'Running automated tests.'
            }
        }
        stage('Deploy to Staging (Simulated)') {
            steps {
                echo 'Deploying application to a staging environment.'
            }
        }
        stage('Run Integration Tests (Simulated)') {
            steps {
                echo 'Running integration tests on staging environment.'
            }
        }
        stage('Deploy to Production (Simulated)') {
            steps {
                echo 'Deploying application to the production environment.'
            }
        }
    }
    post {
        always {
            echo 'Pipeline finished.'
        }
        success {
            echo 'Pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed. Check logs for details.'
        }
    }
}
