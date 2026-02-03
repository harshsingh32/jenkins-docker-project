pipeline {
    agent {
        docker {
            image 'my-project'
            args '-u root'
        }
    }
    stages {
        stage('Build') {
            steps {
                echo "Inside Docker container"
                sh 'ls -l /jenkins-docker'
            }
        }
        stage('Run Script') {
            steps {
                sh './script.sh'
            }
        }
        stage('Test HTML') {
            steps {
                sh 'cat index.html'
            }
        }
    }
}
