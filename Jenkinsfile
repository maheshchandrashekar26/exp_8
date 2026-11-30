pipeline {
    agent any

    stages {
          stage('checkout') {
            steps {
                checkout scm
            }
        }
        stage('Build') {
            steps {
                echo 'compiling java application'
              bat 'javac App.java Apptest.java'
            }
        }

        stage('Test') {
            steps {
                 echo 'executing sautomated tests'
              bat 'java -cp . Apptest'
            }
        }

        stage('Run Application') {
            steps {
                   echo 'running java application'
              bat 'java -cp . App'
            }
        }
    }
  post{
    success{
       echo 'CI pipeline completed successfully'
    }
    failure{
        echo 'CI pipeline completed failed'
    }
  }
}
