pipeline {
    agent any

    stages {
        stage('Build & Test') {
            steps {
                echo "Running build and tests on branch: ${env.BRANCH_NAME}"
                // Add your build/test commands here
            }
        }

        stage('Feature Branch Action') {
            steps {
                echo "Deploying ${env.BRANCH_NAME} to Development/Preview environment..."
                // Add feature-specific steps here
            }
        }


        stage('Deploy to Dev') {
            when {
                // Runs only on Pull Requests targeting 'main'
                // changeRequest target: 'main'
                changeRequest()
            }
            steps {
                echo "Validating PR #${env.CHANGE_ID} from branch: ${env.CHANGE_BRANCH}"
                // Add PR checks here (e.g., SonarQube scan, Trivy security scan)
            }
        }
      
        stage('Deploy to Prod') {
            when {
                // Matches only the 'main' branch
                branch 'main'
            }
            steps {
                echo "Deploying ${env.BRANCH_NAME} to Production..."
                // Add your production deployment commands here
            }
        }
    }
}
