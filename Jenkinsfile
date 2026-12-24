pipeline {
    agent any

  environment {
     GITHUB_TOKEN = credentials('github-token')

  }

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
                script {
                    if (env.CHANGE_BRANCH) {
                        sh 'git fetch origin "$CHANGE_BRANCH"'
                        env.COMMIT_HASH = sh(script: 'git rev-parse FETCH_HEAD', returnStdout: true).trim()
                    } else {
                        env.COMMIT_HASH = sh(script: 'git rev-parse HEAD', returnStdout: true).trim()
                    }
                }
                echo "Saved COMMIT_HASH: ${env.COMMIT_HASH}"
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

stage('Update GitOps Repo') {
    when {
        changeRequest target: 'main'
    }
    steps {
        withCredentials([string(credentialsId: 'github-token', variable: 'GITHUB_TOKEN')]) {
            dir('gitops') {
                // 1. Clone the GitOps repository into a clean subfolder
                git branch: 'main',
                    url: 'https://github.com/azdn949-org/sample-two.git'

                // 2. Create a new branch, update deployment.yml with $COMMIT_HASH, and push
                sh '''
                    echo "Updating deployment.yml with commit hash: $COMMIT_HASH"

                '''
            }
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
