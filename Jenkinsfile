pipeline {
    agent any

    stages {
        stage('Build & Test') {
            steps {
                echo "Running build and tests on branch: ${env.BRANCH_NAME}"
            }
        }

        stage('Feature Branch Action') {
            steps {
                echo "Deploying ${env.BRANCH_NAME} to Development/Preview environment..."
                // script {
                //     def safeBranch = env.BRANCH_NAME.replaceAll('/', '-')
                //     //echo "Deploying ${safeBranch}"
                // }
               script {
                sh '''
                def safeBranch = env.BRANCH_NAME.replaceAll('/', '-')
                echo "Deploying ${safeBranch}"
                '''
               }
            }
        }

        stage('Deploy to Dev') {
            when {
                changeRequest target: 'main'
            }
            steps {
                echo "Validating PR #${env.CHANGE_ID} from branch: ${env.CHANGE_BRANCH}"
                script {
                    def safeBranch1 = env.BRANCH_NAME.replaceAll('/', '-')
                    echo "Deploying ${safeBranch1}"
                }
            }
        }
      
        stage('Deploy to Prod') {
            when {
                branch 'main'
            }
            steps {
                echo "Deploying ${env.BRANCH_NAME} to Production..."
                script {
                    def safeBranch2 = env.BRANCH_NAME.replaceAll('/', '-')
                    echo "Deploying ${safeBranch2}"
                }
            }
        }
    }
}
