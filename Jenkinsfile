pipeline {
    agent {
        docker {
            image 'openjdk:17'  // Use Java image
        }
    }

    stages {
        stage('Hello') {
            steps {
                sh 'java -version'   // Run a simple Java command
                echo 'Hello from Docker + Java!'
            }
        }
    }
}

