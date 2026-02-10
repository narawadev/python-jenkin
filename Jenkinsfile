pipeline {
    agent any

    parameters {
        string(name: 'NUM1', defaultValue: '10', description: 'First number')
        string(name: 'NUM2', defaultValue: '20', description: 'Second number')
    }

    stages {

        stage('Checkout Code') {
            steps {
                echo 'Code checked out successfully'
            }
        }

        stage('Run Python Program with Input') {
            steps {
                sh "python3 calculator.py ${params.NUM1} ${params.NUM2}"
            }
        }
    }

    post {
        success {
            echo 'BUILD SUCCESSFUL – Python program executed with input via Jenkins'
        }
        failure {
            echo 'BUILD FAILED'
        }
    }
}
