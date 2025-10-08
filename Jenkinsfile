pipeline {
    agent any // This pipeline can run on any available agent

    stages {
        stage('Build') {
            steps {
                echo 'Building the application...'
                // Your build commands go here. For example:
                // sh './gradlew build'
                sh './npm run build'
            }
        }
    }
    post {
        // This block runs after all stages are completed
        always {
            script {
                // Send a notification to Discord, customizing the message
                discordSend(
                    // IMPORTANT: Replace with your Discord Webhook URL
                    // For better security, manage this as a credential in Jenkins
                    webhookURL: 'YOUR_DISCORD_WEBHOOK_URL',
                    title: "${env.JOB_NAME} - Build #${env.BUILD_NUMBER}",
                    description: "Build status: ${currentBuild.currentResult}",
                    link: env.BUILD_URL,
                    result: currentBuild.currentResult
                )
            }
        }
    }
}
