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

                def safeBranch = env.BRANCH_NAME.replaceAll('/', '-')
                echo "Deploying ${safeBranch}"

               }
            }
        }

        stage('Save Git Commit') {
    when {
        anyOf {
            branch 'feature/*'
            changeRequest target: 'main'
        }
    }
    steps {
        sh '''
            if [ -n "$CHANGE_BRANCH" ]; then
                # On a PR build: get the actual feature branch commit hash, not the PR merge commit
                git fetch origin "$CHANGE_BRANCH"
                git rev-parse "origin/$CHANGE_BRANCH" > commit.txt
            else
                # On a normal feature branch build: get HEAD commit hash
                git rev-parse HEAD > commit.txt
            fi
            cat commit.txt
        '''
    }
} // stage end - Save Git Commit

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
