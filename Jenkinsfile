pipeline {
    agent any

    stages {

        // ── Stage 1: Install Dependencies ───────────────
        stage('Install') {
            steps {
                echo "Installing npm packages..."
                bat 'npm install'
            }
        }

        // ── Stage 2: Build Angular App ───────────────────
        stage('Build') {
            steps {
                echo "Building Angular application..."
                bat 'npm run build'
            }
        }

        // ── Stage 3: Deploy dist to C:\tmp ───────────────
        stage('Deploy to C:\\tmp') {
            steps {
                echo "Copying dist to C:\\tmp..."
                bat '''
                    robocopy "dist\\angular-demo\\browser" "C:\\tmp" /E /IS /IT /NFL /NDL
                    exit /b 0
                '''
            }
        }

        // ── Stage 4: Verify Deployment ───────────────────
        stage('Verify') {
            steps {
                bat '''
                    if exist "C:\\tmp\\index.html" (
                        echo SUCCESS - index.html found in C:\tmp
                    ) else (
                        echo FAILED - index.html NOT found in C:\tmp
                        exit /b 1
                    )
                '''
            }
        }
    }

    post {
        success {
            echo "✅ Build & Deployment Successful! Files are in C:\\tmp"
        }
        failure {
            echo "❌ Build or Deployment Failed! Check the logs above."
        }
    }
}
